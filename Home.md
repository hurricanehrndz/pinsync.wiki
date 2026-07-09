# pinsync

**pinsync keeps a directory on a fleet of devices byte-for-byte identical to a
tree you publish once to object storage — safely, atomically, and without ever
trusting the network or the local disk to have gotten it right.**

You publish a config tree from CI with `push`; every device mirrors it down
with `pull`. A device that was offline, half-synced, or had its files corrupted
converges to the exact published tree on the next run — by construction, not by
guesswork.

---

## Why pinsync

- **Atomic snapshots.** A device only ever sees a *complete* published tree,
  never a half-written one. The destination directory is swapped into place in
  a single rename.
- **Verified end to end.** Every file is content-addressed by SHA256. A
  corrupted or truncated download can't slip through — it's re-hashed and
  rejected before it's ever made live.
- **Self-healing.** Locally corrupted files, leftover junk, or an interrupted
  previous run all converge to the correct tree. No manual cleanup.
- **No listing, no delete phase.** pull reads one manifest and fetches exactly
  what it names — nothing more. Extraneous local files simply don't survive the
  swap.
- **Cheap re-syncs.** Unchanged files are hardlinked from the existing tree
  instead of re-downloaded, so a no-op pull moves almost no bytes.

See **[[Sync Model]]** for how these guarantees are built, and
**[[Push and Pull]]** for exactly what each command does.

---

## Requirements

| | |
|---|---|
| **Runtime** | A single static binary — no runtime dependencies. |
| **Build** | Go 1.26+ (only if building from source). |
| **Credentials** | AWS credentials via the standard SDK chain, or IAM Roles Anywhere on managed devices. See [[Push and Pull#credentials]]. |
| **Network** | Reachability to your S3 (or S3-compatible) endpoint. |

### Supported platforms

| Platform | `push` | `pull` | Notes |
|---|:---:|:---:|---|
| Linux (amd64) | ✅ | ✅ | Pure Go, no C toolchain. |
| macOS (arm64 / amd64) | ✅ | ✅ | Roles Anywhere via Keychain. |
| Windows (amd64) | ⛔ | ✅ | Roles Anywhere via CNG. |

> `push` runs on any **POSIX** platform (Linux and macOS) — it records POSIX
> permission bits, so **only Windows is rejected**, where those bits would be
> synthetic. The intended workflow is **push from CI, pull on devices (macOS /
> Windows / Linux)**.

### Supported data stores

pinsync speaks the **S3 API**. That means:

- **AWS S3** — the default.
- **S3-compatible object stores** (e.g. **MinIO**) — point pinsync at them with
  `-endpoint-url`, which also switches on path-style addressing.

There is no other backend; the manifest and content are plain S3 objects.

---

## Quick start

Publish a tree from CI:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

Mirror it onto a device:

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /etc/myapp
```

For what lands where in the bucket, see **[[Layout]]**.

---

## Where to next

- **[[Layout]]** — what the published tree and manifest look like in S3.
- **[[Sync Model]]** — the manifest, atomicity, verification, and self-healing.
- **[[Push and Pull]]** — every flag, the output you'll see, and what to expect.
