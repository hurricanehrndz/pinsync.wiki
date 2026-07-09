# Sync Model

This page explains *how* pinsync makes its guarantees. The short version: **one
manifest is the single source of truth, and every decision is derived from
comparing content hashes — never timestamps, never a directory listing.**

## The manifest is the source of truth

A manifest (schema **version 1**) is a deterministic JSON list of every regular
file under the sync root. Each entry records:

- `path` — relative, forward-slash separated
- `sha256` — lowercase hex of the full file content
- `size` — bytes
- `mode` — octal POSIX permission bits (e.g. `"0644"`)

Entries are sorted by `path`, so an identical tree always encodes to identical
bytes. Nothing outside the manifest influences push or pull decisions. See
**[[Layout]]** for where it lives in the bucket.

## Push: content first, manifest last

`push` never mutates a live snapshot mid-flight. It:

1. Walks the local root and hashes **every** regular file into a manifest.
2. Uploads all content objects (in parallel), each with a full-object SHA256
   checksum.
3. **Only after every content object succeeds**, uploads the manifest.

Because the manifest is written last, a reader either sees the previous complete
snapshot or the new complete one — never a mix. If any content upload fails, the
manifest is left untouched and the old snapshot remains the truth.

## Pull: fetch → hash → stage → swap

Each `pull` runs one cycle:

### 1. Fetch the manifest
Pull reads the manifest **before touching anything** under the destination. If
it can't be fetched or fails validation, the destination is left as-is.

### 2. Re-hash the live tree
Pull fully re-hashes the current destination — **no mtime fast-path, no hash
cache**. Integrity can only be established by reading the actual bytes. A missing
destination is simply an empty tree (first pull). This is what lets *locally
corrupted* files be detected: a file whose bytes drifted no longer matches its
manifest hash, so it's treated as changed.

### 3. Stage a verified sibling tree
Pull assembles the complete new tree in a sibling directory
(`<dest>.pinsync-tmp`) on the same filesystem. For each manifest entry it picks
the cheapest correct action:

| Situation | Action | Counter |
|---|---|---|
| Content **and** mode match the live file | **Hardlink** from the live tree | `linked` |
| Content matches, only **mode** differs (POSIX) | **Copy** locally with the new mode | `copied` |
| Content differs, or file is new/missing | **Download** from S3 | `downloaded` |

Hardlinking never mutates the live inode — a mode-only change is copied, not
`chmod`-ed in place. If a hardlink fails for any reason, pull falls back to a
local copy.

### 4. Verify every download
Each downloaded object is streamed to disk **while being hashed**, then checked
against the manifest entry independently of S3's own checksum. A byte that
doesn't match is rejected before it can go live (see *Handling mid-publish*
below).

### 5. Atomic swap
Once the sibling tree is complete and fully verified, pull swaps it in with two
renames — move `dest` aside to `<dest>.pinsync-old`, move the staged tree into
`dest`, then delete the old tree. The destination becomes the new tree in a
single rename; there is no window where it's partially updated. On **any**
failure before or during the swap, the staging tree is discarded and the
destination is left byte-for-byte untouched.

## Why it self-heals

- **Corrupted local file** → fails the hash comparison in step 2 → re-downloaded
  and verified.
- **Extraneous local file** (not in the manifest) → never staged → gone after
  the swap. Pull never issues a delete; unwanted files simply don't exist in the
  new tree.
- **Interrupted previous run** → recovered before the next sync starts (below).

> **Pull owns the destination directory exclusively.** Anything you place there
> that isn't in the manifest disappears at the next pull. Don't point pull at a
> directory you also write to by hand.

## Handling a mid-publish bucket

If `push` is running concurrently, pull might fetch a new manifest but download a
content object that's still the old version — a hash mismatch. Rather than fail,
pull treats a staged-hash mismatch as a signal to **re-fetch the manifest and
re-sync**, up to 3 attempts with a short backoff. If it still can't get a
consistent snapshot, it fails loudly rather than making a mismatched tree live.

## Crash recovery

Before any sync work, pull reconciles leftovers from an interrupted run:

- **Destination present, stale `*.pinsync-tmp` / `*.pinsync-old` around** →
  deleted. v1 discards partial staging rather than trusting it.
- **Destination missing but `*.pinsync-old` present** (a crash *between* the two
  swap renames) → the old tree is renamed back into place.

Rolling back and re-syncing converges to the same end state as rolling forward,
without ever trusting an unverified leftover tree.
