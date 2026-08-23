# @flosrn/pi-context7

Context7 docs for the Pi / OMP coding agent. API key lives in Proton Pass.

Fork of [`@jmcombs/pi-context7`](https://github.com/jmcombs/pi-extensions/tree/main/packages/context7). Credentials go through [`@flosrn/pi-proton-pass`](https://github.com/flosrn/pi-proton-pass) instead of 1Password.

## Install

```bash
omp plugin uninstall @jmcombs/pi-context7
omp plugin install github:flosrn/pi-context7
```

Needs `pass-cli` logged in (`pass-cli info`).

## Setup

```
/context7_setup
```

Opens the Proton Pass vault picker, or a masked paste if `pass-cli` has no session. Stores a `!pass read 'pass://…'` entry in `auth.json`. The model never sees the key.

`context7_search` / `context7_get_docs` call `resolveSecret("context7")` on every use.

## License

MIT. Upstream Copyright 2025 Jeremy Combs. See `LICENSE` and `NOTICE`.
