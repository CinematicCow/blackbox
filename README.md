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

## Phase 2: Peer Discovery

`peer.blood` holds the announcement wire format, peer table, and
`PeerRegistry` service; `main.blood` runs the announcer and receiver loops
beside the HTTP/gRPC servers.

### Configuration

| Env var | Default | Meaning |
|---|---|---|
| `BLACKBOX_NODE_ID` | generated `node-<u64>` | 1–32 chars of `[A-Za-z0-9-]`; invalid values fall back to a generated id |
| `BLACKBOX_HTTP_PORT` | `8080` | HTTP port (1–65535; invalid falls back) |
| `BLACKBOX_GRPC_PORT` | `9090` | gRPC port (1–65535; invalid falls back) |
| `BLACKBOX_BEACON_PORT` | `42420` | UDP discovery port (1–65535; invalid falls back) |
| `BLACKBOX_BIND_ANY` | unset | `1` binds `0.0.0.0` for HTTP/gRPC; otherwise loopback `127.0.0.1` |

### Peers endpoint

```sh
curl http://127.0.0.1:8080/peers
# [{"node_id":"node-b","http_port":18081,"grpc_port":19091}]
```

`GET /health` remains `{"status":"ok"}`.

### Discovery

Each node sends `blackbox/1 <node_id> <http_port> <grpc_port>` every 2s
(`ANNOUNCE_MS = 2000`) over UDP to the multicast group `239.42.0.1` on
the beacon port and to unicast loopback `127.0.0.1:<beacon_port>`.
Receivers bind the beacon port, join the multicast group (falling back
silently to loopback-only if the join fails), decode and self-filter
announcements, and update a shared peer table (last-seen timestamp per
node id). `/peers` returns records whose last-seen is within 6s
(`PEER_TTL_MS = 6000`, inclusive; clock skew where `seen >= now` counts as
live), sorted ascending by `node_id`.

### Limitations

- LAN-local discovery only: IPv4 multicast with the OS default interface
  and TTL; no mDNS, no NAT traversal, no cross-subnet routing.
- HTTP/gRPC bind to loopback unless `BLACKBOX_BIND_ANY=1`; a remote node
  cannot fetch `/peers` over the network without that.
- The beacon socket sets `SO_REUSEADDR`/`SO_REUSEPORT` via `std.os`
  (`std.os.Libc`), so `package.blood` declares `ffi: Ffi { symbols: [] }`.
- Node ids are opaque strings limited to `[A-Za-z0-9-]`, 1–32 bytes.
