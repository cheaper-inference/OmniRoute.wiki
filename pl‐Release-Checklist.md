> **🇵🇱 Polski** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Polski)

🌐 **Languages:** 🇺🇸 [English](pl‐Release-Checklist) · 🇸🇦 [ar](pl‐Release-Checklist) · 🇧🇬 [bg](pl‐Release-Checklist) · 🇧🇩 [bn](pl‐Release-Checklist) · 🇨🇿 [cs](pl‐Release-Checklist) · 🇩🇰 [da](pl‐Release-Checklist) · 🇩🇪 [de](pl‐Release-Checklist) · 🇪🇸 [es](pl‐Release-Checklist) · 🇮🇷 [fa](pl‐Release-Checklist) · 🇫🇮 [fi](pl‐Release-Checklist) · 🇫🇷 [fr](pl‐Release-Checklist) · 🇮🇳 [gu](pl‐Release-Checklist) · 🇮🇱 [he](pl‐Release-Checklist) · 🇮🇳 [hi](pl‐Release-Checklist) · 🇭🇺 [hu](pl‐Release-Checklist) · 🇮🇩 [id](pl‐Release-Checklist) · 🇮🇹 [it](pl‐Release-Checklist) · 🇯🇵 [ja](pl‐Release-Checklist) · 🇰🇷 [ko](pl‐Release-Checklist) · 🇮🇳 [mr](pl‐Release-Checklist) · 🇲🇾 [ms](pl‐Release-Checklist) · 🇳🇱 [nl](pl‐Release-Checklist) · 🇳🇴 [no](pl‐Release-Checklist) · 🇵🇭 [phi](pl‐Release-Checklist) · 🇵🇱 [pl](pl‐Release-Checklist) · 🇵🇹 [pt](pl‐Release-Checklist) · 🇧🇷 [pt-BR](pl‐Release-Checklist) · 🇷🇴 [ro](pl‐Release-Checklist) · 🇷🇺 [ru](pl‐Release-Checklist) · 🇸🇰 [sk](pl‐Release-Checklist) · 🇸🇪 [sv](pl‐Release-Checklist) · 🇰🇪 [sw](pl‐Release-Checklist) · 🇮🇳 [ta](pl‐Release-Checklist) · 🇮🇳 [te](pl‐Release-Checklist) · 🇹🇭 [th](pl‐Release-Checklist) · 🇹🇷 [tr](pl‐Release-Checklist) · 🇺🇦 [uk-UA](pl‐Release-Checklist) · 🇵🇰 [ur](pl‐Release-Checklist) · 🇻🇳 [vi](pl‐Release-Checklist) · 🇨🇳 [zh-CN](pl‐Release-Checklist)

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
