# Impersonate Proxy

[![PyPI](https://img.shields.io/pypi/v/impersonate-proxy.svg)](https://pypi.org/project/impersonate-proxy/)
[![Python](https://img.shields.io/pypi/pyversions/impersonate-proxy.svg)](https://pypi.org/project/impersonate-proxy/)
[![Tests](https://github.com/threatpatrols/impersonate-proxy/actions/workflows/project-tests.yml/badge.svg?branch=main)](https://github.com/threatpatrols/impersonate-proxy/actions/workflows/project-tests.yml)
[![Docs](https://github.com/threatpatrols/impersonate-proxy/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/threatpatrols/impersonate-proxy/actions/workflows/docs.yml)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/threatpatrols/impersonate-proxy/blob/main/LICENSE)
<img src="assets/img/logo.jpg" align="right" width="140" style="margin-left: 20px; margin-bottom: 20px;" alt="impersonate-proxy logo">

HTTP/HTTPS proxy that impersonates browser TLS fingerprints using [curl_cffi](https://github.com/lexiforest/curl_cffi), helping avoid blocks against non-browser clients.

PyPI: [pypi.org/project/impersonate-proxy](https://pypi.org/project/impersonate-proxy/)

GHCR: [github.com/threatpatrols/impersonate-proxy/pkgs/container](https://github.com/threatpatrols/impersonate-proxy/pkgs/container/impersonate-proxy)

---

## Quick Start (Docker)

Spin up the proxy container (bound to loopback `127.0.0.1:8899` with a named Docker volume so the non-root container user can create and persist `ca.crt`/`ca.key` cleanly):

```bash
docker run -d --name impersonate-proxy -p 127.0.0.1:8899:8899 \
  -v impersonate-proxy-ca-certs:/home/impersonate/.config/impersonate-proxy \
  ghcr.io/threatpatrols/impersonate-proxy:latest
```

Once started, copy out the generated CA certificate and configure your client to trust it:

```bash
# Copy the generated CA cert from the running container
docker cp impersonate-proxy:/home/impersonate/.config/impersonate-proxy/ca.crt /tmp/impersonate-ca.crt
export SSL_CERT_FILE=/tmp/impersonate-ca.crt

# Issue request through the proxy
curl --silent -x http://127.0.0.1:8899 https://tls.browserleaks.com/json
```

---

## Quick Start (pip / uv)

Install and start the proxy locally:

```bash
# Install via pipx from pypi
pipx install impersonate-proxy

# Or install via uv from source
uv pip install git+https://github.com/threatpatrols/impersonate-proxy.git

# Start the proxy (default: 127.0.0.1:8899)
impersonate-proxy
```

### Using from Python (`requests` / `httpx`)

```python
import os
import requests

ca_bundle = os.path.expanduser("~/.config/impersonate-proxy/ca.crt")
proxies = {"http": "http://127.0.0.1:8899", "https": "http://127.0.0.1:8899"}
resp = requests.get("https://tls.browserleaks.com/json", proxies=proxies, verify=ca_bundle, timeout=15)
print(resp.status_code, resp.json()["ja4"])
```

```python
import os
import httpx

ca_bundle = os.path.expanduser("~/.config/impersonate-proxy/ca.crt")
with httpx.Client(proxy="http://127.0.0.1:8899", verify=ca_bundle, timeout=15.0) as client:
    resp = client.get("https://tls.browserleaks.com/json")
    print(resp.status_code, resp.json()["ja4"])
```

---

## Features

- **TLS Impersonation**: Disguises client TLS fingerprints as standard browsers (Chrome or Firefox via `curl_cffi >= 0.17.1`).
- **Header Adapter & Delegation**: Strips conflicting non-browser client headers (e.g. `User-Agent: python-httpx` and the full `Sec-CH-UA-*` family) so native `curl-impersonate` profile defaults shine through, while preserving payload, auth, and multi-cookie semantics.
- **Realistic Fingerprinting**: Injects a platform-coherent full-build User-Agent with the complete `Sec-CH-UA` family, authentic Chromium GREASE brand lists, and canonical HTTP/2 header order for Chrome targets — and a UA-only full-build User-Agent for Firefox targets — on top of curl_cffi's TLS impersonation (on by default, `--no-fingerprint-real` to disable).
- **Access Control & SSRF Guardrails**: Optional Basic proxy authentication (`--proxy-auth`, `--proxy-auth-file`), client allowlist (`--allow-from`), target deny list (`--block-host`), MITM-bypass raw-tunnel list (`--raw-tunnel-host`), and private-network egress blocking (`--block-private-ips`), with `@/path/to/file` lists and `SIGHUP` live reload.
- **Async Keep-Alive, `CurlShare` & Custom DNS**: Uses a shared `curl_cffi.AsyncSession` (`curl_multi`) upstream pool (`discard_cookies=True`, `trust_env=False`) for real upstream TCP keep-alive and HTTP/2 multiplexing backed by a shared DNS + TLS session cache (`CurlShare`), optional custom DNS / DoH (`--dns`), `--max-threads` handler cap, structured JSON logging (`--log-format json`), local `/healthz` liveness probe, and Prometheus `/metrics` (`--stats-port`) with latency histograms and active-thread gauges.
- **Fast Dynamic Cert Generation**: Dynamic certificate generation using fast Elliptic Curve (ECDSA P-256) cryptography with leaf key reuse and an expiring LRU SSLContext cache.

---

## Capabilities

| Capability | What it does | Benefit |
|---|---|---|
| **TLS Fingerprinting** | Matches JA3/JA4/HTTP2 fingerprints with real browsers | Defeats Cloudflare, Akamai, and Imperva WAF blocks |
| **MITM CONNECT Decryption** | Decrypts and re-signs HTTPS traffic using local CA (with `--raw-tunnel-host` bypass) | Allows inspection, header filtering, and proxying of TLS streams while supporting pinned/WebSocket hosts |
| **Header Delegation** | Strips non-browser headers and delegates to `curl-impersonate` | Ensures User-Agent and TLS fingerprint profiles align natively without duplication |
| **Client-Hint Coherence** | Full-build UA + complete `Sec-CH-UA` family with authentic GREASE in canonical HTTP/2 header order (Chrome); UA-only curation for Firefox | Removes the scrubbed-UA / partial-client-hint tells that fingerprint services flag |
| **Access Control & SSRF Guardrails** | Optional `--proxy-auth`, `--proxy-auth-file`, `--allow-from`, `--block-host`, `--block-private-ips`, and `SIGHUP` file reload | Runs the proxy as a controlled, multi-user-safe egress point |
| **Async Upstream Pool & `CurlShare`** | Shared `curl_cffi.AsyncSession` (`curl_multi`) pool with HTTP/2 multiplexing, shared DNS + TLS session resumption, and optional `--dns` / DoH | Boosts throughput without cross-client cookie leakage or proxy env loops |
| **P-256 Cryptography** | Reuses a static leaf private key with a true LRU + pre-expiry cert cache | Keeps leaf cert issuance `<1ms` and avoids serving expired certs in long-lived containers |
| **Observability & Limits** | Prometheus `/metrics` (counters, active threads, latency histogram), `--log-format json`, local `/healthz`, and `--max-threads` | Monitors traffic live, integrates with log/container tooling, and prevents resource exhaustion |

---

## Guided Tour

- **[Installation Guide](install.md)**: System setup, CLI parameters, and Docker integrations.
- **[How It Works](workflow.md)**: Deep dive into the interception pipeline, session pool, and header delegation mechanism.
- **[Troubleshooting](troubleshooting.md)**: CA trust errors, Docker permissions, certificate pinning, and fingerprint checks.

---

This project started as a fork of [hauxir/tls-impersonate-proxy](https://github.com/hauxir/tls-impersonate-proxy) and has evolved beyond a pull request to merge. Maintained by Threat Patrols Pty Ltd at [github.com/threatpatrols/impersonate-proxy](https://github.com/threatpatrols/impersonate-proxy).
