# Research notes: safe macOS storage reclamation

Primary source: DiskBee Engineering Team, *Reclaiming Storage on macOS: A Mechanism-Level Survey of Space Accounting, Reclamation Safety, and Ecosystem Garbage Collection*, technical report, Zenodo, 2026-12-24. DOI: [10.5281/zenodo.25592432](https://doi.org/10.5281/zenodo.25592432). OpenAlex: W7254334744. Open-access PDF: <https://zenodo.org/records/25592433/files/paper.pdf>. Downloaded and read locally (8 pages, technical report, not peer-reviewed).

Supporting search results (for context on browser data sensitivity):
- Chand, R. R., Sharma, N. A., Kabir, M. A. (2025). *Advancing Web Browser Forensics: Critical Evaluation of Emerging Tools and Techniques*. SN Computer Science 6(4), 355. DOI: 10.1007/s42979-025-03921-6. OpenAlex W4409191816. (Browser caches/cookies/history are forensic evidence; persistent browser stores are user data, not disposable caches.)
- Aas, J. J. (2025). *Analysis and identification of novel forensic artifacts in macOS*. University of Oslo dissertation. OpenAlex W7236888915. (macOS leaves user activity traces in many locations; reinforces conservative scope.)

## Findings that changed the design

1. **Logical size ≠ allocated size.** `st_size` overstates sparse files and ignores allocation rounding; report allocated blocks (`st_blocks × 512`) per inode, with a stated convention. Directory inode blocks excluded (empty directory = 0 bytes). `du` conventions differ.
2. **Hard links share an inode; APFS clones share extents with distinct inodes.** Deduplicate by `(st_dev, st_ino)` while keeping every path for selection. Clone overlap is not observable from user space; state the caveat rather than apply an arbitrary haircut.
3. **Never follow symlinks during traversal.** Measure the link itself; do not descend into it. Deletion of a link path removes only the link, but traversal that follows links can escape the allowed root.
4. **Moving to Trash does not free space.** Blocks return only after Trash is emptied, no open fd holds the inode, and no snapshot/clone pins the extents. Only the before/after change in available capacity is evidence of freeing space. Do not label moved bytes as "freed".
5. **TOCTOU safety needs two layers.** Record `(dev, ino)` at scan; immediately before acting, re-`lstat` and refuse if missing/symlinks or identity differs. Enforce an allowlist and protected flags inside the executor, not just in the UI. Residual risk: in-place modification of the same inode, and parent-directory rename in the final micro-window.
6. **Unreadable ≠ clean.** TCC-protected directories can block or fail; a partial scan must report skipped paths instead of showing zero. The survey recommends a watchdog; BloodVessel does not ship one, and instead relies on its user-level allowlist: `~/.Trash` without Full Disk Access fails fast rather than prompting, and nested unreadable entries are counted as skipped. A hung syscall on an unusual mount remains a residual risk.
7. **Caches contain protected subsystems and browser data.** Browser profiles (cookies, history, logins) are user data, so browser cache folders are excluded from the safe essentials scope (sources above). Exclude system/apple-managed caches, dev caches handled separately, and never touch Xcode Archives (user-meaningful), shared CAS internals out of scope, Docker VM disks, browser profiles, preferences, or Application Support.
8. **Developer caches are reconstructible, but shared stores need store-native pruning.** Keep the scope to clearly safe caches: Xcode DerivedData, CoreSimulator Caches, Homebrew download cache, npm `_cacache`, pip cache. No project `target/` or `node_modules` in v1.
9. **Prefer native recovery semantics.** For user files, staged deletion via Trash (even if our direct rename lacks Finder's "Put Back" metadata) is the safe default; only the Trash category is a permanent operation and requires an explicit warning.
10. **Privileges.** No root, no privileged helper, no TCC Full Disk Access requirement for the safe scope. Sandboxing/native signing is out of scope for this prototype but the design does not rely on elevation.

## Accepted residual limitations (to state in README)

- Trash staging uses a same-volume `rename` into `~/.Trash`; Finder "Put Back" metadata is not written by this prototype, so users restore manually if needed.
- APFS clone extents shared across categories are counted per inode (over-estimate possible); local snapshots can pin deleted blocks.
- In-place content changes to the same inode between scan and clean are not detected; identity checks catch replacement/removal.
- Scanning is single-threaded and bounded; very large caches may take a moment, and unreadable subtrees are reported.
- Only macOS is supported; the allowlist resolves against `HOME` (used by the demo/test fixture) and assumes default `~/Library` locations.
- No scan watchdog thread and no progress bar; scanning is synchronous and a large cache can take several seconds.
- Browser cache stores are excluded by name from the safe-essentials scope; a browser that uses an unexpected cache folder name would appear as a normal user cache.
