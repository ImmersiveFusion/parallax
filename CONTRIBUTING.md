# Contributing to Parallax

Thanks for your interest in Parallax, which makes real, repeat-safe, traced calls through your own services. Bug reports, feature ideas, code, and docs are all welcome.

## Ways to contribute

- **Report a bug** or **request a feature**: [open an issue](https://github.com/ImmersiveFusion/parallax/issues/new).
- **Send a pull request**: see below.

## Building from source

Parallax is a single Go module. You need Go 1.25 or later (the version in `go.mod`).

```bash
git clone https://github.com/ImmersiveFusion/parallax.git
cd parallax
go build ./cmd/parallax
./parallax -manifest examples/shop.yaml -dry-run   # prints the plan, sends nothing
```

Cross-compile for another platform (the release builds these four):

```bash
GOOS=linux   GOARCH=amd64 go build -o parallax     ./cmd/parallax
GOOS=linux   GOARCH=arm64 go build -o parallax     ./cmd/parallax
GOOS=darwin  GOARCH=arm64 go build -o parallax     ./cmd/parallax
GOOS=windows GOARCH=amd64 go build -o parallax.exe ./cmd/parallax
```

### Checking trace propagation end to end

[`tools/gatetarget`](tools/gatetarget) is a small instrumented service that answers `GET /healthz` and the gRPC health check, and [`examples/gate-target.yaml`](examples/gate-target.yaml) points Parallax at it. The comments at the top of that manifest show how to run both against an OTLP backend. [`scripts/propagation-check.sh`](scripts/propagation-check.sh) automates the full check; it needs `OTLP_ENDPOINT` and `OTLP_HEADERS` set for your backend.

## Pull requests

1. Fork the repo and branch from `main`.
2. Keep changes focused: one logical change per PR.
3. Before pushing, run what CI runs ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)): `go build ./...`, `go vet ./...` and `go test -race ./...`. CI also checks formatting with `gofumpt`, lints with `golangci-lint` (config in [`.golangci.yml`](.golangci.yml)), and fails on em dashes, en dashes and arrow characters anywhere in the tree.
4. Use clear, conventional commit messages (`feat:`, `fix:`, `docs:`, `ci:`), and mark a breaking change with `!` (`feat!:`).
5. If you change a flag, a manifest field, an exit code or the results format, update [`docs/reference.md`](docs/reference.md) in the same PR.
6. Open the PR against `main` and describe what changed and why.

Branch protection, commit signing and review rules are described in the
[organization contribution guide](https://github.com/ImmersiveFusion/.github/blob/main/CONTRIBUTING.md).

## Releasing

Maintainers cut releases by pushing a `v`-prefixed semantic version tag, such as `v0.2.0`; creating or moving release tags is restricted. The release workflow ([`.github/workflows/release.yml`](.github/workflows/release.yml)) then builds the four static binaries and a `SHA256SUMS` file, publishes a GitHub Release with generated release notes, and pushes the multi-arch image `immersivefusion/parallax` to Docker Hub with the exact version tag and `latest`.

## Reporting issues

For bugs, include the output of `parallax -version`, your platform and architecture, the exact command and flags, the manifest with any private hostnames or URLs replaced, and what you expected versus what happened. `-log-level debug` gives more detail.

Found a security problem? Do not open a public issue; report it privately as described in the [security policy](https://github.com/ImmersiveFusion/parallax/security/policy).

## Code of conduct

Be decent. We follow the spirit of the [Contributor Covenant](https://www.contributor-covenant.org/): no harassment, assume good faith, keep it about the work.

## License

By contributing, you agree your contributions are licensed under the repository's [Apache-2.0 license](LICENSE).
