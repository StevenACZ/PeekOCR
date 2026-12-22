# Development guide

Back to the [README](../README.md). You need macOS 15 or later, an Apple Silicon Mac and Xcode with its command line tools.

## Daily Workflow

```bash
make format
make lint
make build
```

- `make format` formats changed Swift files with Xcode's bundled
  `swift-format`.
- `make lint` checks changed Swift files without editing them.
- `make ci-check` runs `lint + Debug build`.
- `make release-check` runs `lint + Release build + size check`.
- `make install-dev` rebuilds the signed Release app and reinstalls it to
  `/Applications` for fast local iteration without resetting macOS permissions.
- `make format-all` and `make lint-all` are explicit full-repo passes; use them
  only for a planned formatting migration.

Optional hooks:

```bash
make hooks-install
```

## Release Size

Release builds target Apple Silicon only. Measure a built app with:

```bash
make release
make size-check
```

The current Release bundle is expected to contain only:

- `Contents/MacOS/PeekOCR`
- `Contents/Frameworks/Sparkle.framework` (in-app updates)
- `Contents/Resources/Assets.car`
- `Contents/Resources/capture-shutter.m4a`
- `Contents/Resources/ATTRIBUTIONS.md`
- `Contents/Resources/es.lproj/Localizable.strings` and
  `Contents/Resources/en.lproj/Localizable.strings`
- standard bundle metadata and code signature files

## Public Repo Safety

Tracked and expected to be public:

- Source code, app assets required at runtime, resources, entitlements, Xcode
  project metadata, Makefile, formatting config, hook config, README,
  changelog, contributing notes, security notes, and license.

Ignored and intentionally private/local:

- `CLAUDE.md`, `AGENTS.local.md`, other files in `docs/`, `.codex/`, Xcode user data, build
  products, logs, crash reports, credentials, `.env*`, screenshots, recordings,
  DMGs, archives, and local signing files.

Before opening a PR, run:

```bash
make ci-check
git diff --check
```

## Tests

The `PeekOCR` scheme currently has no configured test action. Use
`make ci-check` as the current local gate.
