# Parallax reference

Everything Parallax accepts and everything it produces. For a first run, start with the [quick start](../README.md#quick-start).

## Command line

```text
parallax -manifest <file> [flags]
```

The container image `immersivefusion/parallax` has the binary as its entrypoint, so it takes the same flags. The image runs as UID 65532, so a manifest you mount must be readable by that user; or pipe it in with `docker run -i ... -manifest -` and `< your-manifest.yaml`.

Parallax has three modes:

- **Dry run** (`-dry-run`): print the plan, send nothing, exit.
- **One pass** (`-once`): walk the graph once, exit with a status that says whether every call was answered.
- **Continuous** (neither): walk the graph every `run.interval` until stopped with Ctrl-C or SIGTERM, serving `/readyz` and `/healthz`.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. With `-once`: the pass completed and no call was unanswered. |
| `1` | `-once` only: at least one call was [unanswered](#what-unanswered-means). |
| `2` | Bad flags, bad configuration or an invalid manifest. With `-dry-run`, also a plan that is not runnable. |
| `3` | `-once` only: the pass was cut short by SIGINT or SIGTERM. |

## Output

Logs go to stderr. Each pass ends with a `pass complete` line giving the call count, the number unanswered and the number skipped, and each unanswered call is logged as a warning with its trace id. Add `-results jsonl` for machine-readable output on stdout (see [Results](#results)).

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `-manifest` | (required) | Path to a `parallax/v1` manifest, or `-` to read it from stdin |
| `-dry-run` | false | Print the plan (blast radius, calls and refusals), then exit without sending anything. Exits 2 on a bad manifest, or if the plan is not runnable: no callable targets, more calls per interval than `run.maxCallsPerSecond` allows, or more than the [hard limits](#manifest-parallaxv1) allow |
| `-once` | false | One pass, then exit: 0 when the pass completed and no call was unanswered, 1 if any call was unanswered, 2 bad configuration or manifest, 3 if the pass was cut short by `SIGINT` or `SIGTERM` |
| `-spread` | false | With `-once`, spread the calls across `run.interval` with jitter instead of pacing at `run.maxCallsPerSecond`. For a supervisor that triggers one pass per interval |
| `-max-in-flight` | `64` | Most calls open at once (1 to 4096). A call beyond it is skipped and reported, never queued, so one hung target cannot hold up the rest |
| `-allow-link-local` | false | Turn off the [egress guard](#egress-guard) entirely |
| `-endpoint` | empty | OTLP/gRPC `host:port` for Parallax's own spans. Empty: trace context is still propagated, nothing is exported |
| `-headers` | empty | OTLP headers `k=v,k=v`. Falls back to `OTEL_EXPORTER_OTLP_HEADERS`. Never logged |
| `-insecure` | false | Plaintext to the OTLP endpoint. With headers (an API key) it is refused unless the endpoint is loopback, because the headers would travel in cleartext |
| `-allow-insecure-headers` | false | Allow `-insecure` with headers to a non-loopback endpoint anyway |
| `-results` | empty | `jsonl`: write one JSON object per call and per pass to stdout, in both modes. Logs stay on stderr. See [Results](#results) |
| `-health-addr` | `:8080` | Address for `/readyz` and `/healthz` in continuous mode. Empty disables the server |
| `-instance-id` | empty | `service.instance.id` for Parallax's own spans |
| `-log-level` | `info` | `debug`, `info`, `warn` or `error`. Also read from `PARALLAX_LOG_LEVEL` |
| `-version` | false | Print the version and exit (`parallax v` plus the release version for a release build, `parallax dev` for a source build) |

In continuous mode, `/readyz` turns green once Parallax has started. `/healthz` stays green only while passes keep completing, and reports stale after three intervals without one, so a hung process can be restarted. Both report Parallax's own health, not your services': `/healthz` stays green when every call in a pass goes unanswered. In continuous mode, unanswered calls show up as warnings on stderr, as error-status probe spans, and in `-results`, never in the exit code or the health endpoints. The default `:8080` listens on all interfaces; set `-health-addr 127.0.0.1:8080` to keep it local, or leave it empty to turn it off. If the address cannot be bound, Parallax logs the error and keeps walking, so the probes below will fail rather than Parallax. In Kubernetes:

```yaml
readinessProbe:
  httpGet: {path: /readyz, port: 8080}
livenessProbe:
  httpGet: {path: /healthz, port: 8080}
```

## Manifest (`parallax/v1`)

See [examples/shop.yaml](../examples/shop.yaml). Decoding is strict: an unknown field is an error, so a typo cannot silently drop a deny rule. A manifest that fails to decode or validate makes Parallax exit with code 2. Every node needs `http`, `grpc` or both.

| Field | Meaning |
|---|---|
| `apiVersion`, `kind` | Must be `parallax/v1` and `Manifest` |
| `metadata.name` | Required. Stamped on every probe span as `parallax.run.name` |
| `graph.nodes[].name` | Required and unique |
| `graph.nodes[].owned` | Must be `true` for Parallax to call the node at all |
| `graph.nodes[].instrumented` | Whether the node emits its own telemetry. Recorded only: it does not change what Parallax calls |
| `graph.nodes[].http.baseURL` | Absolute `http` or `https` URL |
| `graph.nodes[].http.routes[]` | `method` and `path` (starting with `/`). Only `GET` and `HEAD` run |
| `graph.nodes[].grpc` | `target` (required), `insecure` (default `false`, which means TLS), `health` (`true` enables the standard `grpc.health.v1` check), `healthService` (empty checks the whole server). No gRPC call is made unless `health: true` |
| `run.interval` | How often to walk the graph (default `60s`, between `1s` and `24h`) |
| `run.timeout` | Per-call timeout (default `5s`, no longer than the interval) |
| `run.maxCallsPerSecond` | Average rate budget (default `20`, at most `1000`). A graph whose calls cannot fit the interval at this average is rejected. It is checked when the plan is built, not enforced per call: jitter can briefly place calls closer together, and slow calls can overlap, up to `-max-in-flight` |
| `run.allow` / `run.deny` | `{node, path}` globs. If any allow rule exists, a call must match one. Deny always wins |

**Hard limits.** No manifest can exceed these: 16 MiB per manifest (a larger one is an error, never truncated), 10,000 calls per pass, 1,000 distinct gRPC targets, `run.maxCallsPerSecond` of 1,000 and `run.interval` of 24 hours. Identical calls are made once; the duplicates are listed as refused.

**Rule globs.** `node` and `path` use Go's [`path.Match`](https://pkg.go.dev/path#Match) syntax, and an empty field matches everything. A `*` does not cross a `/`, so `/admin/*` matches `/admin/users` but not `/admin/users/42`. `path` matches the route's `path` only, not any path inside `baseURL`: with `baseURL: http://svc/admin` and route `/users`, the path rules see `/users`. A gRPC health check matches against its full method, `/grpc.health.v1.Health/Check`.

## What "unanswered" means

A call counts as unanswered if it errors or times out, if an HTTP route returns status 400 or above (other than 401 and 403, below), or if a gRPC health check returns anything other than `SERVING`. A 3xx counts as answered, because the redirect is not followed. Parallax reads at most 1 MiB of each response body and discards it.

Parallax adds no credentials of its own. A route that returns 401 or 403 did answer, so it counts as answered and is flagged `needsAuth` in `-results`; list routes that answer without credentials if you want them checked end to end. A call that is not started because `-max-in-flight` calls are already open is reported as skipped: neither answered nor unanswered, and it does not change the exit code.

Keep secrets out of the manifest: a `baseURL` that carries credentials (`https://user:pass@host`), a query string or a fragment is rejected, and every URL is printed as-is in the dry run, the logs and `-results`. Route paths are sent and matched exactly as written, so paths that a server might resolve differently from how a rule reads them (`..` or `.` segments, `//`, percent-encoding, `?`, `#`, `\`, spaces or control characters) are rejected. TLS is verified against the system trust store, and HTTP calls honor the standard `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY` variables.

## Egress guard

Parallax refuses to connect to link-local addresses (unicast and multicast, which include the `169.254.169.254` cloud metadata service), to the unspecified address (on Linux and macOS; on Windows Go turns it into loopback before the guard sees it), and to two other cloud metadata addresses, `100.100.100.200` and `fd00:ec2::254`. Other providers' metadata addresses outside those ranges are not on the list. The check runs on the address Parallax actually connects to, after DNS resolution, so a hostname that resolves to one of these is refused too. Pass `-allow-link-local` if you really mean to call one.

It is a narrow guard, not general protection against server-side request forgery: loopback and private ranges are not restricted, and it applies to probe calls only, not to the OTLP exporter. **When HTTP calls go through a proxy** (`HTTP_PROXY` or `HTTPS_PROXY`), Parallax connects to the proxy, so the guard checks the proxy's address, not the target's: the proxy decides whether a metadata address is reached. gRPC health checks do not use the proxy, so they are guarded unless `-allow-link-local` is set, and in a network where only the proxy can reach your services they will fail.

## Spans

Each call produces a `parallax probe <node>` span with the HTTP or gRPC client span under it. The probe span carries `parallax.run.name`, `parallax.node`, `parallax.call.kind` and `parallax.synthetic=true`, under service name `parallax`. To find Parallax's traces in your backend, filter on `service.name = parallax` or `parallax.synthetic = true`. The callee receives the client span as its parent, through the `traceparent` HTTP header or gRPC metadata.

An unanswered call still ends its probe span, with an error status. The client span's own status follows the protocol: a gRPC health check that answers `NOT_SERVING` is a successful RPC, so its client span is not an error.

Spans leave the process only when `-endpoint` is set. Without it, trace context is still sent on every call. A failed export is logged but never changes the exit code, so a green `-once` run says no call went unanswered, not that the spans arrived. Calls skipped because `-max-in-flight` calls were already open do not change the exit code, so in CI also fail the job when the pass line reports `skipped` above 0, or raise `-max-in-flight`. Parallax samples every probe trace and marks it sampled in `traceparent`, so a service using a parent-based sampler records every Parallax call.

## Results

With `-results jsonl`, stdout during a run (`-once` or continuous, not `-dry-run`) carries nothing but JSON lines, so a supervising process can read it directly. Lines are written when a pass completes: its call lines, then its pass line, all stamped with that moment in `time`. In continuous mode that means a call's line arrives only after its whole pass completes, which can be up to about one interval plus `run.timeout` after the call was made. Every line has `type`, `v` (format version, currently `1`), `run`, `pass` and `time`.

- `{"type":"call", ...}`, one per call, adds `node`, `kind`, `method`, `target`, `ok`, `needsAuth`, `skipped`, `detail` (cut to 512 bytes, then `...`), `latencyMs` and `traceId`.
- `{"type":"pass", ...}`, one per pass after its calls, adds `calls`, `unanswered`, `skipped` and `interrupted`.

A skipped call's line has `skipped: true`, `ok: false`, the `detail` `skipped: in-flight cap reached` and an empty `traceId`, and it has no probe span. The pass line's `calls` includes skipped calls, so answered calls are `calls - unanswered - skipped`. Filter on `skipped` before counting `ok: false` as unanswered.

On a call line, `kind` is `http` or `grpc-health`. For HTTP, `method` is the HTTP method and `target` the full URL. For a health check, `method` is `/grpc.health.v1.Health/Check` and `target` the gRPC `host:port`. `detail` is the HTTP status, the health status, or the error. From a local three-call pass in which one target was not listening (the repo's `tools/gatetarget` test service answering two of the calls). The loopback addresses are that test setup's, and the error text in `detail` comes from the operating system, so yours will differ:

```json
{"type":"call","v":1,"run":"gate","pass":1,"node":"gate-target","kind":"http","method":"GET","target":"http://127.0.0.2:18080/healthz","ok":true,"needsAuth":false,"skipped":false,"detail":"200 OK","latencyMs":5.394,"traceId":"458a01c0d8e133323f34e85ccef4d327","time":"2026-10-10T21:36:28.1674452Z"}
{"type":"call","v":1,"run":"gate","pass":1,"node":"gate-target","kind":"grpc-health","method":"/grpc.health.v1.Health/Check","target":"127.0.0.2:19090","ok":true,"needsAuth":false,"skipped":false,"detail":"SERVING","latencyMs":4.274,"traceId":"6e70185dbf1bb2b017d3d9d15670363b","time":"2026-10-10T21:36:28.1674452Z"}
{"type":"call","v":1,"run":"gate","pass":1,"node":"gate-dead","kind":"http","method":"GET","target":"http://127.0.0.3:18081/healthz","ok":false,"needsAuth":false,"skipped":false,"detail":"Get \"http://127.0.0.3:18081/healthz\": dial tcp 127.0.0.3:18081: connectex: No connection could be made because the target machine actively refused it.","latencyMs":0.508,"traceId":"44cc82ead2139abd6d9881cfe44db257","time":"2026-10-10T21:36:28.1674452Z"}
{"type":"pass","v":1,"run":"gate","pass":1,"calls":3,"unanswered":1,"skipped":0,"interrupted":false,"time":"2026-10-10T21:36:28.1674452Z"}
```

## Release artifacts

Released by pushing a `v`-prefixed version tag such as `v0.2.0`.

| Artifact | Where |
|---|---|
| `parallax-linux-amd64`, `parallax-linux-arm64`, `parallax-darwin-arm64`, `parallax-windows-amd64.exe`, and `SHA256SUMS` | [GitHub Releases](https://github.com/ImmersiveFusion/parallax/releases) |
| `immersivefusion/parallax:<version>` and `:latest`, for `linux/amd64` and `linux/arm64`, with an SBOM and build provenance attestation per platform | [Docker Hub](https://hub.docker.com/r/immersivefusion/parallax) |
| Source build | `go build ./cmd/parallax` with Go 1.25 or later |

`parallax -version` prints `parallax` and the release tag (for example `parallax v0.2.0`), or `parallax dev` for a source build.
