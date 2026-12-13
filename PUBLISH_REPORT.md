# Publish Report — Batch 1 (`v1.0-batch1`)

## Manifest URL

**Raw `tracks.json` URL:**
> **`https://raw.githubusercontent.com/qanani23/maraky-content/main/tracks.json`**

## Repository & Release Endpoints

- **Repository:** `https://github.com/qanani23/maraky-content` (branch: `main`)
- **Release:** [`v1.0-batch1` — Batch 1](https://github.com/qanani23/maraky-content/releases/tag/v1.0-batch1)
- **`baseUrl`:** `https://github.com/qanani23/maraky-content/releases/download`
- **`rawBaseUrl`:** `https://raw.githubusercontent.com/qanani23/maraky-content/main`

## Published Files

| File | Location | Size (bytes) | Notes |
| :--- | :--- | ---: | :--- |
| `tracks.json` | Git (`main`) | 1,803 | UTF-8 (no BOM), LF line endings |
| `README.md` | Git (`main`) | 546 | Repository layout overview |
| `.gitignore` | Git (`main`) | 38 | Excludes `*.mp3`, `*.lrc`, `release-assets/`, `incoming/` |
| `artists/bereket-tesfaye.jpg` | Git (`main`) | 17,712 | 300×300 JPEG (converted from PNG at quality 85) |
| `covers/0001.jpg` | Git (`main`) | 118,235 | 1080×1080 JPEG (converted from PNG at quality 85) |
| `covers/0002.jpg` | Git (`main`) | 118,235 | 1080×1080 JPEG (converted from PNG at quality 85) |
| `covers/0003.jpg` | Git (`main`) | 118,235 | 1080×1080 JPEG (converted from PNG at quality 85) |
| `thumbs/0001.jpg` | Git (`main`) | 17,712 | 300×300 JPEG (converted from PNG at quality 85) |
| `thumbs/0002.jpg` | Git (`main`) | 17,712 | 300×300 JPEG (converted from PNG at quality 85) |
| `thumbs/0003.jpg` | Git (`main`) | 17,712 | 300×300 JPEG (converted from PNG at quality 85) |
| `0001.mp3` | Release `v1.0-batch1` | 7,199,346 | `durationMs`: `449959` |
| `0001.lrc` | Release `v1.0-batch1` | 2,394 | Synced lyrics for `0001` |
| `0002.mp3` | Release `v1.0-batch1` | 6,371,832 | `durationMs`: `397976` |
| `0002.lrc` | Release `v1.0-batch1` | 1,593 | Synced lyrics for `0002` |
| `0003.mp3` | Release `v1.0-batch1` | 6,408,194 | `durationMs`: `400248` |
| `0003.lrc` | Release `v1.0-batch1` | 2,028 | Synced lyrics for `0003` |

## URL Verification (`Invoke-WebRequest -Method Head`)

| URL | HTTP Status |
| :--- | :---: |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/tracks.json` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/thumbs/0001.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/thumbs/0002.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/thumbs/0003.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/covers/0001.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/covers/0002.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/covers/0003.jpg` | 200 |
| `https://raw.githubusercontent.com/qanani23/maraky-content/main/artists/bereket-tesfaye.jpg` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0001.mp3` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0001.lrc` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0002.mp3` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0002.lrc` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0003.mp3` | 200 |
| `https://github.com/qanani23/maraky-content/releases/download/v1.0-batch1/0003.lrc` | 200 |

## Duration Extraction Method

- Neither `ffprobe` nor Python `mutagen` was installed, so MP3 durations were extracted using **PowerShell `Shell.Application`** (`ExtendedProperty("System.Media.Duration")` in 100-ns units converted to milliseconds, alongside second-level `GetDetailsOf` column 27 values `00:07:29`, `00:06:37`, and `00:06:40`):
  - `0001.mp3`: `449959` ms (`00:07:29` second-level)
  - `0002.mp3`: `397976` ms (`00:06:37` second-level)
  - `0003.mp3`: `400248` ms (`00:06:40` second-level)

## Notes & Problems Encountered

- **Initial release upload timeouts**: The first attempt to run `gh release create` hit a transient `net/http: TLS handshake timeout` against `api.github.com`; the second attempt uploading all 6 files together timed out on `0003.mp3` (`HTTP 408: Upload body timed out due to inactivity`). Resolved by creating `v1.0-batch1` with the 3 `.lrc` files first and uploading `0001.mp3`, `0002.mp3`, and `0003.mp3` sequentially via `gh release upload`.
- **Workspace root `.git`**: An empty `.git` directory was already present at the outer `maraky-content-work` workspace root; per instructions it was left untouched, and all repository operations were performed inside `./content-repo`.
