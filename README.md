# @flosrn/pi-context7

Context7 docs for the Pi / OMP coding agent: `context7_search` and `context7_get_docs`.

Fork of [`@jmcombs/pi-context7`](https://github.com/jmcombs/pi-extensions/tree/main/packages/context7).

## Install

```bash
omp plugin install github:flosrn/pi-context7
```

## Key

The tools read `CONTEXT7_API_KEY` from the agent process environment. OMP loads `~/.omp/agent/.env` when a session starts, so put the key there. A new or changed key reaches new sessions only.

A tool call never prompts for the key. When the key is missing or rejected, the tool returns an error at once. A prompt inside an agent's tool call would block an unattended session until someone answered it.

## License

MIT. Upstream Copyright 2025 Jeremy Combs. See `LICENSE` and `NOTICE`.
