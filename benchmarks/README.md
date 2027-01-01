# Benchmarks and comparison

Measured on **Apple M2 · 24 GiB RAM · macOS 26.6 (build 25G72) · Blood 0.0.30**, 2027-01-02, with BloodVessel 0.2.1 (scan engine code unchanged since 0.1.0; UI scan is now progressive category-by-category; binary/DMG sizes refreshed). Vendor prices and documented features come from official pages checked 2026-12-22 to 2026-12-24 in the DiskBee survey (DOI [10.5281/zenodo.25592432](https://doi.org/10.5281/zenodo.25592432)); download sizes were measured from the official URLs listed in the Homebrew cask API on 2027-01-02. This is not a same-machine head-to-head runtime benchmark — see "What was not measured".

## BloodVessel measured results

### Speed (scan is read-only and dominates wall time)

| Workload | Files | Reclaimable | Scan time | Notes |
|---|---:|---:|---:|---|
| Fixture A — 10 large files (demo shape) | 8 counted | 59.77 MB | < 1 ms (reported 0–1 ms) | 3 warm runs; `/tmp/bv-bench` |
| Fixture B — 2,100 × 1 KiB files | 2,100 | 8.60 MB | 5–8 ms | 3 warm runs, metadata-bound |
| Real `HOME` allowlist (read-only) | 36,718 | 11.58 GB (10.78 GiB) | **1.92 s** first run, **0.46 s** warm | 13 User-cache entries unreadable, Trash skipped (no Full Disk Access) |

Reproduce the CLI number with `bench.blood`:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood build bloodvessel.bench.main -o /tmp/bv-bench
/usr/bin/time -l /tmp/bv-bench            # scans current $HOME, prints scan_ms + totals
HOME=/tmp/some-fixture /tmp/bv-bench      # scan a fixture without touching real files
```

On the real home, cold-ish = first run after the fixture runs (1.92 s; 0.02 s user + 0.73 s sys); warm = immediate repeat (0.46 s; 0.02 s user + 0.43 s sys). The first run includes filesystem cache warm-up; no explicit cache-drop was performed (requires root).

### Memory footprint

| Process | Metric | Value |
|---|---|---:|
| `bv-bench` (scan-only CLI) | peak RSS (`/usr/bin/time -l`) on fixtures A / B | 8.68–9.06 MB |
| `bv-bench` (scan-only CLI) | peak RSS on real HOME | 11.8–11.9 MB |
| BloodVessel.app (native window) | idle RSS after scan, fixture A | 82.0 MB |
| BloodVessel.app (native window) | idle RSS after scan, real HOME | 93.5 MB |

The GUI number is resident memory of the whole native window process (GPU surfaces, text layout, retained UI declaration), not a peak measurement. The scan-only measure shows the engine itself uses ~9–12 MB.

### Storage footprint

| Artifact | Size |
|---|---:|
| Scan-only benchmark binary (`/tmp/bv-bench`, arm64) | 0.33 MB |
| Main release binary (arm64) | 1.88 MB (1,881,184 bytes) |
| `BloodVessel.app` bundle on disk (binary + icon + Info.plist) | 2.0 MB (2,008 KiB) |
| `BloodVessel-0.2.1.dmg` (compressed, includes Applications link) | **1.47 MB (1,474,091 bytes)** |
| DMG SHA-256 | `023bd6cb20f2d73fc27a1f05258e1343181930ba8d3015a351a8ca5b99a3a45e` |

## Comparison with other Mac cleaners

"Official download" is the compressed installer/archive size from the vendor download URL resolved by Homebrew cask on 2027-01-02 (HTTP `Content-Length`), not installed size. CleanMyMac cask version 5.8.0, CCleaner 2.11.194, DaisyDisk 4.34.5, AppCleaner 3.7, OnyX 5.1.5.

| Tool | Cost model (source: DiskBee survey, checked 2026-12-22…24) | Official download | Scope documented on vendor pages | Safety/accounting notes | Measured scan speed | Measured RSS |
|---|---|---:|---|---|---|---|
| **BloodVessel 0.2.1** | Free (MIT, this repo) | **1.47 MB DMG** | Safe essentials: user caches, logs, five dev caches, Trash | Allocated blocks via `st_blocks×512`; hard-link dedupe; no symlink follow; `(dev,ino)` re-check + allowlist at execution; Trash staging except permanent Trash; no freed-space claim | 0.46–1.92 s real home; 5–8 ms / 2,100 files; progressive UI scan | 11.8 MB CLI peak; 82–94 MB GUI idle |
| **CleanMyMac** | Subscription or one-time; product page advertised from US$3.33/month | 261.2 MB zip | Junk cleaning, malware removal, performance, duplicates/similar photos, large items, app uninstall | Xcode Junk groups, caches/logs; module caches & archives unselected by default; vendor rules; no public allocated-block accounting claim in sources reviewed | Not measured | Not measured |
| **CCleaner for Mac** | Free tier; Professional / Professional Plus paid tiers (US egress displayed US$44.95 on 2026-12-24; billing period not labelled) | 39.1 MB DMG | Cleaning, duplicates, uninstall, startup; browser cleaning + automatic Trash emptying reserved to paid tiers | Not documented in survey as staged/identity-checked deletion | Not measured | Not measured |
| **DaisyDisk** | US$9.99 lifetime, up to 5 personal Macs | 8.1 MB zip | Interactive disk map, purgeable space, system snapshots | Explicitly permanent deletion ("You decide", no automatic deletion) | Not measured | Not measured |
| **OnyX** | Free with optional donations | 7.8 MB DMG | Maintenance scripts, caches, rebuilding indexes, uninstall; version-coupled to macOS | Technical interface; native maintenance tools | Not measured | Not measured |
| **AppCleaner** | Donation-supported (no price listed) | 4.1 MB zip | Narrow app uninstaller only | Drag app → associated leftovers → delete | Not measured | Not measured |
| **Tencent Lemon Cleaner** | Free, open source (GPLv3/GPLv2 modules) | not measured | Junk, large files, duplicates, similar photos, browser privacy, uninstall, startup, disk analysis | Open source enables audit; no allocated-block/TOCTOU mechanism documented on reviewed pages | Not measured | Not measured |
| **Built-in macOS Storage** | Free, included with macOS | 0 | System Settings storage bars, Optimize Storage, iCloud, automatic Trash | Coarse categories; no deterministic allowlist or per-file accounting exposed | Not measured | Not measured |

### Feature differences that matter

| Capability | BloodVessel | CleanMyMac | CCleaner | DaisyDisk | OnyX | AppCleaner | Lemon |
|---|---|---|---|---|---|---|---|
| Plain-language allowlist (small, auditable) | Yes — `roots_for` in `engine.blood` | Vendor rules, closed | Closed | User browses | Closed scripts | None needed | Open source GPL |
| Allocated-block accounting | Yes (`st_blocks×512`) | Not listed | Not listed | Lists sizes; accounting method not listed | Not listed | Not listed | Not listed |
| Hard-link dedupe in report | Yes | Not listed | Not listed | Not listed | Not listed | Not listed | Not listed |
| Symlink refusal in traversal/action | Yes | Not listed | Not listed | Not listed | Not listed | Not listed | Not listed |
| Execution-boundary `(dev,ino)` + allowlist re-check | Yes | Not listed | Not listed | Not listed | Not listed | Not listed | Not listed |
| Recoverable Trash staging for safe categories | Yes | Not listed in reviewed docs | Not listed | No (permanent) | Not listed | Deletes leftovers | Not listed |
| Permanent Trash action separated + warned | Yes | Yes (Trash cleanup exists) | Paid automatic Trash emptying | Yes | Yes | N/A | Yes |
| Developer caches | 5 explicit stores | Xcode Junk etc. | Not stated in reviewed table | No | No | No | No |
| Browser profiles/caches | Excluded by default | Browser cleaning listed | Browser cleaning listed | No | Safari/Finder/Caches scripts | No | Browser privacy cleanup |
| Duplicates / large files / app uninstall / snapshots / AI models | Not in v1 (scope) | Yes | Partial / tiers | Snapshots, map | Maintenance, uninstall | Uninstall only | Yes |
| Network / telemetry / update service | None; offline binary, no auto-update | Vendor account/update stack | Vendor update stack | Not listed | Periodic updates | None listed | None listed |
| Download size ratio vs BloodVessel DMG | 1× | ~183× | ~27× | ~5.7× | ~5.5× | ~2.9× | not measured |

## What was not measured, and why

- **Competitor memory and scan speed were not measured.** CleanMyMac, CCleaner, OnyX and Lemon run behind licenses/EULAs and may request admin privileges, install launch agents/daemons, or perform their own cleaning passes; installing and launching them unattended on this workstation was out of scope and unsafe for the user's real data. None of these vendors publishes comparable RSS or scan-time benchmarks on the reviewed pages. The table therefore records real measured numbers only for BloodVessel and marks the rest "Not measured" rather than inventing a comparison.
- **Competitor installed sizes were not measured**; download sizes are official compressed archives. Ratios are therefore approximate and favor larger suites even more once unpacked.
- **Download sizes are from a single retrieval time** (2027-01-02) and versions change; they are not installed-size or runtime-efficiency claims. The OnyX 5.1.5 cask URL points to the macOS 27 download directory; it is listed as the cask-resolved official download, not as a macOS 26-installed measurement.
- **No disk-write benchmark for cleaning** is reported. Cleaning is a small set of `rename`/`remove_tree` operations per selected top-level entry; on the 10-file fixture the Move to Trash flow completed in under the 1-sample polling interval. The survey's safety findings (TOCTOU, hard links, clones, snapshots) show why "bytes freed" after staging cannot be measured from the cleaner alone.
- **Real-home scan result** (11.58 GB) is reclaimable **candidate** bytes in the allowlisted categories, not guaranteed immediate free space: Trash is TCC-unreadable without Full Disk Access, APFS clone overlap is unobservable, and staged entries free blocks only after Trash is emptied (and snapshots permit).

## Sources

- DiskBee Engineering Team. *Reclaiming Storage on macOS: A Mechanism-Level Survey of Space Accounting, Reclamation Safety, and Ecosystem Garbage Collection.* Zenodo, 2026-12-24. DOI: [10.5281/zenodo.25592432](https://doi.org/10.5281/zenodo.25592432). OpenAlex: W7254334744. Vendor pricing/feature statements above are from §7.2–7.3 and Table 4, checked 2026-12-22 to 2026-12-24; "Not listed" means not stated on the reviewed vendor pages.
- Source caveat: the DiskBee report is authored by the makers of a competing cleaner (disclosed in the report). Its vendor-page summaries are used as secondary evidence; "Not listed" is not proof a feature is absent. Pricing and vendor pages change.
- Homebrew cask API, retrieved 2027-01-02: `https://formulae.brew.sh/api/cask/{cleanmymac,ccleaner,daisydisk,appcleaner,onyx}.json` (versions and official download URLs).
- Official download Content-Length measurements, 2027-01-02:
  - CleanMyMac `CleanMyMac5_50800.0.2612221313.zip` — 261,194,231 bytes
  - CCleaner `CCMacSetup211.dmg` — 39,148,166 bytes
  - DaisyDisk `DaisyDisk.zip` — 8,084,205 bytes
  - AppCleaner `AppCleaner_3.7.zip` — 4,148,798 bytes
  - OnyX `download/27/OnyX.dmg` — 7,792,754 bytes
- BloodVessel fixture and real-home measurements: this run, `/usr/bin/time -l` peak RSS + `scan_ms` from `bloodvessel.bench.main`; GUI idle RSS via `ps -o rss= -p <pid>` after scan.
