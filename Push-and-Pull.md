# Push and pull

What each command does, what it prints, and what to expect. [[Sync Model]]
explains the mechanics behind them.

## `push`: publish a tree (Linux and macOS)

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

The positional argument is the root directory to publish. Push hashes it,
compares it with the remote manifest, checks the objects it would skip,
uploads what's new, changed or broken, and writes the manifest last.

What to expect:

- Push refuses to run on Windows, where the permission bits it records would be
  made up.
- If any upload fails, push doesn't write the manifest, so the previous snapshot
  stays published.
- Before skipping an unchanged file, push checks the object's stored SHA256 and
  size. A missing, altered or unverifiable object gets uploaded again and counted
  as repaired. Objects uploaded without a SHA256 checksum, or in multiple parts,
  always count as unverifiable.
- The tree can't contain a top-level `manifest.json`, symlinks, fifos, sockets or
  devices.

Output:

```
pushed 1 of 3 files (2 unchanged) to s3://my-bucket/cfg/prod
pushed 2 of 3 files (1 repaired, 1 unchanged) to s3://my-bucket/cfg/prod
up to date: 3 files unchanged at s3://my-bucket/cfg/prod
```

### Push flags

| Flag | Purpose |
|---|---|
| `-dry-run` | Print each `would upload`, `would repair` and `would orphan` path and a summary. Reads from S3, writes nothing. |
| `-full` | Upload every file without comparing or checking. |
| `-adopt` | Publish only the manifest and upload no content. See [[Migrating from aws s3 sync]]. |

## `pull`: mirror a tree

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /etc/myapp
```

The positional argument is the destination directory. Pull fetches the
manifest, re-hashes the live tree, stages a verified copy next to it, and
renames it into place.

What to expect:

- The destination switches to the new tree in one rename, or stays as it was.
  [[Sync Model#5-swap]] covers the one rare exception, which the next pull
  repairs.
- A pull with nothing new downloads nothing, because it hardlinks every unchanged
  file from the existing tree. Run it as often as you like.
- Corrupted, missing and stray local files all end up matching the published
  tree. See [[Sync Model#why-local-damage-heals]].
- Pull owns the destination directory. Files you add by hand aren't in the
  manifest, so the next pull removes them.
- Pull applies each file's mode from the manifest on Linux and macOS.
- Pull runs on Linux, macOS and Windows.

Output (the counts always add up to the total):

```
pulled 42 files: 3 downloaded, 38 linked, 1 copied
```

| Field | Meaning |
|---|---|
| `downloaded` | Fetched from S3, because the content is new or changed. |
| `linked` | Hardlinked from the existing tree, because nothing changed. |
| `copied` | Copied locally, because only the mode changed or a hardlink failed. |

`-dry-run` prints each `would download`, `would copy` and `would remove` path
and a summary, and changes nothing on disk.

## `prune`: delete unreferenced objects

Push never deletes. When a file changes or leaves the tree, its old object stays
in the bucket and no manifest points at it anymore. `prune` lists the prefix and
deletes those objects.

```sh
pinsync prune -bucket my-bucket -prefix cfg/prod          # preview only
pinsync prune -bucket my-bucket -prefix cfg/prod -apply   # delete
```

```
would delete cfg/prod/old.conf
prune: would delete 1 of 5 objects (3 referenced, 1 protected by -min-age) at s3://my-bucket/cfg/prod
```

| Flag | Default | Purpose |
|---|---|---|
| `-apply` | off | Delete. Without it, prune only previews. |
| `-min-age` | `24h` | Keep any object modified within this window. |

`-min-age` exists because a push in progress uploads its content before its
manifest, so for a moment new objects look unreferenced. If prune can't read a
valid manifest, it refuses to delete anything.

One gap is left open on purpose. A pull that's still downloading an old snapshot
after a newer push replaced it can lose objects to prune once they're older than
`-min-age`. If your slowest pull can outlast the window, raise `-min-age`.

## Common flags

| Flag | Default | Purpose |
|---|---|---|
| `-bucket` | required | S3 bucket. |
| `-prefix` | empty | Key prefix in the bucket. |
| `-manifest-key` | `<prefix>/manifest.json` | Custom manifest key. Push, pull and prune must agree. See [[Layout#custom-manifest-location]]. |
| `-parallel N` | `16` | Concurrent transfers for push and pull. |
| `-region` | default chain | AWS region override. |
| `-endpoint-url` | AWS | Custom S3 endpoint, such as MinIO. Turns on path-style addressing. |
| `-log-level` | `info` | `debug`, `info`, `warn` or `error`. |
| `-log-format` | `text` | `text` or `json`. |

## Credentials

By default, credentials come from the standard AWS SDK chain: environment
variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`),
the shared config and credentials files (profiles and SSO), then instance
metadata (IMDS) on EC2 or in a container. pinsync has no flags for static keys,
so set up the environment or shared config instead.

### IAM Roles Anywhere

On managed macOS and Windows devices, `pull` can authenticate with a device
certificate held in the OS certificate store (the macOS Keychain or Windows CNG)
instead of long-lived keys. The private key never leaves the store, because
signing goes through the store's key handle, and the credentials AWS hands back
are short-lived.

Three ARNs pick the role:

- the trust anchor, which validates the device certificate's chain
- the profile, which limits which roles the device may assume
- the role, the one to assume from that list

| Flag | Default | Purpose |
|---|---|---|
| `-ra-trust-anchor-arn` | none | Trust anchor ARN. |
| `-ra-profile-arn` | none | Profile ARN. |
| `-ra-role-arn` | none | Role ARN to assume. |
| `-ra-cert-pattern` | none | Regex that selects the device certificate. |
| `-ra-cert-field` | `subject` | Match the certificate's `subject` or `issuer` CN. |
| `-ra-cert-store` | `user` | Windows only: `user` or `machine`. Ignored on macOS. |

Any `-ra-*` flag turns on Roles Anywhere, and then the three ARNs and the
pattern are all required. The region comes from `-region` when set, otherwise
from the trust anchor ARN, and applies to both the credential exchange and S3.
Other platforms reject these flags.

```sh
pinsync pull -bucket dist \
  -ra-trust-anchor-arn arn:aws:rolesanywhere:us-east-1:123456789012:trust-anchor/ta-id \
  -ra-profile-arn      arn:aws:rolesanywhere:us-east-1:123456789012:profile/p-id \
  -ra-role-arn         arn:aws:iam::123456789012:role/device-pull \
  -ra-cert-pattern     'MDM Device CA' \
  -ra-cert-field       issuer \
  /opt/dist
```

## Using pinsync as a library

Services can import the packages directly:

```go
import "github.com/hurricanehrndz/pinsync/pkg/pull"

stats, err := pull.Pull(ctx, s3Client, bucket, prefix, dest, pull.Options{})
```

The [README](https://github.com/hurricanehrndz/pinsync#go-library) covers the
rest of the library, including the `BeforeReplace` hook, recovery and installing
from a local directory.
