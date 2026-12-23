# Black Box

> **Rewrite in progress.** Black Box is being rebuilt from scratch in
> [Blood](https://blood-lang.org) (`anomalyco/blood`), a fast systems
> language: memory-safe with typed effects and built-in verification,
> no garbage collector, native + WebAssembly targets.
>
> Blood is early pre-alpha and will change a lot, with no backward
> compatibility before 1.0. Its cryptography and TLS are unaudited.
> This is a fun/experimental project — do not use it in production.

## History

The original Rust implementation (libp2p, then iroh + iroh-blobs) is
preserved, not deleted: see the `archive-before-blood-rewrite` tag
(merged `feat/iroh`, commit `1fb0c48`). This `master` is a fresh
start — an orphan history with only the Blood rewrite.

## Run

```sh
export PATH="$HOME/.blood/bin:$PATH"   # after installing Blood
blood check
blood test
blood run
```

`blood run` starts the node: HTTP on `127.0.0.1:8080` and gRPC on
`127.0.0.1:9090`.

```sh
curl http://127.0.0.1:8080/health
# {"status":"ok"}
```

## Status

Phase 1 node skeleton (`main.blood`, `package.blood`): HTTP `GET /health`
and a gRPC `grpc.health.v1.Health/Check` handler in one process. Design
from research papers + the original problem (distributed compute over a
peer network) is next.
