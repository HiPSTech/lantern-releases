# Lantern for Mac: releases

Signed releases of Lantern for Mac. Lantern checks this repository for updates and installs a release only if its `lantern-update.json` is signed with the release key that Lantern trusts.

Each release has two files:

- `Lantern-X.Y.Z.zip`: the app
- `lantern-update.json`: the signed manifest (version, SHA-256 of the zip, signature)
