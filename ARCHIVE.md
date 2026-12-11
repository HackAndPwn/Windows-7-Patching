# Research archive

Monthly analysis files and historical packages are preserved for citation. Archival inclusion is not an installation recommendation or proof of compatibility. Architecture, edition, feature and dependency conditions still apply.

Use the [online research archive](https://hackandpwn.com/windows-servicing-archive/) for commit-pinned package downloads, file sizes and SHA-256 hashes. Links remain independent of later changes to the current package set.

The November 2026 Server 2012 R2 registry import files are statically generated from the package manifest, not captured from a tested installation. Working Windows 8.1 packages and existing release ZIPs were not changed. No unrecovered installer is represented as available.

<!-- permanent-archive-policy -->
## Keeping historical references available

Keep archived commits reachable and retain their remote Git LFS objects when removing superseded packages from the current download set. The website uses commit-pinned links and SHA-256 object identities.

`Archive/**` payloads are excluded from automatic Git LFS fetching by the repository `.lfsconfig`, so a normal checkout does not download the entire historical collection. Individual MSUs remain directly downloadable from the online archive. To fetch a specific archived path with Git LFS, override the exclusion for that command, for example `git lfs pull --include="Archive/HistoricalMSU/2024_10/*" --exclude=""`.

<!-- superseded-head-cleanup-2026-12-11 -->
## Current branch cleanup — December 11, 2026

Superseded monthly rollups, servicing-stack and .NET archive copies have been removed from the current branch. Their binaries remain downloadable through the website archive using the original commit-pinned URLs. Keep this history and its remote LFS objects intact. Monthly analysis exports, working Win8.1 packages, protected release ZIPs, conditional/unique supplements and experimental candidates remain preserved.
