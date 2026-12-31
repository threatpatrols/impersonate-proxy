# AGENTS.md — impersonate-proxy

> Shared Threat Patrols engineering rules and skills live in `../agents-home/AGENTS.md` and `../agents-home/.agents/` (never create a local `.venv`; `_dev/` is off-limits).

## What this project is

`impersonate-proxy` (`threatpatrols/impersonate-proxy`) is an HTTP/HTTPS proxy that impersonates browser TLS fingerprints (JA3/JA4) and HTTP/2 header order using `curl_cffi`.

## Repo-Local Agent Docs

- [`DESIGN.md`](DESIGN.md) — **Read before editing.** Core stack (`curl_cffi`, `cryptography`, Python 3.12+, `hatchling`), disk-persisted Root CA & LRU leaf-cert cache, raw TCP tunneling, and strict `basedpyright`/`ruff` standards.
- [`skills/fingerprint-verification/SKILL.md`](skills/fingerprint-verification/SKILL.md) — Fingerprint integrity verification after `curl_cffi` or impersonation target changes.

## Commands

Always use `Makefile` targets (never create a local `.venv`):

```shell
make test         # pytest
make lint         # ruff check
make typecheck    # basedpyright
make docs-build   # isolated uv Zensical --clean --strict build
make build        # wheel + sdist
```
