# 9auth

[![CI (master)](https://github.com/sandgorgon/9auth/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/sandgorgon/9auth/actions/workflows/ci.yml?query=branch%3Amaster)
[![CI (develop)](https://github.com/sandgorgon/9auth/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/sandgorgon/9auth/actions/workflows/ci.yml?query=branch%3Adevelop)

A pure-Go, zero-dependency identity and peer-trust primitive shared
across every 9-family program (`9vcs`, `9sh`, and others to come):
one per-install Ed25519 identity, one trust decision, instead of a
copy per project.

**Using 9sh, 9ramfs or 9vcs across machines?** You don't need to
write any code: the [guide](docs/GUIDE.md) shows how to find your
fingerprint, let another machine in, connect to one, and take access
away again.

```
go get github.com/sandgorgon/9auth
```

The package is named `auth`: `import auth "github.com/sandgorgon/9auth"`.

## Documentation

- [Guide](docs/GUIDE.md): identities, fingerprints, `authorized-peers`
  and `known-peers` for everyday use, with what each permission allows
  in each program and a troubleshooting table.
- [Reference](docs/REFERENCE.md): where the files are on each OS,
  their exact formats, the identity's key and certificate, the TLS
  configuration, the API, and security notes.
- API: [pkg.go.dev](https://pkg.go.dev/github.com/sandgorgon/9auth).
  Changes: [CHANGELOG.md](CHANGELOG.md). Contributing:
  [CONTRIBUTING.md](CONTRIBUTING.md).

## What it provides

- `Identity` — a long-lived Ed25519 keypair wrapped in a minimal
  self-signed X.509 certificate, persisted at
  `~/.config/9/identity.{key,cert}` (on macOS,
  `~/Library/Application Support/9`). `Load()` generates one on first
  use. `LoadFrom(dir)` does the same in an explicit directory, for a
  service whose identity belongs to it rather than to the user running
  it (a daemon keeping its key in its own data directory).
- `Fingerprint(pub)` / `(*Identity).Fingerprint()` / `FingerprintOf(cert)`
  — a stable SHA-256-of-public-key identifier for out-of-band
  exchange ("what's your fingerprint?").
- `ServerTLSConfig` / `ClientTLSConfig` — TLS 1.3 configs that
  authenticate the peer by exact fingerprint match instead of a CA
  chain. There is no CA in this design.
- `AuthorizedPeers` — a server-side allowlist (`fingerprint ->
  Permission`), file format modeled on `~/.ssh/authorized_keys`.
- `KnownPeers` — a client-side TOFU pin (`address -> fingerprint`),
  file format modeled on `~/.ssh/known_hosts`.

An install that already has an identity at the legacy
`~/.config/9vcs/identity.{key,cert}` path (from before this package
existed as its own module) has it copied forward automatically on
first `Load()` — the fingerprint, and every peer's existing pin of
it, survives the move.

## Quick start

```go
import auth "github.com/sandgorgon/9auth"

id, err := auth.Load()
if err != nil {
    log.Fatal(err)
}
fmt.Println("this install's fingerprint:", id.Fingerprint())

dir, _ := auth.ConfigDir()
authorized, _ := auth.LoadAuthorizedPeers(filepath.Join(dir, "authorized-peers"))
cfg := id.ServerTLSConfig(func(fp string) bool {
    return authorized.Allows(fp, auth.PermRead)
})
```

## Design

There is no certificate authority. Trust is established
out-of-band (a human compares fingerprints, or a TOFU prompt records
one on first connect) and enforced purely by exact fingerprint match
during the TLS handshake — `VerifyPeerCertificate` is the only gate,
so an unauthorized peer never reaches the application layer at all.

<!-- 9-family:start (the same text is in every 9-family README; edit all of them together) -->
## The 9 family

This repository is one of a set of programs and libraries that bring
Plan 9's ideas (everything is a file, a per-process namespace built
with `bind`, and the 9P protocol between programs and machines) to an
ordinary Linux or macOS terminal. Each one is useful alone.

| Repository | What it is |
|---|---|
| [9sh](https://github.com/sandgorgon/9sh) | A login shell with a per-process namespace and the kyu scripting language. The others meet in its namespace. **Start here.** |
| [9mux](https://github.com/sandgorgon/9mux) | A terminal multiplexer whose panes can also browse a 9P server: files, 9sh's jobs, its history. |
| [9ed](https://github.com/sandgorgon/9ed) | A text editor that shows a file as cards (functions, sections) and reads and writes through 9sh's namespace. |
| [9vcs](https://github.com/sandgorgon/9vcs) | Version control for a small team, built on 9P, with no hosting platform. |
| [9ramfs](https://github.com/sandgorgon/9ramfs) | An in-memory 9P file server: scratch space to bind into 9sh or share with another machine. |
| [9p](https://github.com/sandgorgon/9p) | The Go library for the 9P protocol that all of them use (client, server, namespaces), plus the small `9pc` and `9ps` tools. |
| [9auth](https://github.com/sandgorgon/9auth) | The Go library for the identity and peer trust they share for mutual TLS between machines. |
| [tui](https://github.com/sandgorgon/tui) | The Go terminal-UI library that 9sh, 9mux and 9ed are drawn with. |

**Getting started:** install 9sh first and read its
[guide](https://github.com/sandgorgon/9sh/blob/master/docs/guide.md),
then add the others as you need them.

**Versions that work together.** They talk to each other over 9P, and
not every mix of old and new releases works (9vcs v0.2, for example,
needs 9sh v0.24.0 or later to find a repository through 9sh's
namespace). This set is tested together: 9ramfs's end-to-end tests
run 9sh, 9ed, `9pc` and 9vcs's storage against 9ramfs at exactly these
versions. 9mux, which runs without the others, is tested on its own.

| 9sh | 9ed | 9mux | 9vcs | 9ramfs | 9p (`9pc`, `9ps`) | 9auth | tui |
|---|---|---|---|---|---|---|---|
| v0.26.1 | v0.19.0 | v0.6.4 | v0.2.2 | v0.1.2 | v0.12.3 | v0.2.1 | v0.20.0 |
<!-- 9-family:end -->

## Testing

```
go build ./...
go vet ./...
go test -race ./...
```
