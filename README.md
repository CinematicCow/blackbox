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
# [{"node_id":"node-b","http_port":18081,"grpc_port":19091,"ip":"127.0.0.1"}]
```

`GET /health` remains `{"status":"ok"}`.

### Discovery

Each node sends `blackbox/1 <node_id> <http_port> <grpc_port> <ip>` every
2s (`ANNOUNCE_MS = 2000`) over UDP to the multicast group `239.42.0.1` on
the beacon port and to unicast loopback `127.0.0.1:<beacon_port>`. This is
a 5-token wire format, a breaking change from earlier Phase 2 builds
(4-token datagrams now decode to `.None` and are dropped). The `<ip>`
token must be a canonical dotted-quad IPv4 literal (no leading zeros).
Receivers bind the beacon port, join the multicast group (falling
silently to loopback-only if the join fails), decode and self-filter
announcements, and update a shared peer table (last-seen timestamp per
node id). Each record's `ip` is the datagram source address reported by
`recv_from`, not the announced token; the sender's `<ip>` token only
keeps the wire format valid (`BLACKBOX_BIND_ANY=1` nodes advertise their
first non-loopback interface address, loopback nodes `127.0.0.1`). A
loopback-source update never overwrites an already recorded non-loopback
IP for the same peer (so a same-host loopback beacon cannot hide the
routable address), while ports and last-seen still update.
`/peers` returns records whose last-seen is within 6s
(`PEER_TTL_MS = 6000`, inclusive; clock skew where `seen >= now` counts as
live), sorted ascending by `node_id`; each `PeerView` includes `ip`. A
recorded `ip` is reachable only when the receiver can route to it — set
`BLACKBOX_BIND_ANY=1` on the serving node; loopback nodes announce and
report `127.0.0.1`.

### Limitations

- LAN-local discovery only: IPv4 multicast with the OS default interface
  and TTL; no mDNS, no NAT traversal, no cross-subnet routing.
- HTTP/gRPC bind to loopback unless `BLACKBOX_BIND_ANY=1`; a remote node
  cannot reach `/peers` (or the IP in a loopback peer record) without
  that. Discovery records carry the source IP seen by the receiver and
  are reachable only when the peer serves on a routable address.
- The beacon socket sets `SO_REUSEADDR`/`SO_REUSEPORT` via `std.os`
  (`std.os.Libc`), so `package.blood` declares `ffi: Ffi { symbols: [] }`.
- Node ids are opaque strings limited to `[A-Za-z0-9-]`, 1–32 bytes.
