# iyesska's Scoop bucket

Scoop manifests for Windows applications by [iyesska](https://github.com/iyesska).

[![CI](https://github.com/iyesska/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/iyesska/scoop-bucket/actions/workflows/ci.yml)

## Add the bucket

```powershell
scoop bucket add iyesska https://github.com/iyesska/scoop-bucket
```

## Apps

| App | Install | Source |
| --- | --- | --- |
| UnforgettableView | `scoop install unforgettableview` | [iyesska/UnforgettableView](https://github.com/iyesska/UnforgettableView) |
| Unforgettable Type | `scoop install unforgettabletype` | [iyesska/UnforgettableType](https://github.com/iyesska/UnforgettableType) |

The manifests download the installer or portable archive from the GitHub release and verify
the SHA-256 published in the release's `SHA256SUMS.txt`. `scoop update <app>` picks up a new
version once the manifest here is updated.

## Updates

Each manifest has `checkver` and `autoupdate`. To update one after a release:

```powershell
scoop checkver -u unforgettableview
scoop checkver -u unforgettabletype
```

`checkver` reads the latest GitHub release, rewrites `version`, the download URL and the
SHA-256 (taken from the release's `SHA256SUMS.txt`), and leaves the change in the working
tree for review. Installed copies pick the new version up with `scoop update <app>`.

You can also edit `version`, `url` and `hash` by hand from the release notes and checksums.
