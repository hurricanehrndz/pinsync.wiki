# Migrating from aws s3 sync

You already have a bucket populated by `aws s3 sync` from a local tree, and you
want devices to start mirroring it with `pinsync pull` — without re-uploading
every byte. The content is already in S3; all that's missing is the one thing
pinsync reads first: a **manifest**. This page adopts that bucket in place.

> The examples use AWS-form commands and assume credentials are configured (see
> [[Push and Pull#credentials]]); against an S3-compatible store such as MinIO,
> add `-endpoint-url`.

## Preconditions

- You **still have the local source tree** — the same `./config-tree` that
  `aws s3 sync` uploaded. Adoption builds the manifest from this tree, so it must
  match what's in the bucket.
- The bucket/prefix was populated **from that tree** by `aws s3 sync` (`s3://my-bucket/cfg/prod`).
- `pinsync` is installed on the machine that holds the source tree (adopting is a
  `push`, so this is a POSIX host — see [[Push and Pull]]).

> **If the local tree is gone, adoption is out of scope.** A manifest records a
> full-content SHA256 and POSIX mode for every file; neither can be recovered
> from an `aws s3 sync` bucket (its stored checksums are usually CRC-family
> and/or multipart composites, not the full-object SHA256 pinsync needs, and S3
> keeps no POSIX modes). Rebuild the tree, or publish it fresh with a plain
> `pinsync push`.

## Why a manifest is needed

`pinsync pull` fetches `<prefix>/manifest.json` **before touching anything** and
treats it as the single source of truth — it never lists the bucket. An
`aws s3 sync` bucket has all the content objects but **no manifest**, so it is
invisible to pull until one is published. See [[Sync Model]] for why the manifest
is the only thing pull trusts, and [[Layout]] for where it lives.

Adoption creates that manifest from your local tree and publishes **only the
manifest** — the content bytes are already in S3, so nothing is re-uploaded.

## Step 1 — preview the adoption

Confirm the file set pinsync would describe, without writing anything:

```sh
pinsync push -adopt -dry-run -bucket my-bucket -prefix cfg/prod ./config-tree
```

```
would adopt: publish manifest describing 3 files to s3://my-bucket/cfg/prod (no content uploaded)
```

The count should match the tree you originally synced. If it's off, the local
tree drifted from what's in the bucket — reconcile that before adopting.

## Step 2 — publish the manifest

```sh
pinsync push -adopt -bucket my-bucket -prefix cfg/prod ./config-tree
```

```
adopted: published manifest for 3 files to s3://my-bucket/cfg/prod (no content uploaded)
```

This uploads **only** `manifest.json`. No content object is re-uploaded — `-adopt`
skips the diff-and-upload phase entirely and trusts that the bytes named in the
manifest are already present in S3. The next step proves that trust is warranted.

## Step 3 — verify by round-trip

`-adopt` published a manifest built from your local tree; it did **not** check
that S3 actually holds those bytes. Prove the whole snapshot is sound by pulling
it into a throwaway directory and comparing back to the source:

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /tmp/pinsync-verify
diff -r ./config-tree /tmp/pinsync-verify
```

```
pulled 3 files: 3 downloaded, 0 linked, 0 copied
```

A clean `pull` and a silent `diff -r` mean adoption is sound:

```mermaid
flowchart LR
  A["build manifest M<br/>from local source"] --> B["-adopt push:<br/>PUT manifest only<br/>(content already in S3)"]
  B --> C{"pull into /tmp/pinsync-verify:<br/>every object downloaded<br/>and re-hashed vs M"}
  C -->|hash mismatch| G["drift: S3 bytes do not<br/>match the manifest"]
  C -->|clean| D{"diff -r source<br/>vs pulled tree"}
  D -->|identical| F["adoption sound: manifest,<br/>S3 content, and source agree"]
  D -->|differs| G2["drift: source no longer matches<br/>the published snapshot"]
  G --> H["repair: pinsync push -full,<br/>then re-run the round-trip"]
  G2 --> H
```

The two legs close the loop:

- **Pull proves S3 content matches the manifest.** Every downloaded object is
  hashed as it lands and checked against its manifest entry, independently of
  S3's own checksum. A non-error `pull` into an empty directory is itself the
  proof that every referenced object exists and hash-matches. See
  [[Sync Model#pull-fetch--hash--stage--swap]].
- **`diff -r` closes the loop to the local tree.** With S3↔manifest already
  proven by the pull, a byte-identical pulled tree means the manifest — and
  therefore S3 — faithfully represents your source.

Note the round-trip verifies **content only**. It cannot check permission bits:
pull applies the manifest's modes to the files it writes, so the pulled tree
carries whatever modes adoption recorded — see the mode-bits caveat below.

If the pull fails with a hash mismatch, or the trees differ, the S3 bytes
drifted from your local tree (an `aws s3 sync` that raced an edit, an
out-of-band overwrite, corruption). Repair it by re-uploading the content in
full:

```sh
pinsync push -full -bucket my-bucket -prefix cfg/prod ./config-tree
```

`-full` skips the differential diff and re-uploads every file, then re-publishes
the manifest last. Re-run Step 3 to confirm the round-trip is now clean.

## Step 4 — cut over

Once the round-trip is clean, adoption is complete:

- **Point consumers at `pinsync pull`.** Devices mirror the tree atomically and
  self-heal on every run (see [[Push and Pull]]).
- **Use plain `pinsync push` for ongoing updates.** After adoption, a normal
  push is differential — it fetches the remote manifest, diffs it against your
  local tree, and uploads **only** changed files, manifest last:

  ```sh
  pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
  ```

  ```
  pushed 1 of 3 files (2 unchanged) to s3://my-bucket/cfg/prod
  ```

  A push with nothing changed uploads nothing and reports
  `up to date: 3 files unchanged at s3://my-bucket/cfg/prod`.

Retire `aws s3 sync` for this prefix at this point.

## Caveats

- **POSIX mode bits are not recovered from S3.** Adopt records the modes of your
  **local** tree, because S3 stores none. Whatever permission bits the source
  files carry are what every consumer will get. Verify they're correct *before*
  Step 2 — the Step 3 round-trip cannot surface a wrong mode, because pull
  applies the manifest's modes to everything it writes.
- **Cheap remote verification is unreliable here, hence the round-trip.**
  `aws s3 sync` typically uploads with CRC-family checksums and sends large files
  multipart, whose stored ETag/checksum is a per-part composite. A single-shot
  SHA256 comparison against those objects won't match, so you cannot verify the
  bucket cheaply by comparing checksums without downloading — Step 3 downloads
  and re-hashes instead.
- **Don't run `aws s3 sync` and pinsync against the same prefix during the
  transition.** A concurrent `aws s3 sync` can overwrite content out from under a
  published manifest, breaking the atomic-snapshot invariant. Cut over cleanly.
- **Orphaned objects are never deleted.** pinsync issues no deletes and never
  lists the bucket. On any push after adoption, `pinsync push -dry-run` reports
  paths that were in the previous manifest but are gone from your local tree as
  `would orphan <path>`; they stay in the bucket, simply unreferenced. Objects
  that `aws s3 sync` left behind but that were never in a manifest are likewise
  harmless — pull only ever fetches what the current manifest names.
- **`pinsync push -full` is the repair path.** For out-of-band S3 corruption or
  drift that differential push would skip (it trusts the remote manifest), `-full`
  forces a complete re-upload. It is mutually exclusive with `-adopt`.
