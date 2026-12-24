> **🇰🇪 Kiswahili** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Kiswahili)

🌐 **Languages:** 🇺🇸 [English](sw‐Release-Checklist) · 🇸🇦 [ar](sw‐Release-Checklist) · 🇧🇬 [bg](sw‐Release-Checklist) · 🇧🇩 [bn](sw‐Release-Checklist) · 🇨🇿 [cs](sw‐Release-Checklist) · 🇩🇰 [da](sw‐Release-Checklist) · 🇩🇪 [de](sw‐Release-Checklist) · 🇪🇸 [es](sw‐Release-Checklist) · 🇮🇷 [fa](sw‐Release-Checklist) · 🇫🇮 [fi](sw‐Release-Checklist) · 🇫🇷 [fr](sw‐Release-Checklist) · 🇮🇳 [gu](sw‐Release-Checklist) · 🇮🇱 [he](sw‐Release-Checklist) · 🇮🇳 [hi](sw‐Release-Checklist) · 🇭🇺 [hu](sw‐Release-Checklist) · 🇮🇩 [id](sw‐Release-Checklist) · 🇮🇹 [it](sw‐Release-Checklist) · 🇯🇵 [ja](sw‐Release-Checklist) · 🇰🇷 [ko](sw‐Release-Checklist) · 🇮🇳 [mr](sw‐Release-Checklist) · 🇲🇾 [ms](sw‐Release-Checklist) · 🇳🇱 [nl](sw‐Release-Checklist) · 🇳🇴 [no](sw‐Release-Checklist) · 🇵🇭 [phi](sw‐Release-Checklist) · 🇵🇱 [pl](sw‐Release-Checklist) · 🇵🇹 [pt](sw‐Release-Checklist) · 🇧🇷 [pt-BR](sw‐Release-Checklist) · 🇷🇴 [ro](sw‐Release-Checklist) · 🇷🇺 [ru](sw‐Release-Checklist) · 🇸🇰 [sk](sw‐Release-Checklist) · 🇸🇪 [sv](sw‐Release-Checklist) · 🇰🇪 [sw](sw‐Release-Checklist) · 🇮🇳 [ta](sw‐Release-Checklist) · 🇮🇳 [te](sw‐Release-Checklist) · 🇹🇭 [th](sw‐Release-Checklist) · 🇹🇷 [tr](sw‐Release-Checklist) · 🇺🇦 [uk-UA](sw‐Release-Checklist) · 🇵🇰 [ur](sw‐Release-Checklist) · 🇻🇳 [vi](sw‐Release-Checklist) · 🇨🇳 [zh-CN](sw‐Release-Checklist)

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
