# Layout

The **manifest** is an S3 object, not a local file — `push` builds it in memory
from your local tree and uploads it **last**. Its default location is
`<prefix>/manifest.json`.

Given:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

## Local tree you push (`./config-tree/`)

```
config-tree/
├── app.conf
├── logging.yaml
└── certs/
    └── ca.pem
```

Every regular file is hashed and recorded under a forward-slash relative path.
Non-regular entries (symlinks, fifos, sockets, devices) are rejected, and a
top-level file literally named `manifest.json` is reserved and rejected — that
name belongs to the manifest itself.

## Resulting S3 layout (`s3://my-bucket/`)

The manifest sits **alongside** the content, at the root of the prefix, in its
default location:

```
my-bucket/
└── cfg/
    └── prod/                     ← -prefix cfg/prod
        ├── app.conf              ← content object
        ├── logging.yaml          ← content object
        ├── certs/
        │   └── ca.pem            ← content object
        └── manifest.json         ← manifest — DEFAULT: <prefix>/manifest.json
```

Because the manifest is written only after every content object lands, a reader
never sees a partial snapshot.

## The manifest

```json
{
  "version": 1,
  "files": [
    { "path": "app.conf",    "sha256": "…", "size": 128,  "mode": "0644" },
    { "path": "certs/ca.pem", "sha256": "…", "size": 2202, "mode": "0644" },
    { "path": "logging.yaml", "sha256": "…", "size": 341,  "mode": "0644" }
  ]
}
```

Entries are sorted by `path`; each carries its full-content SHA256, size, and
octal POSIX permission bits.
`pull -bucket my-bucket -prefix cfg/prod /etc/myapp` reads `cfg/prod/manifest.json`,
fetches each listed key, verifies its hash, and atomically mirrors the tree into
`/etc/myapp`.

## Custom manifest location

`-manifest-key` moves the manifest to any key you like — useful if you want it
to live *outside* the content prefix:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod \
  -manifest-key manifests/prod.json ./config-tree
```

pinsync refuses a manifest key that would collide with an uploaded content
file, so the atomic-snapshot invariant can't be broken by accident. Pull must
be given the **same** `-manifest-key` to find it.
