# BloodVessel premium loop

Goal: take BloodVessel from audited v0.1.1 to a premium v0.2.0: public website on GitHub Pages, current release DMG, non-blocking scan UX, stronger execution safety, receipt restore, polish, distribution.

## Stop condition
- Every checklist item is checked, or marked BLOCKED with a concrete reason in this file.
- `blood check`, `blood test`, `blood lint` pass with 0 findings.
- `https://jaxjixmix.github.io/bloodvessel/` returns HTTP 200 and shows the landing page.
- GitHub repo `jaxjixmix/bloodvessel` has a release for the current version with the DMG asset.
- No secrets or real user paths in committed screenshots/logs.

## Checklist
- [ ] Website: `site/` landing page in the night-shift haematology design, screenshots embedded, download CTA to the latest release; publish to `gh-pages`; enable GitHub Pages; verify URL 200.
- [ ] Release DMG: version bump, rebuild app + DMG, verify hdiutil/codesign/launch, upload to GitHub release; update README/benchmarks hash and links.
- [ ] Non-blocking scan: window opens immediately; scan runs category-by-category with progress; Cancel works between categories; Rescan never blocks initial frame; preserve selection intent; tests.
- [ ] Execution hardening: capture root FileId at scan and verify it at clean time in addition to real-dir/symlink checks; tests for root replacement.
- [ ] Receipt recovery: Restore last staged entries from Trash when still present with matching identity; UI action + tests.
- [ ] Premium polish: auto-focus confirmation dialog, reduce-motion-safe strata transition, min-size visual check (780x580) screenshots refreshed.
- [ ] Distribution: Homebrew tap/cask (jaxjixmix/homebrew-tap, `bloodvessel`) pointing at release DMG; verify with brew audit/fetch if available.
- [ ] Docs: README site/release links, benchmarks, AUDIT, DESIGN/design.json updated; site linked everywhere.
- [ ] Final verification, commit, push, release, Pages check.

## Known blocked items (do not fake)
- Apple Developer ID notarization/hardened runtime: no certificate in this environment. Document.
- GitHub Actions CI: gh token lacks `workflow` scope; either obtain scope or create workflow file only if push succeeds, otherwise mark BLOCKED.
- Same-machine commercial-cleaner runtime benchmark: not safe/possible here; keep "not measured" disclosed.
- Universal Intel binary: only if Blood cross-target works; otherwise mark BLOCKED.

## Verification commands
```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check && blood test && blood lint
hdiutil verify dist/BloodVessel-<ver>.dmg
curl -sS -o /dev/null -w "%{http_code}\n" https://jaxjixmix.github.io/bloodvessel/
gh release view v<ver> --repo jaxjixmix/bloodvessel --json assets
```
