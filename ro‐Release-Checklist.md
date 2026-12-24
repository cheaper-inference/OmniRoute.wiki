> **🇷🇴 Română** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Română)

🌐 **Languages:** 🇺🇸 [English](ro‐Release-Checklist) · 🇸🇦 [ar](ro‐Release-Checklist) · 🇧🇬 [bg](ro‐Release-Checklist) · 🇧🇩 [bn](ro‐Release-Checklist) · 🇨🇿 [cs](ro‐Release-Checklist) · 🇩🇰 [da](ro‐Release-Checklist) · 🇩🇪 [de](ro‐Release-Checklist) · 🇪🇸 [es](ro‐Release-Checklist) · 🇮🇷 [fa](ro‐Release-Checklist) · 🇫🇮 [fi](ro‐Release-Checklist) · 🇫🇷 [fr](ro‐Release-Checklist) · 🇮🇳 [gu](ro‐Release-Checklist) · 🇮🇱 [he](ro‐Release-Checklist) · 🇮🇳 [hi](ro‐Release-Checklist) · 🇭🇺 [hu](ro‐Release-Checklist) · 🇮🇩 [id](ro‐Release-Checklist) · 🇮🇹 [it](ro‐Release-Checklist) · 🇯🇵 [ja](ro‐Release-Checklist) · 🇰🇷 [ko](ro‐Release-Checklist) · 🇮🇳 [mr](ro‐Release-Checklist) · 🇲🇾 [ms](ro‐Release-Checklist) · 🇳🇱 [nl](ro‐Release-Checklist) · 🇳🇴 [no](ro‐Release-Checklist) · 🇵🇭 [phi](ro‐Release-Checklist) · 🇵🇱 [pl](ro‐Release-Checklist) · 🇵🇹 [pt](ro‐Release-Checklist) · 🇧🇷 [pt-BR](ro‐Release-Checklist) · 🇷🇴 [ro](ro‐Release-Checklist) · 🇷🇺 [ru](ro‐Release-Checklist) · 🇸🇰 [sk](ro‐Release-Checklist) · 🇸🇪 [sv](ro‐Release-Checklist) · 🇰🇪 [sw](ro‐Release-Checklist) · 🇮🇳 [ta](ro‐Release-Checklist) · 🇮🇳 [te](ro‐Release-Checklist) · 🇹🇭 [th](ro‐Release-Checklist) · 🇹🇷 [tr](ro‐Release-Checklist) · 🇺🇦 [uk-UA](ro‐Release-Checklist) · 🇵🇰 [ur](ro‐Release-Checklist) · 🇻🇳 [vi](ro‐Release-Checklist) · 🇨🇳 [zh-CN](ro‐Release-Checklist)

---

Use this checklist before tagging or publishing a new OmniRoute release.

## Version and Changelog

1. Bump `package.json` version (`x.y.z`) in the release branch.
2. Move release notes from `## [Unreleased]` in `CHANGELOG.md` to a dated section:
   - `## [x.y.z] — YYYY-MM-DD`
3. Keep `## [Unreleased]` as the first changelog section for upcoming work.
4. Ensure the latest semver section in `CHANGELOG.md` equals `package.json` version.

## API Docs

1. Update `docs/reference/openapi.yaml`:
   - `info.version` must equal `package.json` version.
2. Validate endpoint examples if API contracts changed.

## Runtime Docs

1. Review `docs/architecture/ARCHITECTURE.md` for storage/runtime drift.
2. Review `docs/guides/TROUBLESHOOTING.md` for env var and operational drift.
3. Verify the release/runtime Node.js version still satisfies the supported secure floor:
   - `>=20.20.2 <21` or `>=22.22.2 <23`
   - `npm run check:node-runtime`
4. Validate the npm publish artifact after building the standalone package:
   - `npm run build:cli`
   - `npm run check:pack-artifact`
   - confirm no `app.__qa_backup`, `scripts/scratch`, `package-lock.json`, or other local residue
5. Update localized docs if source docs changed significantly.

## Automated Check

Run the sync guard locally before opening PR:

```bash
npm run check:docs-sync
```

CI also runs this check in `.github/workflows/ci.yml` (lint job).
