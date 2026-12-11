# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project intends to follow [Semantic Versioning](https://semver.org/)
once a first tagged release is cut.

## [Unreleased]

## [0.2.1] - 2026-12-11

### Added

- Documentation: a [guide](docs/GUIDE.md) for people using 9-family
  programs across machines (fingerprints, `authorized-peers`,
  `known-peers`, what each permission allows in 9sh, 9ramfs and 9vcs,
  revoking access, moving an identity, troubleshooting), and a
  [reference](docs/REFERENCE.md) (file locations on Linux and macOS,
  exact file formats, the key and certificate, TLS, the API, security
  notes).
- Release pages, with this CHANGELOG's notes, for every tag.

### Changed

- The README links the docs, says where the files are on macOS, shows
  the import, and describes the rest of the 9 family.

## [0.2.0] - 2026-11-22

### Added

- `LoadFrom(dir)`: loads or generates an identity in an explicit
  directory instead of the shared `~/.config/9`, for services whose
  key belongs to the service rather than to the user running it (a
  daemon keeping its identity in its own data directory). Creates the
  directory with mode 0700 if needed, and never runs the legacy 9vcs
  migration that `Load()` does. Needed by `polydb`'s server.

## [0.1.0] - 2026-08-28

### Added

- Initial extraction of `9vcs`'s `identity` package into its own
  module, generalized so it isn't 9vcs-specific: `Identity`,
  `Fingerprint`/`FingerprintOf`, `ConfigDir` (now `~/.config/9`),
  `Load`, `KnownPeers`/TOFU pinning, `AuthorizedPeers`/`Permission`,
  and TLS 1.3 fingerprint-pinned `ServerTLSConfig`/`ClientTLSConfig`.
  One identity, one trust decision, shared across every 9-family
  program (9vcs, 9sh, ...) instead of a copy per project.
- Legacy migration: `Load()` copies an existing 9vcs-local identity
  at `~/.config/9vcs/identity.{key,cert}` forward to the new
  `~/.config/9` path on first run, preserving the fingerprint (and
  every peer's existing pin of it) across the path change.
