> **🇮🇹 Italiano** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Italiano)

🌐 **Languages:** 🇺🇸 [English](it‐Release-Checklist) · 🇸🇦 [ar](it‐Release-Checklist) · 🇧🇬 [bg](it‐Release-Checklist) · 🇧🇩 [bn](it‐Release-Checklist) · 🇨🇿 [cs](it‐Release-Checklist) · 🇩🇰 [da](it‐Release-Checklist) · 🇩🇪 [de](it‐Release-Checklist) · 🇪🇸 [es](it‐Release-Checklist) · 🇮🇷 [fa](it‐Release-Checklist) · 🇫🇮 [fi](it‐Release-Checklist) · 🇫🇷 [fr](it‐Release-Checklist) · 🇮🇳 [gu](it‐Release-Checklist) · 🇮🇱 [he](it‐Release-Checklist) · 🇮🇳 [hi](it‐Release-Checklist) · 🇭🇺 [hu](it‐Release-Checklist) · 🇮🇩 [id](it‐Release-Checklist) · 🇮🇹 [it](it‐Release-Checklist) · 🇯🇵 [ja](it‐Release-Checklist) · 🇰🇷 [ko](it‐Release-Checklist) · 🇮🇳 [mr](it‐Release-Checklist) · 🇲🇾 [ms](it‐Release-Checklist) · 🇳🇱 [nl](it‐Release-Checklist) · 🇳🇴 [no](it‐Release-Checklist) · 🇵🇭 [phi](it‐Release-Checklist) · 🇵🇱 [pl](it‐Release-Checklist) · 🇵🇹 [pt](it‐Release-Checklist) · 🇧🇷 [pt-BR](it‐Release-Checklist) · 🇷🇴 [ro](it‐Release-Checklist) · 🇷🇺 [ru](it‐Release-Checklist) · 🇸🇰 [sk](it‐Release-Checklist) · 🇸🇪 [sv](it‐Release-Checklist) · 🇰🇪 [sw](it‐Release-Checklist) · 🇮🇳 [ta](it‐Release-Checklist) · 🇮🇳 [te](it‐Release-Checklist) · 🇹🇭 [th](it‐Release-Checklist) · 🇹🇷 [tr](it‐Release-Checklist) · 🇺🇦 [uk-UA](it‐Release-Checklist) · 🇵🇰 [ur](it‐Release-Checklist) · 🇻🇳 [vi](it‐Release-Checklist) · 🇨🇳 [zh-CN](it‐Release-Checklist)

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
