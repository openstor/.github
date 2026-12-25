# OpenStor brand assets

Versioned source assets for the OpenStor organization profile and repository
social previews.

Everything in this directory is derived from the OpenStor mark used in the
repository banners (`openstor-cli-banner.svg`, `openstor-banner.svg`, and the
related per-repository banners).

## Inventory

| Path | Size | Purpose |
| --- | --- | --- |
| `logo/openstor-logo.svg` | Vector | Editable square OpenStor mark |
| `logo/openstor-logo.png` | 1024×1024 | Organization avatar upload |
| `social-preview/openstor.svg` / `.png` | 1280×640 | `openstor/openstor` social preview |
| `social-preview/openstor-kits.svg` / `.png` | 1280×640 | `openstor/openstor-kits` social preview |
| `social-preview/openstor-sdk.svg` / `.png` | 1280×640 | `openstor/openstor-sdk` social preview |
| `social-preview/openstor-cli.svg` / `.png` | 1280×640 | `openstor/openstor-cli` social preview |

The SVG files are editable masters. The PNG files are 1× raster exports suited
to the documented GitHub upload constraints (square logo; social preview PNG
under 1 MB, recommended 1280×640).

## Upload targets

GitHub has no API for uploading organization avatars or repository social
preview images. Upload manually through the web UI:

- Organization avatar: <https://github.com/organizations/openstor/settings/profile>
  - Use `logo/openstor-logo.png`.
- Repository social preview: open each repository's **Settings → Social preview → Edit**.
  - <https://github.com/openstor/openstor/settings> → `social-preview/openstor.png`
  - <https://github.com/openstor/openstor-kits/settings> → `social-preview/openstor-kits.png`
  - <https://github.com/openstor/openstor-sdk/settings> → `social-preview/openstor-sdk.png`
  - <https://github.com/openstor/openstor-cli/settings> → `social-preview/openstor-cli.png`

Uploading to GitHub updates the platform setting; it does not automatically
follow later changes to the files in this repository. Re-upload after replacing
an asset.

## Provenance

OpenStor is derived from the last Apache-2.0-licensed MinIO codebase, before
MinIO relicensed to GNU AGPLv3, through the OtterIO maintenance line. Original
copyright notices and attribution remain in each product repository's
`LICENSE`, `NOTICE`, and `CREDITS`. See the [root README](../README.md#provenance).
