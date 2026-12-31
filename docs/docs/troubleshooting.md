# Troubleshooting

Common issues when deploying or using `impersonate-proxy` and how to resolve them.

---

## `CERTIFICATE_VERIFY_FAILED` / SSL Trust Errors

Because `impersonate-proxy` intercepts HTTPS via a local MITM Root CA, clients must explicitly trust `ca.crt` (generated on first startup in `--ca-dir`, default `~/.config/impersonate-proxy/ca.crt`).

- **curl / OpenSSL / `httpx`:**
  ```bash
  export SSL_CERT_FILE=~/.config/impersonate-proxy/ca.crt
  ```
- **Python `requests`:**
  ```bash
  export REQUESTS_CA_BUNDLE=~/.config/impersonate-proxy/ca.crt
  ```
- **Node.js:**
  ```bash
  export NODE_EXTRA_CA_CERTS=~/.config/impersonate-proxy/ca.crt
  ```
- **Docker:** Copy the certificate out of the container volume (`docker cp impersonate-proxy:/home/impersonate/.config/impersonate-proxy/ca.crt /tmp/impersonate-ca.crt`) and re-copy it if the CA is regenerated after its 365-day lifetime expires.

---

## Docker Bind-Mount Permission Errors (`CAInitError`, exit 1)

The container runs as a dedicated non-root numeric user (`10001:10001`, `impersonate`) and **fails closed** on startup if it cannot read or create `ca.crt` / `ca.key` in `--ca-dir`.

- **Recommended:** Use a named Docker volume (`-v impersonate-proxy-ca-certs:/home/impersonate/.config/impersonate-proxy`), which Docker initializes with container ownership automatically.
- **Host bind mount:** Pre-create the directory and grant ownership to UID/GID `10001`:
  ```bash
  mkdir -p ./ca-certs
  sudo chown 10001:10001 ./ca-certs
  ```

---

## Certificate-Pinned Apps or WebSockets Failing Under MITM

Applications that pin upstream TLS certificates or upgrade long-lived WebSocket connections may reject the local MITM certificate. Bypass MITM decryption for those hosts using `--raw-tunnel-host`:

```bash
impersonate-proxy --raw-tunnel-host pinned.example.com,ws.example.net
```

For dynamic lists, pass `@/path/to/pinned.txt` (one host per line) and reload live with `kill -HUP <pid>` or `docker kill -s HUP impersonate-proxy`.

---

## Air-Gapped Docker `HEALTHCHECK` Failures

By default, the container `HEALTHCHECK` probes both loopback `/healthz` and an end-to-end proxied request to Microsoft's connectivity check (`http://edge-http.microsoft.com/captiveportal/generate_204`). In air-gapped or restricted egress environments, disable the external probe so Docker checks `/healthz` only:

```yaml
environment:
  - IMPERSONATE_PROXY_HEALTHCHECK_URL=
```

---

## Unexpected `403 Forbidden` Rejections

- **`--allow-from`:** Verify the client source IP as seen by the proxy (in Docker, requests from host or other containers arrive via the Docker bridge subnet, not `127.0.0.1`). Remember bare IPs match `/24` (IPv4) or `/64` (IPv6); use `/32` or `/128` for a single host.
- **`--block-private-ips`:** Blocks loopback, RFC 1918 private networks, link-local (`169.254.169.254`), CGNAT, ULA, and multicast targets. Disable it only if you intentionally proxy to internal/private services.
- **`--block-host`:** Matches exact hostnames and all subdomains (`example.com` also blocks `*.example.com`).

---

## Verifying Your TLS & Header Fingerprint

Check that requests through the proxy report a real browser JA4/JA3 fingerprint and coherent headers:

```bash
export SSL_CERT_FILE=~/.config/impersonate-proxy/ca.crt
curl -s -x http://127.0.0.1:8899 https://tls.browserleaks.com/json | jq '{user_agent, ja4, akamai_text}'
```

To inspect what the proxy is doing for a failing request, run temporarily with `--debug` (`IMPERSONATE_PROXY_DEBUG=true`). Sensitive headers (`Authorization`, `Cookie`, `Proxy-Authorization`, API keys) remain redacted even in debug mode.
