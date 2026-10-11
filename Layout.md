# Layout

The manifest is an S3 object, not a local file. `push` builds it in memory from
your local tree and uploads it last. By default it lives at
`<prefix>/manifest.json`.

All examples on this page use:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod ./config-tree
```

## The local tree you push

```
config-tree/
├── app.conf
├── logging.yaml
└── certs/
    └── ca.pem
```

Push hashes every regular file and records it under a forward-slash relative
path. It rejects symlinks, fifos, sockets and devices. It also rejects a
top-level file named `manifest.json`, because that name belongs to the manifest.

## What ends up in S3

The manifest sits next to the content, at the root of the prefix:

```
my-bucket/
└── cfg/
    └── prod/                     -prefix cfg/prod
        ├── app.conf              content object
        ├── logging.yaml          content object
        ├── certs/
        │   └── ca.pem            content object
        └── manifest.json         the manifest, written last
```

Push writes the manifest only after every content object has landed, so a
reader never sees a partial snapshot.

## The manifest

```json
{
  "version": 1,
  "files": [
    { "path": "app.conf",     "sha256": "…", "size": 128,  "mode": "0644" },
    { "path": "certs/ca.pem", "sha256": "…", "size": 2202, "mode": "0644" },
    { "path": "logging.yaml", "sha256": "…", "size": 341,  "mode": "0644" }
  ]
}
```

Entries are sorted by `path`. Each one has the SHA256 of the whole file, its
size, and its POSIX permission bits in octal.

`pull -bucket my-bucket -prefix cfg/prod /etc/myapp` reads
`cfg/prod/manifest.json`, fetches each listed key, checks its hash, and swaps
the finished tree into `/etc/myapp`.

## Custom manifest location

`-manifest-key` puts the manifest at any key you choose, for example outside the
content prefix:

```sh
pinsync push -bucket my-bucket -prefix cfg/prod \
  -manifest-key manifests/prod.json ./config-tree
```

pinsync refuses a manifest key that would land on top of an uploaded content
file. Pull and prune need the same `-manifest-key` to find it.
