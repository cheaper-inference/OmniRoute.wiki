> **🇸🇦 العربية** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (العربية)

🌐 **Languages:** 🇺🇸 [English](ar‐Release-Checklist) · 🇸🇦 [ar](ar‐Release-Checklist) · 🇧🇬 [bg](ar‐Release-Checklist) · 🇧🇩 [bn](ar‐Release-Checklist) · 🇨🇿 [cs](ar‐Release-Checklist) · 🇩🇰 [da](ar‐Release-Checklist) · 🇩🇪 [de](ar‐Release-Checklist) · 🇪🇸 [es](ar‐Release-Checklist) · 🇮🇷 [fa](ar‐Release-Checklist) · 🇫🇮 [fi](ar‐Release-Checklist) · 🇫🇷 [fr](ar‐Release-Checklist) · 🇮🇳 [gu](ar‐Release-Checklist) · 🇮🇱 [he](ar‐Release-Checklist) · 🇮🇳 [hi](ar‐Release-Checklist) · 🇭🇺 [hu](ar‐Release-Checklist) · 🇮🇩 [id](ar‐Release-Checklist) · 🇮🇹 [it](ar‐Release-Checklist) · 🇯🇵 [ja](ar‐Release-Checklist) · 🇰🇷 [ko](ar‐Release-Checklist) · 🇮🇳 [mr](ar‐Release-Checklist) · 🇲🇾 [ms](ar‐Release-Checklist) · 🇳🇱 [nl](ar‐Release-Checklist) · 🇳🇴 [no](ar‐Release-Checklist) · 🇵🇭 [phi](ar‐Release-Checklist) · 🇵🇱 [pl](ar‐Release-Checklist) · 🇵🇹 [pt](ar‐Release-Checklist) · 🇧🇷 [pt-BR](ar‐Release-Checklist) · 🇷🇴 [ro](ar‐Release-Checklist) · 🇷🇺 [ru](ar‐Release-Checklist) · 🇸🇰 [sk](ar‐Release-Checklist) · 🇸🇪 [sv](ar‐Release-Checklist) · 🇰🇪 [sw](ar‐Release-Checklist) · 🇮🇳 [ta](ar‐Release-Checklist) · 🇮🇳 [te](ar‐Release-Checklist) · 🇹🇭 [th](ar‐Release-Checklist) · 🇹🇷 [tr](ar‐Release-Checklist) · 🇺🇦 [uk-UA](ar‐Release-Checklist) · 🇵🇰 [ur](ar‐Release-Checklist) · 🇻🇳 [vi](ar‐Release-Checklist) · 🇨🇳 [zh-CN](ar‐Release-Checklist)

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
