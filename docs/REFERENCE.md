# 9auth reference

The files 9auth keeps, their exact formats, the TLS it sets up, and
its Go API. The [guide](GUIDE.md) covers using it day to day.

## Where the files are

Everything lives in one directory per user account, **the config
directory**: `9` inside Go's [`os.UserConfigDir`](https://pkg.go.dev/os#UserConfigDir).

| OS | Config directory |
|---|---|
| Linux and other Unix | `$XDG_CONFIG_HOME/9`, or `~/.config/9` when that is unset |
| macOS | `~/Library/Application Support/9` |

It is created with mode 0700 when first needed. `ConfigDir()` returns
it. The 9-family docs write `~/.config/9` for short.

| File | Written by | Read by |
|---|---|---|
| `identity.key` | `Load` (first use), mode 0600 | `Load` |
| `identity.cert` | `Load` (first use), mode 0644 | `Load` |
| `authorized-peers` | you | servers (`LoadAuthorizedPeers`) |
| `known-peers` | clients (`RememberPeer`), mode 0600 | clients (`LoadKnownPeers`) |

A program may keep an `authorized-peers` file elsewhere: 9vcs keeps
one per repository in `.9vcs/`, and a service with its own identity
(`LoadFrom`) usually keeps both there.

## The identity

- **The key** is Ed25519, stored as a PEM `PRIVATE KEY` block (PKCS
  #8). Any other key type is refused.
- **The certificate** is a self-signed X.509 certificate for that key,
  stored as a PEM `CERTIFICATE` block: subject `CN=9auth`, a random
  128-bit serial, valid from an hour before it was made for 100 years.
  It exists only because TLS needs a certificate; nothing checks its
  subject or dates.
- **The fingerprint** is the SHA-256 of the raw 32-byte Ed25519 public
  key, as 64 lowercase hex digits. It depends only on the key, so a
  regenerated certificate for the same key keeps the fingerprint.
- `Load()` reads `identity.key` and `identity.cert` from the config
  directory. If `identity.key` doesn't exist, it makes a new identity
  and writes both. A file that exists but can't be read or parsed is
  an error; nothing is overwritten.
- `LoadFrom(dir)` does the same in `dir` (created mode 0700), for an
  identity that belongs to a service rather than to a user.
- **Migration from 9vcs.** Before 9auth was its own module, 9vcs kept
  the identity in `9vcs` inside the config base directory
  (`~/.config/9vcs`). If the new files are both missing and the old
  ones exist, `Load()` copies them over first, keeping the
  fingerprint. `LoadFrom` never does this.

## authorized-peers

The server side: who may connect, and what they may do.

```
# comment
<fingerprint> <permission>
```

- One peer per line: exactly two words separated by spaces or tabs.
  Leading and trailing space is ignored. Blank lines and lines whose
  first non-space character is `#` are ignored; a `#` after the two
  words is an error (three words).
- `<fingerprint>` is compared as written, so use the 64 lowercase hex
  digits a program prints.
- `<permission>` is `read`, `propose` or `write`. Each includes the
  ones before it.
- If a fingerprint appears twice, the later line wins.
- A missing file means nobody is authorized; it is not an error.
- An error names the file and line: `path:3: expected "<fingerprint>
  <permission>", got "..."`, or `path:3: auth: unknown permission
  "admin" (want read, propose, or write)`.

When a program rereads it is up to the program (see the
[guide](GUIDE.md#letting-another-machine-in)).

## known-peers

The client side: which fingerprint each address turned out to have.

```
<address> <fingerprint>
```

- Same rules as `authorized-peers`, with an address in place of the
  fingerprint and a fingerprint in place of the permission.
- An address is matched as written: `buildbox:2049` and
  `10.0.0.5:2049` are different entries even when they are the same
  machine.
- `RememberPeer(path, addr, fingerprint)` adds or replaces one
  address's entry and rewrites the file, sorted by address, mode 0600.
  Comments in the file are not kept when it does.

## TLS

`ServerTLSConfig(accept)` and `ClientTLSConfig(accept)` return a
`*tls.Config`:

- TLS 1.3 only.
- Both sides present their identity's certificate; the server requires
  one from the client.
- No certificate authority and no host names. Go's chain verification
  is turned off, and `VerifyPeerCertificate` computes the peer's
  fingerprint and calls `accept(fingerprint)` instead. If it returns
  false, the handshake fails, so a peer you don't accept never reaches
  your application.

Typical `accept` functions:

```go
// Server: anyone in authorized-peers.
peers, err := auth.LoadAuthorizedPeers(path)
cfg := id.ServerTLSConfig(func(fp string) bool { return peers.Allows(fp, auth.PermRead) })

// Client: exactly this fingerprint.
cfg := id.ClientTLSConfig(func(fp string) bool { return fp == want })
```

After the handshake, find out who connected, and so their permission,
with `auth.FingerprintOf(conn.ConnectionState().PeerCertificates[0])`.
Check the permission for each operation: the handshake only says the
peer is in the file.

To reread `authorized-peers` without restarting, load it inside
`accept` (on every handshake) instead of once, as 9ramfs does.

**Trust on first use.** For a client connecting to an address it has
no fingerprint for, load `known-peers`; if the address is missing,
accept any fingerprint for this one connection, show it to the user,
and call `RememberPeer` only once they agree. If the address is there,
accept only the remembered fingerprint.

## API

| Name | Does |
|---|---|
| `Load()`, `LoadFrom(dir)` | The identity, made on first use. |
| `(*Identity).Fingerprint()` | Its fingerprint. |
| `(*Identity).TLSCertificate()` | Its `tls.Certificate`, for a `tls.Config` of your own. |
| `(*Identity).ServerTLSConfig(accept)`, `ClientTLSConfig(accept)` | See [TLS](#tls). |
| `Fingerprint(pub)`, `FingerprintOf(cert)` | The fingerprint of a public key or a certificate. |
| `ConfigDir()` | The config directory, created if needed. |
| `LoadAuthorizedPeers(path)`, `(AuthorizedPeers).Allows(fp, need)` | Parse `authorized-peers`; whether a fingerprint has at least `need`. |
| `Permission`: `PermRead`, `PermPropose`, `PermWrite`; `ParsePermission(s)` | The three levels, ordered. |
| `KnownPeersPath()`, `LoadKnownPeers(path)`, `RememberPeer(path, addr, fp)` | `known-peers`. |

The package is named `auth`: `import auth "github.com/sandgorgon/9auth"`.
It depends only on the Go standard library.

## Security notes

- Everything rests on `identity.key`. 9auth writes it 0600 inside a
  0700 directory; keep it that way, and out of backups others can
  read.
- There is no revocation list and no expiry. Removing a fingerprint
  from `authorized-peers` is the revocation, and a server that reads
  the file once keeps the old list until it restarts.
- A fingerprint only proves which key the peer holds. Whether that key
  belongs to the person you think depends on how you got the
  fingerprint: get it over a channel you trust.
- TLS 1.3 encrypts and authenticates the whole connection, in both
  directions.
