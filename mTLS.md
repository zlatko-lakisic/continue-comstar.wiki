# mTLS

Use client certificates when the engine is locked to mTLS (typical for dial-by-IP Jetson / NVR Reach endpoints). continue-comstar loads PEMs into the `ws` client (`rejectUnauthorized: true`).

## Material

Directory (config `mtlsMaterialDir` or env `AO_REACH_MTLS_DIR`) must contain **exact** names:

| File | Role |
|------|------|
| `cert.pem` | Client certificate |
| `key.pem` | Client private key |
| `ca.pem` | CA that signed the engine server cert |

Default directory used in live tests and README comments: `~/.continue-comstar/ao-mtls`.

Enrollment is **not** done by this extension. Use agentic-orchestration Reach enrollment (`init-ca` / `mint-token` / `POST /api/v1/mtls/enroll`) as documented in the AO wiki [Reach and mTLS](https://github.com/zlatko-lakisic/agentic-orchestration/wiki/Reach-and-mTLS).

## Config

```yaml
- name: COMSTAR Code
  provider: ao_reach
  baseUrl: wss://172.16.90.20:8765
  apiKey: $AO_REACH_TOKEN
  sessionOverlay: comstar-code
  mtlsMaterialDir: ~/.continue-comstar/ao-mtls
```

`baseUrl` **must** be `wss://` or `https://`. HTTP/WS without TLS is rejected (`AO Reach mTLS requires an https:// or wss:// baseUrl`).

## Errors

- Missing PEM → `AO Reach mTLS material missing: …`
- Socket close **1008** mentioning certificate / mTLS → enrollment hint in the error text
- Hostname/IP SAN mismatch → TLS verify fail (server certs in this family use **IP SANs** for dial-by-IP)

## Token still required

mTLS authenticates the **machine**. `Authorization: Bearer` still carries `AO_REACH_TOKEN` unless the engine is configured otherwise. Keep both.
