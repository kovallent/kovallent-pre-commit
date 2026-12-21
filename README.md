# kovallent-pre-commit

[pre-commit](https://pre-commit.com) hooks for [Kovallent](https://github.com/kovallent/kovallent), installed from its prebuilt binary wheels.

```yaml
repos:
  - repo: https://github.com/kovallent/kovallent-pre-commit
    rev: v0.18.0
    hooks:
      - id: kov          # audits staged Python, notebooks and config files
      - id: kov-contract # validates .kovallent.yaml when it changes
      - id: kov-strict   # manual stage: pre-commit run kov-strict --hook-stage manual --all-files
```

Kovallent's own hooks are `language: rust`, so pre-commit builds Kovallent from source on first run: every contributor needs Rust and a C compiler, and waits through a compile. This repository declares the same hooks, with the same `files` patterns, as `language: python` and pins `kovallent==0.18.0`, which pip installs from the prebuilt wheels Kovallent publishes to PyPI (Linux x86_64 and aarch64, glibc and musl; macOS x86_64 and arm64; Windows x86_64). Nobody needs a toolchain and nothing compiles. A platform without a wheel falls back to building Kovallent's source distribution, which needs Rust again. This repository's version follows Kovallent's: tag `vX.Y.Z` pins `kovallent==X.Y.Z`, and CI fails if the two ever differ.

## Renamed from kv-cli

From v0.18.0 this repository is `kovallent/kovallent-pre-commit` (it was `kv-cli-pre-commit`), it pins `kovallent` (it pinned `kv-cli`), and the hook ids are `kov`, `kov-contract` and `kov-strict`. The old ids `kv-cli`, `kv-cli-contract` and `kv-cli-strict` still run the same hooks, so a config that `pre-commit autoupdate` moved to v0.18.0 keeps working. Change the ids and the `repo:` URL when you can: the old ids will be removed in a later release.
