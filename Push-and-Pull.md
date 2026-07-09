# Push and Pull

What each command does, what you'll see, and what to expect. For the mechanics
behind these behaviors, see **[[Sync Model]]**.

## `push` — publish a tree (POSIX only)

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

Hashes the local root, uploads every content object, and — only if all succeed —
uploads the manifest last. The positional argument is the **root directory** to
publish.

**What to expect**

- **POSIX-only.** `push` refuses to run on Windows (its recorded permission bits
  would be synthetic). Publish from Linux/macOS CI.
- **All-or-nothing manifest.** If any upload fails, the manifest isn't written,
  so the previous published snapshot stays intact and authoritative.
- **Reserved name.** The tree may not contain a top-level file named
  `manifest.json`, and non-regular files (symlinks, fifos, sockets, devices) are
  rejected.
- **Output** on success:

  ```
  pushed 3 files to s3://my-bucket/cfg/prod
  ```

## `pull` — mirror a tree down

```sh
pinsync pull -bucket my-bucket -prefix cfg/prod /etc/myapp
```

Fetches the manifest, re-hashes the live tree, stages a verified copy, and
atomically swaps it in. The positional argument is the **destination
directory**.

**What to expect**

- **Atomic.** The destination flips to the new tree in a single rename, or stays
  exactly as it was. There is no half-updated state.
- **Idempotent and cheap.** A pull with nothing changed re-downloads nothing —
  every file is hardlinked from the existing tree. Run it as often as you like.
- **Self-healing.** Corrupted, missing, or extraneous local files converge to
  the published tree. See [[Sync Model#why-it-self-heals]].
- **Exclusive ownership.** Pull owns the destination directory. Files you add
  there by hand are **not** in the manifest and will disappear at the next pull.
- **Cross-platform.** Runs on Linux, macOS, and Windows.
- **Output** on success (the counts always sum to the total):

  ```
  pulled 42 files: 3 downloaded, 38 linked, 1 copied
  ```

  | Field | Meaning |
  |---|---|
  | `downloaded` | Fetched from S3 (new or changed content). |
  | `linked` | Hardlinked from the existing tree (unchanged). |
  | `copied` | Copied locally (mode-only change, or hardlink fallback). |

## Common flags

| Flag | Applies to | Default | Purpose |
|---|---|---|---|
| `-bucket` | both | *(required)* | S3 bucket. |
| `-prefix` | both | *(empty)* | Key prefix under the bucket. |
| `-manifest-key` | both | `<prefix>/manifest.json` | Custom manifest key. Push and pull must agree. See [[Layout#custom-manifest-location]]. |
| `-parallel N` | both | `16` | Concurrent transfers. |
| `-region` | both | *(default chain)* | AWS region override. |
| `-endpoint-url` | both | *(AWS)* | Custom S3 endpoint (e.g. MinIO); implies path-style addressing. |
| `-log-level` | both | `info` | `debug` \| `info` \| `warn` \| `error`. |
| `-log-format` | both | `text` | `text` \| `json`. |

### Pull-only: IAM Roles Anywhere

| Flag | Default | Purpose |
|---|---|---|
| `-ra-trust-anchor-arn` | — | Trust anchor ARN (validates the device cert chain). |
| `-ra-profile-arn` | — | Profile ARN (bounds assumable roles). |
| `-ra-role-arn` | — | Role ARN to assume. |
| `-ra-cert-pattern` | — | Regex selecting the device certificate. |
| `-ra-cert-field` | `subject` | Match the cert's `subject` or `issuer` CN. |
| `-ra-cert-store` | `user` | Windows only: `user` \| `machine`; ignored on macOS. |

Passing any `-ra-*` flag activates Roles Anywhere mode; the four required ARNs/
pattern are then validated together.

## Credentials

By default, credentials resolve through the **standard AWS SDK default chain**:
environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`AWS_SESSION_TOKEN`), shared config/credentials files (named profiles, SSO), then
EC2/container instance metadata (IMDS). There are deliberately **no
static-credential flags** — configure the environment or shared config instead.

### IAM Roles Anywhere (managed macOS / Windows devices)

On managed devices, `pull` can authenticate with a **device certificate held in
the OS certificate store** (macOS Keychain / Windows CNG) instead of long-lived
keys. The private key never leaves the store — signing goes through the store's
key handle, and the vended credentials are short-lived. Selection uses three
ARNs:

- **trust anchor** — validates the device certificate's chain,
- **profile** — bounds the set of roles the device may assume,
- **role** — the specific role picked from that allow-list.

The region comes from `-region` when set, otherwise from the trust anchor ARN,
and applies to both the credential exchange and the S3 client. This flow is
macOS/Windows only; the `-ra-*` flags are rejected on other platforms.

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
