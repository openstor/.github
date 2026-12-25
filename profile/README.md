<div align="center">

<img src="https://raw.githubusercontent.com/openstor/.github/main/assets/logo/openstor-logo.png" width="140" alt="OpenStor logo" />

# OpenStor

**S3-compatible object storage with an Apache-2.0 bloodstream.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-9ce2bf.svg)](https://github.com/openstor/openstor/blob/main/LICENSE)
[![MinIO lineage: last Apache-2.0 release](https://img.shields.io/badge/lineage-MinIO%20last%20Apache--2.0-5eb7ff.svg)](#provenance--license)

`objects in` → `objects out` → `no AGPL detours`

</div>

---

OpenStor is an independently maintained, Apache-2.0-licensed object storage
family: a production server, a Go SDK, a CLI, and reusable storage primitives.

```console
$ openstor-cli cp ./data store/backup
Copy · Sync · Manage
```

## Repositories

| Repository | What it does |
| --- | --- |
| [`openstor`](https://github.com/openstor/openstor) | S3-compatible object storage server |
| [`openstor-kits`](https://github.com/openstor/openstor-kits) | Hashing, checksums and streaming encryption |
| [`openstor-sdk`](https://github.com/openstor/openstor-sdk) | Go SDK for OpenStor and S3-compatible services |
| [`openstor-cli`](https://github.com/openstor/openstor-cli) | Command-line client and local browser console |
| [`migrator`](https://github.com/openstor/migrator) | GNU AGPLv3 migration tool from supported MinIO deployments to OpenStor OSXL 1.0, isolated from the Apache-2.0 product repositories |

## Provenance & license

OpenStor is derived from the **last Apache-2.0-licensed MinIO codebase** — the
release line from before MinIO relicensed to GNU AGPLv3 — through the OtterIO
maintenance line. Original MinIO and third-party copyright notices remain in
each repository's `LICENSE`, `NOTICE`, and `CREDITS`. The four core product
repositories stay Apache-2.0; the separate `openstor/migrator` repository is
GNU AGPLv3 and never enters the server, SDK, CLI, or kits.

OpenStor is an independent project and is not affiliated with, endorsed by, or
sponsored by MinIO or any upstream project.

Brand assets and organization metadata live in
[`openstor/.github`](https://github.com/openstor/.github).
