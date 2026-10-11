# Sync model

This page explains how pinsync keeps its promises. In short, one manifest is
the source of truth, and push and pull decide everything by comparing SHA256
hashes. Neither looks at timestamps, and pull never lists the bucket. Only
`prune` uses timestamps, for its safety window.

## The manifest is the source of truth

A manifest (schema version 1) is a JSON list of every regular file under the
sync root. Each entry records:

- `path`, relative and forward-slash separated
- `sha256`, lowercase hex of the whole file
- `size` in bytes
- `mode`, the octal POSIX permission bits, such as `"0644"`

Entries are sorted by `path`, so the same tree always encodes to the same bytes.
Pull trusts nothing but the manifest. Push also asks S3 whether each object
still matches its manifest entry, as step 3 below describes. [[Layout]] shows
where it lives in the bucket.

## Push: content first, manifest last

Push never touches the live manifest until the new content is in place. It:

1. Walks the local root and hashes every regular file into a new manifest.
2. Fetches the remote manifest and compares it with the new one. A file whose
   path and SHA256 match is a candidate for skipping. Every other file needs
   uploading. The first push to a prefix has no remote manifest, so it uploads
   everything.
3. Checks each skip candidate with `HeadObject`. The object's stored SHA256 and
   size must match the manifest entry. If the object is missing, has no stored
   SHA256, has a multipart (composite) checksum, or doesn't match, push uploads
   it again and counts it as repaired.
4. Uploads the files from steps 2 and 3 in parallel. Each upload carries the
   manifest's SHA256 and size, so S3 rejects it if the file changed on disk
   after push hashed it.
5. Uploads the new manifest, but only after every content upload succeeded.
   A normal push skips this when the remote manifest is already identical.

Because the manifest goes last, a reader sees either the previous complete
snapshot or the new one, never a mix. If any upload fails, push leaves the old
manifest in place and the old snapshot stays the truth.

Step 3 is what makes the bucket repair itself. A push that died after
uploading content but before writing its manifest, or someone overwriting an
object by hand, would otherwise leave an object that disagrees with the
manifest forever, since later pushes would keep skipping it.

`-full` skips steps 2 and 3, uploads every file, and always rewrites the
manifest. `-adopt` skips everything except step 5. See [[Migrating from aws s3 sync]].

pinsync uploads every object in a single part, which limits objects to 5 GB.

## Pull: fetch, hash, stage, swap

Each `pull` runs one cycle.

### 1. Fetch the manifest

After crash recovery (below), pull reads the manifest before it changes
anything under the destination. If the manifest can't be fetched or doesn't
validate, pull stops there and the destination stays as recovery left it.

### 2. Re-hash the live tree

Pull re-hashes the whole current destination. It has no mtime shortcut and no
hash cache, because only reading the bytes proves they're intact. A missing
destination counts as an empty tree, which is the first pull. This is how pull
catches local corruption: a file whose bytes changed no longer matches its
manifest hash, so pull treats it as changed.

### 3. Stage the new tree beside the old one

Pull builds the complete new tree in `<dest>.pinsync-tmp`, on the same
filesystem as the destination. For each manifest entry it picks the cheapest
correct action:

| Situation | Action | Counter |
|---|---|---|
| Content and mode match the live file | Hardlink it from the live tree | `linked` |
| Content matches, only the mode differs (POSIX) | Copy it locally with the new mode | `copied` |
| Content differs, or the file is new or missing | Download it from S3 | `downloaded` |

A hardlink never changes the live file. That's why a mode-only change gets a
copy instead of a `chmod` in place. If a hardlink fails, pull falls back to a
local copy.

### 4. Check every download

Pull hashes each object while it streams to disk and compares the result with
the manifest entry, separately from any checksum S3 reports. A mismatch never
goes live. See "A bucket in the middle of a push" below.

### 5. Swap

Once the staged tree is complete and verified, pull renames `dest` to
`<dest>.pinsync-old`, renames the staged tree to `dest`, and deletes the old
tree. The destination flips to the new tree in one rename, with no partly
updated moment. If anything fails before the swap, pull discards the staged
tree and leaves the destination exactly as it was. If the second rename fails,
pull renames the old tree back. In the rare case that rename fails too, the old
tree waits at `<dest>.pinsync-old` and the next pull puts it back.

## Why local damage heals

- A corrupted local file fails the hash check in step 2, so pull downloads and
  verifies it again.
- A file that isn't in the manifest never gets staged, so it's gone after the
  swap. Pull never deletes individual files. The new tree simply doesn't have
  them.
- An interrupted earlier run gets recovered before the next sync starts. See
  "Crash recovery" below.

> Pull owns the destination directory. Anything you put there that isn't in
> the manifest disappears on the next pull, so don't point pull at a directory
> you also edit by hand.

## A bucket in the middle of a push

When a push runs at the same time, pull may fetch the new manifest and then
download an object that's still the old version, which fails the hash check.
Pull takes that as a sign to fetch the manifest again and redo the sync, up to
3 attempts with a short pause between them. If it still can't get a consistent
snapshot, it fails instead of installing a mismatched tree.

## Crash recovery

Before any sync work, pull cleans up after an interrupted run:

- If the destination exists, pull deletes any stale `*.pinsync-tmp` or
  `*.pinsync-old` tree. It throws away partial staging instead of trusting it.
- If the destination is missing but `*.pinsync-old` exists, the crash happened
  between the two swap renames, so pull renames the old tree back into place.

Rolling back and syncing again ends in the same state as rolling forward, and
pull never has to trust an unverified leftover tree.

## Pruning

Push never deletes. When a file changes or leaves the tree, its old object stays
in the bucket with no manifest pointing at it. `prune` lists the prefix and
deletes those objects. It keeps the manifest and anything modified within
`-min-age`, because a push in progress has uploaded content that its manifest
doesn't reference yet. See [[Push and Pull#prune-delete-unreferenced-objects]].
