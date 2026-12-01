# Build 1 verification

- Dependency installation completed; lockfile included.
- `npm run typecheck`: passed.
- `npm run lint`: passed.
- `npm run build`: passed. Static output in dist; JS 243.12 kB / 76.62 kB gzip, CSS 15.61 kB / 4.44 kB gzip.
- Headless system Chromium: Home, Services, About, Gallery, Contact and Privacy rendered at viewport widths 390, 768 and 1440 pixels; one main h1 per view and no horizontal overflow.
- Mobile navigation opened and navigated to Contact.
- Enquiry submission disabled with unconfigured email, as intended.
- No page JavaScript errors observed.
- Desktop screenshot visually reviewed. Screenshots: desktop-preview.png and mobile-preview.png.
- Real iOS/Android devices and configured contact destinations were not tested. No delivery claims are made.
- No production deployment, DNS, database or other application changes performed.

## Cloudflare deployment repair — 1 December 2026

- Reproduced original audit: seven moderate, one critical. Final full audit: zero vulnerabilities; see SECURITY.md.
- Dependencies installed and package-lock updated; no force upgrades.
- TypeScript, ESLint, production build and git diff whitespace checks passed.
- `npm run deploy:check`: passed with Wrangler 4.170.0; four static output files, no bindings; no upload/publication.
- `npm run preview:cloudflare`: local workerd/Miniflare serving successfully on port 8787 with compatibility date 2026-12-01 and Worker name bjorns-buds.
- Chromium against the Cloudflare local runtime: six views at 390/768/1440px, no overflow or JS page errors; mobile navigation, disabled unconfigured enquiry form, HTTP 200 static entry and HTTP 404 missing asset passed.
- Mobile screenshot visually reviewed; local screenshots and runtime files are ignored in .wrangler/.
- Managed workspace needed XDG_CONFIG_HOME set to a writable ignored .wrangler/config directory and WRANGLER_LOG_PATH=.wrangler/logs for local validation. This is a workspace sandbox accommodation, not a required Cloudflare dashboard setting.
- Actual remote deployment is performed by the connected Cloudflare Builds integration after the approved push; local validation alone does not establish its remote success.
