# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `d4666b5`)
- Add SECURITY.md (2026-12-02, `4bac43d`)
- Add docs directory (2026-12-02, `f877ae2`)
- Add CHANGELOG.md (2026-12-02, `d964fed`)
- Add Wiki documentation links to README (2026-11-24, `8ba2924`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `4569116`)
- Add LICENSE (2026-09-10, `b869c60`)

### Fixed

- bump ruby 3.4.10 -> 3.4.13 for CVE-2026-132825 (2026-12-15, `6d35736`)
- bump brakeman 8.1.0 -> 8.1.1 (2026-12-15, `65c6dc8`)
- bump puma 8.0.2 -> 8.2.0 for bundler-audit advisories (2026-12-15, `c37960f`)
- bundle update rails to 8.1.4.1 for security advisories (2026-12-15, `df6c28a`)
- bump rack 3.2.7 -> 3.2.8 for bundler-audit advisories (2026-12-15, `2d74b4b`)
- Fix spacing between sections of homepage (2026-09-12, `dfa3536`)

### Changed

- update websocket-driver/rails-html-sanitizer for bundler-audit (2026-12-07, `30960e8`)
- Point theme submission and catalog links at SigmaOS-theme-registry (2026-12-06, `78e1b48`)
- standardize to GPL-3.0-or-later (2026-11-30, `b48c08d`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `1a9aa0b`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `50a468a`)
- Serve card thumbnails, add sitemap, robots and social tags (2026-10-23, `18f6408`)
- Update crass to 1.0.8 for GHSA-pq4g-8rxf-4g29 (2026-10-23, `a0e9b85`)
- Route dotted slugs, survive a catalog that won't build, fix the guide's merge step (2026-10-23, `6c50602`)
- artists are notified when their theme drops off (2026-09-27, `cee2fc6`)
- Search themes by any colour and show similar themes (2026-09-27, `6b17b7f`)
- Keep the built catalog in process memory (2026-09-27, `26bddee`)
- Serve the last fetched catalog while the CDN is down (2026-09-27, `8d0914c`)
- Update index.md (2026-09-27, `6ee2068`)
- failing themes drop off at the next check (2026-09-27, `427d0db`)
- Drop REPO_ warning labels (2026-09-27, `25afb2c`)
