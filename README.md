# iyesska's Scoop bucket

Scoop manifests for Windows applications by [iyesska](https://github.com/iyesska).

## Add the bucket

```powershell
scoop bucket add iyesska https://github.com/iyesska/scoop-bucket
```

## Apps

| App | Install | Source |
| --- | --- | --- |
| UnforgettableView | `scoop install unforgettableview` | [iyesska/UnforgettableView](https://github.com/iyesska/UnforgettableView) |

The manifests download the installer from the GitHub release and verify the SHA-256
published in the release's `SHA256SUMS.txt`. `scoop update unforgettableview` picks up a new
version once the manifest here is updated.

## Updates

Each manifest has `checkver` and `autoupdate`. To update one:

```powershell
scoop checkver unforgettableview
scoop update unforgettableview
```

or change `version`, `url` and `hash` by hand from the release notes and checksums.
