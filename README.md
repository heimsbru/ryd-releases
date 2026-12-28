# ryd Releases & SDKs

Public distribution repository for **ryd** — a Kubernetes runtime for single-host deployments and multi-node clusters, written in Rust.

This repository hosts:
- **Downloadable binaries & offline bundles** on [GitHub Releases](https://github.com/heimsbru/ryd-releases/releases) (`ryd`, `rydctl`, host & container offline bundles, add-on packs, and `SHA256SUMS`).
- **Multi-arch container images** on GitHub Container Registry (`ghcr.io/heimsbru/ryd-releases`).
- **Polyglot SDKs** for Node.js/TypeScript, JVM/Kotlin, Ruby, and .NET via package registries and [GitHub Releases](https://github.com/heimsbru/ryd-releases/releases).
- **Machine-readable release indexes** in [`manifests/releases.json`](manifests/releases.json) and [`manifests/sdks.json`](manifests/sdks.json).

## Quick Install

Install the latest `ryd` and `rydctl` binaries (with SHA256 verification and an interactive `Y/N` prompt for the ryd VM):

```sh
curl -fsSL https://install.ryd.dev/install.sh | bash
```

Install a specific version:

```sh
curl -fsSL https://install.ryd.dev/install.sh | bash -s -- v0.2.0
```

Useful flags & environment variables:
- `--with-vm` / `--no-vm` (or `RYD_WITH_VM=1|0`) — include or skip VM setup without prompting.
- `--no-modify-path` (or `NO_MODIFY_PATH=1`) — skip updating shell profile files.
- `RYD_INSTALL` — custom installation root (default: `$HOME/.ryd`).

## Manual Install (Offline Container Bundle)

```sh
(
  set -eu
  version="<release-tag>" # e.g. v0.2.0
  arch="amd64"            # or arm64
  base="https://github.com/heimsbru/ryd-releases/releases/download/$version"
  cli="rydctl-linux-$arch"
  bundle="ryd-$version-linux-$arch-container-offline.tar.gz"

  for file in "$cli" "$bundle" SHA256SUMS; do
    curl --fail --location "$base/$file" --output "$file"
  done
  sha256sum --check --ignore-missing SHA256SUMS
  chmod +x "$cli"
  sudo "./$cli" install --run-mode=container --offline-install="./$bundle"
)
```

## Container Image

```sh
docker pull ghcr.io/heimsbru/ryd-releases:latest
```

## Documentation

- [Installation Guide](docs/installation.md) — container and host offline bundle installation, verification, and cluster access.
- [Polyglot SDKs](docs/sdks.md) — installing and using the Node.js, JVM/Kotlin, Ruby, and .NET SDKs.
- [Release Manifests](manifests/) — machine-readable JSON indexes for automated tooling.
