# go9p — 9cog Framework Role

## Role: 9P Protocol Layer

go9p provides the 9P2000 client/server implementation that the 9cog AI
filesystem server (`aifs`) is built on. `aifs` itself lives in
[9cog/9fs9rc](https://github.com/9cog/9fs9rc) under `framework/`, so that this
library does not depend on the framework that uses it.

## What the framework uses

- `srv_*.go` — `Srv`, `SrvReq` and the `SrvReqOps` interface. `aifs` implements
  `SrvReqOps` over its synthetic file tree (`framework/aifs/ninep.go`).
- `clnt_*.go` — the 9P client, used by the framework's end-to-end tests.
- `p9.go` — `Qid`, `Dir`, `Fcall` and `PackDir` for directory reads.

The framework imports this code by its module path, `github.com/rminnich/go9p`.

## Architecture

```
┌──────────────────────────────────────┐
│  cmd/aifs  (9cog/9fs9rc/framework)   │
│  Serves the /ai filesystem over 9P   │
├──────────────────────────────────────┤
│  aifs package (9cog/9fs9rc)          │
│  Sessions, models, knowledge, topo   │
├──────────────────────────────────────┤
│  go9p srv/clnt (this repo)           │
│  9P2000 protocol, TCP transport      │
└──────────────────────────────────────┘
```

## Usage

```bash
# In a checkout of 9cog/9fs9rc
cd framework
aichat --serve &                 # LLM backend
go run ./cmd/aifs                # 9P on 127.0.0.1:5641

mount -t 9p -o trans=tcp,port=5641,version=9p2000,uname=$USER 127.0.0.1 /ai
id=$(cat /ai/sessions/clone)
echo 'hello' > /ai/sessions/$id/ctl
cat /ai/sessions/$id/ctl
```

## Attach user resolution

On a plain 9P2000 attach there is no `n_uname` on the wire, and `srv.attach`
used to resolve the user with `Uid2User(0)`, making every client uid 0. The
server now looks the user up by name first on non-9P2000.u connections and
falls back to the numeric lookup for pools that cannot resolve names
(`OsUsers`, so `ufs` behaves as before). `aifs` pins the upstream module and
keeps its own equivalent workaround until it moves to this fork.

## Integration with Other Repos

| Repo | Integration |
|------|-------------|
| 9fs9rc | Hosts `aifs`, which imports this library |
| diod | Can serve as alternative transport (RDMA, multi-user) |
| lua9p | Connects as lightweight scripting client |
| airc | Mounts /ai/ and provides shell commands |
| aichat | Provides the LLM engine backend |
| cogpwsh | Provides knowledge graph data |
| 120c | Provides topology visualization |

## See Also

- [9cog Framework Architecture](https://github.com/9cog/9fs9rc/blob/main/framework/ARCHITECTURE.md)
- [AI Filesystem Specification](https://github.com/9cog/9fs9rc/blob/main/framework/specs/9cog.z)
