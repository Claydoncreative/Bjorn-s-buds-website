# Dependency review — 1 December 2026

The original locked dependency tree reproduced the reported seven moderate and one critical npm audit findings. All were development-tool dependencies, not code shipped in the static client bundle.

- Critical: cross-spawn 7.0.6, Windows batch-file command injection (GHSA-ghv9-86vm-4v8m). Updated compatibly to 7.1.2.
- Moderate: minimatch 10.2.6 and six affected TypeScript ESLint packages (seven npm findings in total), including glob amplification and escaping advisories. Compatible updates moved typescript-eslint and its package family to 8.74.0, with minimatch 11.0.10 supplied by the updated upstream dependency.
- Added Wrangler 4.170.0 as a locked local dev dependency for reproducible deploy/preview commands. Its Miniflare dependency pinned ws 8.21.0, affected by a high-severity automatic-pong memory-exhaustion advisory (GHSA-37g9-w4hg-h9qr), producing three additional transitive npm findings. A narrowly scoped Miniflare ws override selects patched ws ^8.23.1 (locked at 8.23.1). Remove the override when upstream Miniflare supplies an unaffected version.

No `npm audit fix --force`, major framework upgrade, production dependency change or advisory suppression was used. Updated lint, production build, Wrangler dry run and local Miniflare/Chromium checks passed, including verification of the patched preview dependency in use.

Final full `npm audit`: zero vulnerabilities (including development dependencies), 1 December 2026. This is a point-in-time advisory result; continue checking after dependency updates.
