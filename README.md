# AryaTower ERP — Releases

This repository hosts **built release zips only** for AryaTower ERP's auto-updater.

- No source code lives here.
- Each release is a self-contained Windows build, published from the private AryaTowerERP repo.
- The app's updater checks a small metadata row (version/sha256/download URL) over its
  private hub connection, then downloads the zip from this repo's release assets over
  plain HTTPS — verifying its SHA-256 before installing.
