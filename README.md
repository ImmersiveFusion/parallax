![An open city of glowing glass buildings, with one pulse of light threading a dotted path between them and a ring lighting on each rooftop it reaches](.img/banner.jpg)

# Parallax

**Real calls through your own services, paced and repeat-safe.**

Parallax calls your services for real, on a schedule: HTTP `GET` and `HEAD` on the routes you list, and the standard gRPC health check, each call starting a trace and passing W3C trace context so your services' own spans join it. It is for teams who run services and want proof that they answer, either continuously or as a CI step that fails when one does not. Reach for it when you want real, traced requests through your own system without writing a load test. It never writes: it refuses any other HTTP method and any node you have not marked as yours, so it is not a load generator or a test of write paths; for invented telemetry with no services at all, use [Snowglobe](https://github.com/ImmersiveFusion/snowglobe) instead.

- **Describe your system, and Parallax walks it.** You give it a `parallax/v1` manifest: the nodes, their routes and gRPC services, and how often to walk them.
- **Repeat-safe only.** Only `GET`, `HEAD` and the gRPC health check run. Any other HTTP method is refused and listed in the dry run. Parallax goes by the method, so a `GET` that writes on your server will still be called: list only routes that are safe to repeat.
- **Only calls nodes you mark owned.** A node must be marked `owned: true` before Parallax sends it anything, and redirects are never followed. This is a guardrail against mistakes, not an access control: whoever writes the manifest decides what is owned.
- **Paced and bounded.** In continuous mode, calls are spread across the interval with jitter. A single pass (`-once`) is paced by `run.maxCallsPerSecond` with jitter, or spread across the interval with `-spread`. At most `-max-in-flight` calls (default 64) are open at once, and the rate, call count and interval have hard limits no manifest can raise.
- **Exports to any OTLP/gRPC receiver.** Point `-endpoint` at an OpenTelemetry Collector or any backend that accepts OTLP over gRPC.

> **Status: early release.** The manifest format and flags may still change between minor versions.

## Quick start

You will download the example manifest and ask Parallax what it would do with it. Nothing is sent to any service.

**You need:** Docker, and a POSIX shell (a Linux or macOS terminal; on Windows, Git Bash or WSL).

**1. Get the example manifest:**

```bash
curl -fsSLo shop.yaml https://raw.githubusercontent.com/ImmersiveFusion/parallax/v0.2.0/examples/shop.yaml
```

This saves [`examples/shop.yaml`](examples/shop.yaml), as released in v0.2.0, as `shop.yaml` in the current directory. It describes a small shop with two of your own services and one third-party payment provider.

**2. Do a dry run.** `-manifest -` reads the manifest from stdin, so you do not need to mount a file:

```bash
docker run --rm -i immersivefusion/parallax -manifest - -dry-run < shop.yaml
```

You should see:

```text
Parallax dry run: shop
  blast radius: 2 node(s), 3 call(s) per pass
  cadence: every 1m0s, spread across the interval (about 0.05 calls/s, limit 20.00)
  per-call timeout: 5s
  load: none (repeat-safe probes only)

Calls:
  + frontend GET http://frontend.shop.svc.cluster.local:8080/healthz
  + frontend GET http://frontend.shop.svc.cluster.local:8080/api/products
  + checkout grpc checkout.shop.svc.cluster.local:9090 /grpc.health.v1.Health/Check (server)

Refused:
  - frontend POST http://frontend.shop.svc.cluster.local:8080/api/cart
      not repeat-safe: Parallax only calls GET, HEAD and gRPC health automatically
  - payment-provider GET https://api.payments.example.com/v1/status
      node is not marked owned: Parallax never calls a system you don't own
```

The `+` lines are the calls a real pass would make. The `-` lines are refused, with the reason: the `POST` because it could write, and the payment provider because it is not marked `owned: true` in the manifest. That is the guardrail, not a check of who really owns the system.

## Check one of your own services

Paste this, replacing `<your-service-base-url>` with the base URL of a service you own (for example `https://api.example.com`) and `/healthz` with a route on it that is safe to call repeatedly:

```bash
cat > my-system.yaml <<'EOF'
apiVersion: parallax/v1
kind: Manifest
metadata:
  name: my-system
graph:
  nodes:
    - name: my-service
      owned: true
      http:
        baseURL: <your-service-base-url>
        routes:
          - {method: GET, path: /healthz}
EOF
docker run --rm -i immersivefusion/parallax -manifest - -once < my-system.yaml
echo "exit code: $?"
```

Parallax makes one pass and logs to stderr; the last log line is `msg="pass complete"` with `calls=1 unanswered=0` when your service answered. If it exits with `2` and `invalid manifest`, or with `1` and `unanswered=1`, check that `baseURL` in `my-system.yaml` has no `<` or `>` left and that the route exists. The exit code is `0` when every call was answered and `1` when any was not, so the same command works as a CI step. Inside the container, `localhost` is the container itself: for a service on your own machine, use `host.docker.internal` on Docker Desktop, or add `--network host` on Linux.

To export Parallax's spans, add `-endpoint <your-otlp-host>:443` (TLS is the default). If your backend needs an API key, `export OTEL_EXPORTER_OTLP_HEADERS="api-key=<your-key>"` and add `-e OTEL_EXPORTER_OTLP_HEADERS` to the `docker run` command; the header name depends on your backend. Drop `-once` to walk the graph continuously, every `run.interval` (60s by default).

## Install

The quick start uses the container image. You can also use:

- **Release binary.** Each [release](https://github.com/ImmersiveFusion/parallax/releases/latest) has static binaries for Linux (`amd64`, `arm64`), macOS (`arm64`) and Windows (`amd64`), with a `SHA256SUMS` file.

  ```bash
  curl -LO https://github.com/ImmersiveFusion/parallax/releases/latest/download/parallax-linux-amd64
  curl -LO https://github.com/ImmersiveFusion/parallax/releases/latest/download/SHA256SUMS
  sha256sum -c --ignore-missing SHA256SUMS   # on macOS: grep darwin-arm64 SHA256SUMS | shasum -a 256 -c
  chmod +x parallax-linux-amd64 && mv parallax-linux-amd64 parallax
  ./parallax -version
  ```

- **Container image.** [`immersivefusion/parallax`](https://hub.docker.com/r/immersivefusion/parallax) on Docker Hub, for `linux/amd64` and `linux/arm64`. `latest` follows the newest release, and each release also publishes an exact version tag. While Parallax is in early release, pin a version tag or digest rather than `latest`.

- **From source**, with Go 1.25 or later:

  ```bash
  git clone https://github.com/ImmersiveFusion/parallax.git
  cd parallax
  go build ./cmd/parallax
  ```

## Documentation

| Page | Read it when |
|---|---|
| [Reference](docs/reference.md) | You need the modes and exit codes, a flag, the health endpoints, a manifest field or hard limit, what counts as unanswered, the egress guard, span attributes, or the `-results jsonl` format |
| [CONTRIBUTING.md](CONTRIBUTING.md) | You want to build from source, check trace propagation end to end, or send a pull request |

## Related tools

Parallax is part of a small family of Apache-2.0 OpenTelemetry tools from Immersive Fusion:

- **[Snowglobe](https://github.com/ImmersiveFusion/snowglobe)** generates a whole pretend system's telemetry from nothing. Snowglobe invents a system; Parallax calls yours.
- **[Shoebox](https://github.com/ImmersiveFusion/shoebox)** turns a pasted diagram of a system into one you can break, then fires a request through it.

Parallax exports plain OTLP, so its spans work in any OTLP backend, DeepCube included.

## Contributing, security and license

- Bug reports, ideas and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
- To report a security problem, do not open a public issue; follow the [security policy](https://github.com/ImmersiveFusion/parallax/security/policy).
- Release notes are on the [Releases page](https://github.com/ImmersiveFusion/parallax/releases).
- Licensed under the Apache License 2.0: see [LICENSE](LICENSE).
