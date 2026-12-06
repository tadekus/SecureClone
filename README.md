# SecureClone

**Verified media offload for film production, native on macOS.**

SecureClone copies camera cards to multiple drives at once, verifies every
copy by re-reading it from disk, and leaves behind the reports post-production
expects: an ASC **MHL** manifest, a plain-text **job report**, and a
Silverstack-compatible **CSV** clip list with camera metadata and timecode.

Built for DITs and data wranglers who need the same guarantees as commercial
offload tools, in a small open-source app they can build themselves.

---

## Features

**Copy & verify**
- Read the source card **once**, fan out to any number of destination drives
  concurrently — a slow drive never holds back a fast one
- **xxHash64** by default (MD5 / SHA-256 available), hashed on its own thread
  while reading — the hasher never slows the drives
- Every destination is **independently re-read and verified** — by default
  **after each folder**: a reel is copied at full write speed, then read back
  at full read speed, so the drive never reads and writes at once (the
  slowest case for cheap SSDs and hard drives). *After copy* and *While
  copying* are options. Writes are flushed to the physical disk before
  verification, so the OS cache can never mask a bad write
- **Stall detection**, **write-cliff explanation** and Spotlight kept off
  destination drives (`.metadata_never_index`): when a 700 GB job slows down
  late, the log says where and why
- Source is never written to (except, optionally, a report folder after
  verification) and system cruft (`.DS_Store`, `._*`, Spotlight) is skipped

**Ingest workflow**
- **Job queue** — insert the next card while one is copying; it runs next
- **Auto-start on insert** and **auto-eject when verified**; eject any volume
  from the app
- **Reel / camera detection** (ARRI, RED, Blackmagic, DJI, Sony, Canon) and a
  **naming template** `{project}/{day}/{camera}/{reel}` for destination folders
- Optional **source subfolder** and **per-destination base folder**
- **Skip identical files** already verified in the target folder (still
  re-verified), **duplicate-card guard**, blocking **free-space check**
- Live **progress, speed, ETA** for copy *and* verification, per job and per drive
- **Pause / Resume / Stop**; a stopped job checkpoints after every file and
  can be **resumed** later — resumed files are still re-verified
- Summary sheet on completion with a clear **SAFE TO WIPE / DO NOT WIPE** verdict
- **Verify-only mode**: re-hash a drive against any MHL on it
- **Speed test**: read/write per drive (cache-busting), transfer matrix between
  drives, real transfer measurement; read-only cards get a read test; a
  **sustained write** test finds where a drive's write cache runs out
- **Shooting-day summary** across all cards; searchable, persisted **log**;
  **menu-bar** item that keeps jobs running with the window closed

**Verification modes**: Quick (copy only), Standard (hash + read-back),
Thorough (+ card re-read, MD5 second digest), Paranoid (+ byte-by-byte).
Source-stability checks, `F_FULLFSYNC`, temp-and-rename publishing, a safety
validator (same physical disk, nesting, symlinks, online-only files) and a
crash journal back every verdict.

**Reports** (in `SecureClone_Logs/` of every destination folder, optionally the card)
- `.mhl` — classic MHL 1.1, plus `ascmhl/` ASC MHL 2.0 generations and chain
- `.txt`, `.pdf`, `.json` — job report (verdict, per-file times and speeds, hashes)
- `.csv` — Silverstack-style clip list (`;`-separated, `XXH64BE:` hashes)
- `_thumbs.jpg` — contact sheet of clip thumbnails
- `DAY_<date>_SUMMARY.txt/.csv/.pdf` — all cards of the day (at the drive root)
- `VERIFY_<manifest>_<date>.txt` — verify-only results
- Optional off-site copy of each verified card via rsync over SSH

**Clip metadata** (fills the CSV, shown in the in-app clip grid)
| Source | What it provides |
|---|---|
| ARRI `.ale` sidecars | EI, shutter angle, ND, sensor fps, TC in/out, LUT |
| MXF header (ARRI without ALE) | TC start/end, resolution, fps, codec |
| AVFoundation (MOV/MP4, ProRes, H.264, HEVC) | duration, fps, resolution, codec, **timecode track** |
| Broadcast WAV `bext` + `iXML` | TC start/end, fps, format string |
| ImageIO (DNG stills) | resolution, ISO, exposure |

Thumbnails: MOV/MP4/ProRes and DNG. ARRIRAW and RED decoding (vendor SDKs)
is planned — see Roadmap.

---

## Install

Download the latest `SecureClone-<version>-build<N>.zip` from
[Releases](../../releases/latest), unzip, and drag `SecureClone.app` into
Applications. The app checks for new releases daily.

Builds are ad-hoc signed unless the repository has Apple signing secrets
(see `.github/workflows/build.yml`), in which case they are Developer ID-signed
and notarized. For an ad-hoc build, on first launch **right-click → Open**.
If macOS says the app is "damaged", clear the download quarantine once:

```
xattr -cr /Applications/SecureClone.app
```

Allow access to **Removable Volumes** when prompted, or cards won't appear.

Requires macOS 14 Sonoma or later. Universal binary (Apple Silicon + Intel).

---

## Build it yourself

No Xcode project needed — it's a Swift package with no external dependencies.

```bash
./build-app.sh              # → build/SecureClone.app
./build-app.sh --universal  # Apple Silicon + Intel
```

Needs macOS 14+ with Xcode or the Command Line Tools. The GitHub Actions
workflow in `.github/workflows/build.yml` runs the same script on every push
and publishes the app as a build artifact.

### Versioning
- `VERSION` holds the marketing version (e.g. `2.10`). Bump it when releasing.
- The build number is the GitHub Actions run number, stamped automatically.
- The app shows `v1.5 (42)` in its header; reports record the same string.

---

## How it works

```
                 ┌─► queue ─► writer thread ─► Drive A ─┐
Card ─► reader ──┼─► queue ─► writer thread ─► Drive B ─┼─► parallel re-read & verify
   (hash inline) └─► queue ─► writer thread ─► Drive C ─┘        │
                                                                  ▼
                                           reports (MHL · TXT · CSV) + metadata + thumbnails
```

1. **Scan** the card (skips system files).
2. **Copy** — one reader thread streams 8 MB chunks, hashes them, and pushes
   each into a bounded queue per destination; each destination's writer thread
   drains its own queue. After each file, `fsync` and session checkpoint.
3. **Verify** — after each folder (or after the whole copy, or file by file
   while copying), every destination's copy is re-read from disk — each drive
   on its own thread — and compared to the source hash.
4. **Metadata** — read from the verified copy (never the card): ALE › MXF ›
   AVFoundation › BWF › ImageIO.
5. **Reports** written; summary shown.
6. **Thumbnails** generated in the background; contact sheet written last.

---

## Project layout

```
SecureClone/
├── Models/        VolumeInfo, CloneJob, JobSpec (naming), ClipMetadata, AppSettings, AppInfo
├── Services/
│   ├── CloneEngine, ChunkQueue, CloneControl     copy pipeline + pause/stop
│   ├── PipelinedVerifier                         verify while copying
│   ├── ChecksumService, StreamingHasher          xxHash64 / MD5 / SHA-256
│   ├── DriveMonitor, SourceScanner, ReelDetector volumes, files, reel names
│   ├── SessionStore, HistoryStore, LogStore      resume, job history, log
│   ├── MHLWriter, MHLReader, LogWriter,          reports in and out
│   │   CSVReportWriter, DaySummaryWriter
│   └── Metadata/  ALEParser, MXFParser, AVExtractor, WAVReader, MetadataService
├── ViewModels/    CloneViewModel (queue, prompts, offload + verify runs)
└── Views/         ContentView, pickers, JobProgressView (log/clips/jobs), ClipGridView, SummarySheet
```

---

## Roadmap

- **Phase 3 — ARRIRAW & RED thumbnails** via the vendor SDKs (ARRI Image SDK,
  R3D SDK) bridged into Swift
- Per-camera metadata for cameras that write no TC track (optional time-of-day TC)
- Presets (destinations + naming + options), notifications / webhooks
- Notarized builds (needs an Apple Developer ID)
- LTO / tar output target

---

## Disclaimer

Test it on media you already have backed up before trusting it on set. The
app reports what it verified; it is still your responsibility to read the
report before wiping a card.

## License

MIT — see `LICENSE`.
