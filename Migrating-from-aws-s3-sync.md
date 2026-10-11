# Migrating from aws s3 sync

You have a bucket that `aws s3 sync` filled from a local tree, and you want
machines to mirror it with `pinsync pull`. The content is already in S3. What's
missing is the one thing pull reads first, a manifest. This page adopts the
bucket in place.

> The examples use AWS and assume credentials are set up (see
> [[Push and Pull#credentials]]). For an S3-compatible store such as MinIO, add
> `-endpoint-url`.

## Do you need to adopt?

Probably not, if the tree is cheap to upload. Run a plain push instead:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

With no manifest in the prefix yet, push uploads every file with its SHA256 and
then writes the manifest. Each object then carries a SHA256, which is what later
pushes check before skipping a file. Machines that already have the files
download nothing on their first pull, because their local hashes match.

Adopting doesn't avoid that upload, it only postpones it. `aws s3 sync` objects
usually have no stored SHA256, so the first normal push after adopting uploads
every file anyway (see step 4). Adopt only when machines must start pulling
before you can afford a full upload, for example a large tree on a slow link.
The rest of this page assumes that's your case.

## Before you start

- You still have the local source tree, the same `./config-tree` that
  `aws s3 sync` uploaded. Adoption builds the manifest from it, so it has to
  match the bucket.
- `aws s3 sync` filled `s3://my-bucket/cfg/prod` from that tree.
- `pinsync` is installed on the machine with the source tree. Adopting is a
  `push`, so that machine runs Linux or macOS.

> If the local tree is gone, adoption won't work. A manifest needs each file's
> full SHA256 and POSIX mode, and an `aws s3 sync` bucket has neither. Its stored
> checksums are usually CRC-family or multipart composites, and S3 keeps no
> POSIX modes. Rebuild the tree or publish it fresh with a plain `pinsync push`.

## Why a manifest is needed

`pinsync pull` fetches `<prefix>/manifest.json` before it touches anything and
trusts nothing else. It never lists the bucket. An `aws s3 sync` bucket has the
content but no manifest, so pull can't see it until one exists. [[Sync Model]]
explains why the manifest is all pull trusts, and [[Layout]] shows where it
lives.

`push -adopt` builds that manifest from your local tree and uploads only the
manifest. Pull can use the bucket right away, with no content re-uploaded.

## Step 1: preview the adoption

Check which files the manifest would describe, without writing anything:

```sh
pinsync push -adopt -dry-run -bucket my-bucket -prefix cfg/prod ./config-tree
```

```
would adopt: publish manifest describing 3 files to s3://my-bucket/cfg/prod (no content uploaded)
```

The count should match the tree you synced. If it doesn't, the local tree has
drifted from the bucket. Fix that before adopting.

## Step 2: publish the manifest

```sh
pinsync push -adopt -bucket my-bucket -prefix cfg/prod ./config-tree
```

```
adopted: published manifest for 3 files to s3://my-bucket/cfg/prod (no content uploaded)
```

This uploads only `manifest.json`. `-adopt` skips the compare, the object checks
and the uploads, and trusts that the bytes the manifest names are already in S3.
Step 3 proves that trust is deserved.

## Step 3: check with a round trip

`-adopt` didn't check that S3 holds the bytes your manifest describes. Pull into
a scratch directory and compare it with the source:

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /tmp/pinsync-verify
diff -r ./config-tree /tmp/pinsync-verify
```

```
pulled 3 files: 3 downloaded, 0 linked, 0 copied
```

A clean pull and a silent `diff -r` mean the adoption is sound:

```mermaid
flowchart LR
  A["build manifest M<br/>from local source"] --> B["-adopt push:<br/>PUT manifest only<br/>(content already in S3)"]
  B --> C{"pull into /tmp/pinsync-verify:<br/>every object downloaded<br/>and re-hashed vs M"}
  C -->|hash mismatch| G["drift: S3 bytes do not<br/>match the manifest"]
  C -->|clean| D{"diff -r source<br/>vs pulled tree"}
  D -->|identical| F["adoption sound: manifest,<br/>S3 content, and source agree"]
  D -->|differs| G2["drift: source no longer matches<br/>the published snapshot"]
  G --> H["repair: pinsync push,<br/>then run the round trip again"]
  G2 --> H
```

Each half proves something different:

- The pull proves the S3 content matches the manifest. Pull hashes every object
  as it lands and compares it with its manifest entry, separately from S3's own
  checksum. A pull into an empty directory that doesn't fail proves that every
  object the manifest names exists and matches. See
  [[Sync Model#pull-fetch-hash-stage-swap]].
- `diff -r` proves the manifest matches your local tree. With S3 and the
  manifest already shown to agree, an identical pulled tree means S3 holds
  exactly your source.

The round trip checks content only, not permissions. Pull applies the
manifest's modes to everything it writes, so the pulled tree has whatever modes
adoption recorded. See the caveat about modes below.

If the pull fails on a hash mismatch, or the trees differ, the bytes in S3 have
drifted from your local tree. An `aws s3 sync` that raced an edit, an overwrite
from somewhere else, or corruption can all cause it. Run a normal push to fix
it:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

Push checks every object it would skip and uploads the ones that don't match,
then publishes the manifest. Run step 3 again to confirm the round trip is clean.

## Step 4: cut over

Once the round trip is clean, adoption is done:

- Point machines at `pinsync pull`. They mirror the tree in one swap and fix
  local damage on every run. See [[Push and Pull]].
- Use plain `pinsync push` for updates.

Expect the first push after adoption to re-upload every file once:

```
pushed 3 of 3 files (3 repaired, 0 unchanged) to s3://my-bucket/cfg/prod
```

Push only skips a file after it confirms the object's stored SHA256, and
`aws s3 sync` objects usually don't have one. Recent AWS CLI versions default to
CRC checksums, and large files go up in multiple parts. That first push replaces
each object with a single-part upload that carries a SHA256. After that, pushes
upload only what changed:

```
pushed 1 of 3 files (2 unchanged) to s3://my-bucket/cfg/prod
```

A push with nothing changed uploads nothing and prints
`up to date: 3 files unchanged at s3://my-bucket/cfg/prod`.

Stop running `aws s3 sync` for this prefix now.

## Caveats

- **Modes come from your local tree.** S3 stores no permission bits, so adoption
  records the modes your source files have, and every machine that pulls gets
  them. Check them before step 2. The step 3 round trip can't catch a wrong mode,
  because pull applies the manifest's modes to everything it writes.
- **Don't run `aws s3 sync` and pinsync on the same prefix during the switch.**
  An `aws s3 sync` can overwrite content behind a published manifest. The next
  push repairs it, but until then pulls fail their hash check. Switch over in
  one go.
- **Leftover objects are harmless, and `prune` can clear them.** Pull only
  fetches what the current manifest names. Objects that `aws s3 sync` left
  behind, and objects a later push stopped referencing, stay in the bucket until
  you run `pinsync prune`. See [[Push and Pull#prune-delete-unreferenced-objects]].
  `push -dry-run` lists paths that dropped out of the manifest as
  `would orphan <path>`.
- **`-full` re-uploads everything without checking.** Normal push already
  repairs objects that don't match, so you rarely need it. It can't be combined
  with `-adopt`.
