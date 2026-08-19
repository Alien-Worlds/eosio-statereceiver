# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`@alien-worlds/eosio-statereceiver` — small CommonJS Node library (no build step, no transpile, no linter, no tests; `npm test` exits 1). Published to public npm; consumers `require('@alien-worlds/eosio-statereceiver')`. Only two source files: `connection.js` and `statereceiver.js` (the package `main`).

Renamed from `@eosdacio/eosio-statereceiver`, which is frozen at 1.1.1 and no longer publishable. Publishing needs `--registry=https://registry.npmjs.org/` — the project `.npmrc` points at GitHub Packages.

There is no test harness. Verification means running against a real nodeos State History Plugin (SHiP) websocket endpoint from a consumer app.

## Architecture

Two layers:

**`Connection` (connection.js)** — raw SHiP websocket protocol.
- Opens `ws` to a SHiP endpoint, receives the ABI as the first message, builds eosjs `Serialize` types from it, then all later frames are serialized `result` variants dispatched dynamically: `this[type](response)` (`connection.js:140`). So a protocol message named `get_blocks_result_v0` requires a method of that exact name — new SHiP result types are added by adding a like-named method.
- Flow control: server sends one block per `get_blocks_ack_request_v0` ack; `processBlocks()` is a single-flight drain loop guarded by `inProcessBlocks`, awaiting `receivedBlock` per block so downstream handlers apply backpressure.
- Multi-endpoint failover: `socketAddresses` array is rotated by `nextEndpoint()` on close, with exponential backoff `2^(retries/5)` seconds, capped at `maxConnectionRetries = 100`. Close code `1000` is treated as a deliberate local disconnect and does not reconnect.
- Resume behaviour: on each block it rewinds `currentArgs.start_block_num` to `block_num - 50` so a reconnect replays ~25s of blocks. Downstream handlers must therefore be idempotent/fork-tolerant.
- Deserialization errors and unparseable messages call `process.exit(1)` (`connection.js:144`) — this library kills the host process on protocol failure.

**`StateReceiver` (statereceiver.js)** — handler registry + block dispatch on top of `Connection`.
- Handlers are objects, not functions, registered via `registerTraceHandler` / `registerDeltaHandler` / `registerBlockHandler`, and must implement method pairs depending on `mode`:
  - `mode = 0` (serial): `processDelta(block_num, deltas, types, block_timestamp)`, `processTrace(block_num, traces, block_timestamp)`, `processBlock(block_num, block)`
  - `mode = 1` (parallel): the `queue*` equivalents (`queueDelta`, `queueTrace`, `queueBlock`)
- `registerDoneHandler` / `registerProgressHandler` / `registerForkHandler` / `registerConnectedHandler` take plain functions.
- `fetch_traces` / `fetch_deltas` in the SHiP request are derived from whether any trace/delta handler is registered — registering a handler after `start()` will not turn the corresponding fetch on.
- Fork detection is serial-mode only: a `block_num <= current_block` fires the fork handlers.
- Completion fires at `current_block === end_block - 1`, then done handlers, then `connection.disconnect()`.
- Config shape expected: `config.eos.wsEndpoint` (string) and/or `config.eos.wsEndpoints` (array).

## Gotchas

- `parseDate` hand-parses the SHiP block timestamp into UTC rather than using `Date.parse`; the caller passes `block.timestamp.replace(['.000','.500'], 'Z')` — note `String.replace` with an array coerces to a comma-joined string, so that replace is effectively a no-op and `parseDate` relies on splitting off the fractional part itself.
- When `fetch_block` is off or the block is absent, `block_timestamp` falls back to `new Date()` (wall clock), not chain time.
- `destroy()` is a stub that only logs.
