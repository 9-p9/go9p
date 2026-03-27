# go9p — 9cog Framework Role

## Role: 9P Protocol Layer + AI Filesystem Server

go9p provides the 9P2000 client/server protocol implementation and hosts
the `aifs` command — the primary AI filesystem server for the 9cog framework.

## Components

### Existing (9P Library)
- `p9.go` — Protocol constants, Qid/Dir/Fcall, serialization
- `clnt_*.go` — 9P client with async send/recv goroutines
- `srv_*.go` — 9P server with pluggable operations
- `ufs.go` — Unix filesystem reference server

### New (Framework Integration)
- `cmd/aifs/` — AI filesystem 9P server binary
  - Bridges go9p's `Srv` with the aifs package from 9fs9rc
  - Exposes AI services, knowledge graph, and topology as 9P files
  - Supports TCP and Unix socket transports

## Architecture

```
┌──────────────────────────────────────┐
│         cmd/aifs (this repo)         │
│  Serves /ai/ filesystem over 9P     │
├──────────────────────────────────────┤
│     aifs package (from 9fs9rc)       │
│  Sessions, models, knowledge, topo   │
├──────────────────────────────────────┤
│     go9p srv/clnt (this repo)        │
│  9P2000 protocol, transports         │
└──────────────────────────────────────┘
```

## Usage

```bash
# Build and run
go build ./cmd/aifs
./aifs -listen :5641 -model claude-sonnet-4-6

# Connect from any 9P client
mount -t 9p -o port=5641 localhost /ai
cat /ai/features/chat
echo 'hello' > /ai/sessions/new/ctl
```

## Integration with Other Repos

| Repo | Integration |
|------|-------------|
| 9fs9rc | Imports `framework/aifs` package for core logic |
| diod | Can serve as alternative transport (RDMA, multi-user) |
| lua9p | Connects as lightweight scripting client |
| airc | Mounts /ai/ and provides shell commands |
| aichat | Provides the LLM engine backend |
| cogpwsh | Provides knowledge graph data |
| 120c | Provides topology visualization |

## See Also

- [9cog Framework Architecture](https://github.com/9cog/9fs9rc/blob/main/framework/ARCHITECTURE.md)
- [AI Filesystem Specification](https://github.com/9cog/9fs9rc/blob/main/framework/specs/9cog.z)
