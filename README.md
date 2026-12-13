# Maraky Content Repository

Static catalog metadata and artwork hosted for the Maraky app.

## Folder Layout

- `tracks.json` — Catalog manifest (Schema v1) listing artists, categories, and tracks.
- `thumbs/` — 300×300 JPEG track thumbnails (`<trackId>.jpg`).
- `covers/` — 1080×1080 JPEG full cover artwork (`<trackId>.jpg`).
- `artists/` — 300×300 JPEG artist avatars (`<artistId>.jpg`).

Audio (`.mp3`) and synced lyrics (`.lrc`) files are **not** stored in git; they are hosted as assets in GitHub Releases (e.g. `v1.0-batch1`).
