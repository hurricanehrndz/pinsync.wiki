# pinsync

pinsync publishes a directory to S3 and mirrors it onto other machines, byte for
byte. You run `push` wherever the source tree lives, and `pull` wherever a copy
should exist. Each pull checks every byte against the published manifest and
swaps the finished tree into place with one rename. A machine that was offline,
half-synced or had a file corrupted gets the exact published tree on its next
pull.

Pushing config from CI to a fleet of managed laptops is the case it was built
for. It works just as well from a workstation to one server, or between two
laptops.

## What you get

- **Whole snapshots only.** Pull builds the new tree beside the destination and
  renames it into place, so nothing ever reads a half-updated directory.
- **Hash-checked downloads.** Pull hashes every file it downloads and compares
  it with the manifest's SHA256 before the file goes live. It doesn't rely on
  S3's checksum for this.
- **Permissions come along.** Push records each file's POSIX mode in the
  manifest, and pull applies it on Linux and macOS. `aws s3 sync` stores no
  permissions at all.
- **Local damage gets fixed.** Pull re-hashes the existing tree on every run.
  A corrupted file gets downloaded again, a stray file is left out of the new
  tree, and an interrupted earlier run is recovered first.
- **The bucket gets fixed too.** Before push skips an unchanged file, it checks
  the stored object's SHA256 and size. A missing or altered object gets
  uploaded again.
- **No-op runs are cheap.** Pull hardlinks unchanged files from the existing
  tree, so a pull with nothing new downloads nothing.

[[Sync Model]] explains how each of these works. [[Push and Pull]] covers every
flag and output line.

## Requirements

| | |
|---|---|
| Runtime | One static binary with no runtime dependencies. |
| Build | Go 1.26+, only if you build from source. |
| Credentials | The standard AWS SDK chain, or IAM Roles Anywhere on managed macOS and Windows devices. See [[Push and Pull#credentials]]. |
| Network | Access to your S3 or S3-compatible endpoint. |

### Platforms

| Platform | `push` | `pull` | Notes |
|---|:---:|:---:|---|
| Linux (amd64) | yes | yes | Pure Go, no C toolchain. |
| macOS (arm64, amd64) | yes | yes | Roles Anywhere through the Keychain. |
| Windows (amd64) | no | yes | Roles Anywhere through CNG. |

Push records POSIX permission bits, so it refuses to run on Windows, where those
bits would be made up. Linux and macOS can both push and pull.

### Storage

pinsync talks to the S3 API. That means AWS S3 by default, or any
S3-compatible store such as MinIO or RustFS through `-endpoint-url`, which also
turns on path-style addressing. The manifest and content are plain S3 objects,
and there is no other backend.

## Quick start

Publish a tree:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

Mirror it somewhere else:

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /etc/myapp
```

Clean up objects that no manifest references anymore:

```sh
pinsync prune -bucket my-bucket -prefix cfg/prod -apply
```

[[Layout]] shows what lands where in the bucket.

## Pages

- [[Layout]]: the published tree and manifest in S3.
- [[Sync Model]]: the manifest, the swap, verification and recovery.
- [[Push and Pull]]: commands, flags, output and pruning.
- [[Migrating from aws s3 sync]]: adopting a bucket that `aws s3 sync` filled.
