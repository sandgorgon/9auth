# A guide to 9auth

9auth is how 9-family programs on different machines know who they are
talking to. You meet it as a user when you let another machine into
your 9sh, 9ramfs or 9vcs, or connect to one of theirs. This guide is
about that. If you are writing a program that uses 9auth, read it too,
then the [reference](REFERENCE.md).

## The idea in three sentences

Each machine (strictly, each user account on a machine) has one
**identity**: a key pair made the first time any 9-family program
needs it. The identity is known by its **fingerprint**, 64 hex digits
that you can read out, paste or compare. There are no passwords and no
certificate authority: a machine lets in exactly the fingerprints you
list, and a client remembers the fingerprint of each machine it
connects to and refuses one that changes.

It works like SSH keys: `authorized-peers` is the
`authorized_keys`, and `known-peers` the `known_hosts`.

## Your fingerprint

Any 9-family program that talks to other machines prints it:

```
$ 9sh -fingerprint
d7e54a1e0c4b...952e47
```

`9ramfs -fingerprint` and `9vcs identity show` print the same one, since
every program on the account shares the identity. If none has needed
it yet, the command makes it.

A fingerprint is not a secret: share it however you like. What matters
is that the other side gets **your** fingerprint and not someone
else's, so give it over a channel you trust (in person, a chat you
already use, a signed email), or compare it read aloud.

## Letting another machine in

On the machine that serves (call it **buildbox**), add the client's
fingerprint and what it may do to the `authorized-peers` file:

```
buildbox$ echo "d7e54a1e0c4b...952e47 write" >> ~/.config/9/authorized-peers
```

One line per peer: the fingerprint, a space, and a permission. Blank
lines and lines starting with `#` are ignored, so you can label them:

```
# my laptop
d7e54a1e0c4b...952e47 write
# Sam's laptop: can look and suggest, not change
5b1c09ff0e2a...0a9d11 propose
```

The three permissions, from least to most:

| Permission | In general |
|---|---|
| `read` | Look only. |
| `propose` | Look, and add new things, but not change or delete what is there. |
| `write` | Everything. |

Each program says exactly what they mean for it:

| Program | Its `authorized-peers` | `read` | `propose` | `write` | Rereads the file |
|---|---|---|---|---|---|
| 9sh (`-serve`) | `~/.config/9/` | list and read files, read job status | also write and create files, run programs | also delete and rename | when 9sh restarts |
| 9ramfs (`-tls`) | `~/.config/9/`, or the `-identity` directory | walk, read, stat | also create and write files | also remove, rename, truncate, change modes | on every connection |
| 9vcs (`serve`) | `.9vcs/` in the repository | fetch history | also post a proposal to `/offers` | also move branches | when `serve` restarts |

On macOS the `~/.config/9` directory is
`~/Library/Application Support/9` (see the
[reference](REFERENCE.md#where-the-files-are)).

## Connecting to another machine

The first time you connect to a machine, you have to know its
fingerprint, for the same reason it has to know yours. Get it from
whoever runs it (`9sh -serve` and `9ramfs -tls` print it when they
start), then give it on the first connection. In 9sh:

```
9sh> bind dial("buildbox:2049", "6c03496bf060...ab41"), /n/buildbox
```

The client checks that the machine presents exactly that fingerprint,
and remembers it in `known-peers` (one `<address> <fingerprint>` line
per machine). From then on, the address alone is enough:
`dial("buildbox:2049")`. 9vcs takes `-peer-fingerprint <hex>` on
`import` and `reconcile` for the same purpose; without it, 9vcs asks
whether to trust a machine it hasn't seen before.

If a machine ever presents a different fingerprint from the one
remembered, the connection is refused: either its identity was
replaced (it was reinstalled, say) or something is in the way. Find
out which before you accept the new one. Then, in 9sh, delete the
machine's line from `known-peers` and dial it with the new
fingerprint; in 9vcs, give the new one with `-peer-fingerprint` once.

## Taking access away

Delete the peer's line from `authorized-peers`. 9ramfs stops letting
it in on its next connection; for 9sh and `9vcs serve`, restart the
server, and do it at once if the key may have been stolen.

## A new machine, or a reinstalled one

The identity is two files: `identity.key` (the private key, mode
0600) and `identity.cert`. Copy both to the same place on another
account to keep the same fingerprint, so peers keep trusting it.
Otherwise the new install makes a new identity, and every machine that
trusted the old fingerprint needs the new one instead.

**Never share `identity.key`.** Anyone with it can be you to every
machine that trusts your fingerprint. If it leaks, delete both files
(a new identity is made next time), and remove the old fingerprint
from every `authorized-peers` that has it.

## When something goes wrong

| What you see | Likely cause |
|---|---|
| The server closes the connection during the handshake | Your fingerprint isn't in its `authorized-peers`, or the server hasn't reread the file since it was added. |
| Connected, but an operation is refused (permission denied) | Your permission is lower than it needs: `read` for a write, or `propose` for a delete. |
| A refusal naming a fingerprint you didn't expect | The machine's identity changed since you remembered it (see [Connecting](#connecting-to-another-machine)). |
| `expected "<fingerprint> <permission>"` with a line number | A line in `authorized-peers` with more or fewer than two words. A comment must be on its own line. |
| `unknown permission` | A permission other than `read`, `propose` or `write`. |
