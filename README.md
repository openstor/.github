<div align="center">

<img src="assets/logo/openstor-logo.png" width="160" alt="OpenStor logo" />

# OpenStor

**S3-compatible object storage with an Apache-2.0 bloodstream.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-9ce2bf.svg)](https://github.com/openstor/openstor/blob/main/LICENSE)
[![MinIO lineage: last Apache-2.0 release](https://img.shields.io/badge/lineage-MinIO%20last%20Apache--2.0-5eb7ff.svg)](#provenance)
[![GitHub](https://img.shields.io/badge/github-openstor-181717.svg?logo=github)](https://github.com/openstor)

`PUT` it. `GET` it. Keep the license clean.

</div>

---

```console
openstor@github:~$ openstor --version
OpenStor: independently maintained, S3-compatible object storage
openstor@github:~$ cat PROVENANCE
Derived from the last Apache-2.0-licensed MinIO codebase,
before MinIO relicensed to GNU AGPLv3.
Original copyright notices, LICENSE, NOTICE and CREDITS retained.
openstor@github:~$ _
```

## Repositories

| Repository | Role | Stack |
| --- | --- | --- |
| [`openstor/openstor`](https://github.com/openstor/openstor) | S3-compatible object storage server: FS, Erasure, static-endpoint distributed Erasure, multi-pool, IAM, replication, ILM, notifications, local SSE | Go |
| [`openstor/openstor-kits`](https://github.com/openstor/openstor-kits) | Hashing, checksums and streaming-encryption building blocks | Go |
| [`openstor/openstor-sdk`](https://github.com/openstor/openstor-sdk) | Go client SDK for OpenStor and S3-compatible services | Go |
| [`openstor/openstor-cli`](https://github.com/openstor/openstor-cli) | Command-line client and local browser console | Go |
| [`openstor/migrator`](https://github.com/openstor/migrator) | GNU AGPLv3 migration tool from supported MinIO deployments to OpenStor OSXL 1.0; isolated from the Apache-2.0 product repositories | Go |

## Provenance

OpenStor is derived from the **last Apache-2.0-licensed MinIO codebase** — the release line from before MinIO relicensed to GNU AGPLv3 — through the OtterIO maintenance line. The OpenStor server baseline is recorded in [`openstor/openstor` `NOTICE`](https://github.com/openstor/openstor/blob/main/NOTICE) at commit `f3a7cfa53c1a3a7c88b595f0cf134db61678e067`.

The four core OpenStor product repositories remain under the Apache License 2.0. Original MinIO and third-party copyright notices remain in each repository's `LICENSE`, `NOTICE` and `CREDITS`. The separate `openstor/migrator` repository is licensed under GNU AGPLv3 and never enters the Apache-2.0 server, SDK, CLI, or kits. OpenStor is an independent project and is not affiliated with, endorsed by, or sponsored by MinIO or any upstream project.

## Brand assets

This repository is the versioned source of truth for the OpenStor organization mark and repository social-preview cards.

| Asset | Files | Use |
| --- | --- | --- |
| OpenStor mark | [`assets/logo/openstor-logo.svg`](assets/logo/openstor-logo.svg), [`assets/logo/openstor-logo.png`](assets/logo/openstor-logo.png) | Organization avatar / square logo, 1024×1024 |
| Social preview cards | [`assets/social-preview/`](assets/social-preview/) | Per-repository OpenGraph cards, 1280×640 |

See [`assets/README.md`](assets/README.md) for the full inventory and upload targets.

> [!NOTE]
> GitHub does not expose REST or GraphQL upload endpoints for organization avatars or repository social-preview images. The files in this repository are the backed-up source assets; upload them through the GitHub web UI when they change.

## Quick start

```sh
git clone https://github.com/openstor/openstor.git
cd openstor
make build
./openstor server ./data
```

S3 API on `:9000`, Admin API on `:9001` when split listeners are configured. Standard S3, AWS SigV4, versioning, Object Lock, lifecycle, replication, ILM, Webhook notifications, and local SSE-S3/SSE-C are in the box.
