> **🇨🇳 中文** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (中文 (简体))

🌐 **Languages:** 🇺🇸 [English](zh-CN‐Release-Checklist) · 🇸🇦 [ar](zh-CN‐Release-Checklist) · 🇧🇬 [bg](zh-CN‐Release-Checklist) · 🇧🇩 [bn](zh-CN‐Release-Checklist) · 🇨🇿 [cs](zh-CN‐Release-Checklist) · 🇩🇰 [da](zh-CN‐Release-Checklist) · 🇩🇪 [de](zh-CN‐Release-Checklist) · 🇪🇸 [es](zh-CN‐Release-Checklist) · 🇮🇷 [fa](zh-CN‐Release-Checklist) · 🇫🇮 [fi](zh-CN‐Release-Checklist) · 🇫🇷 [fr](zh-CN‐Release-Checklist) · 🇮🇳 [gu](zh-CN‐Release-Checklist) · 🇮🇱 [he](zh-CN‐Release-Checklist) · 🇮🇳 [hi](zh-CN‐Release-Checklist) · 🇭🇺 [hu](zh-CN‐Release-Checklist) · 🇮🇩 [id](zh-CN‐Release-Checklist) · 🇮🇹 [it](zh-CN‐Release-Checklist) · 🇯🇵 [ja](zh-CN‐Release-Checklist) · 🇰🇷 [ko](zh-CN‐Release-Checklist) · 🇮🇳 [mr](zh-CN‐Release-Checklist) · 🇲🇾 [ms](zh-CN‐Release-Checklist) · 🇳🇱 [nl](zh-CN‐Release-Checklist) · 🇳🇴 [no](zh-CN‐Release-Checklist) · 🇵🇭 [phi](zh-CN‐Release-Checklist) · 🇵🇱 [pl](zh-CN‐Release-Checklist) · 🇵🇹 [pt](zh-CN‐Release-Checklist) · 🇧🇷 [pt-BR](zh-CN‐Release-Checklist) · 🇷🇴 [ro](zh-CN‐Release-Checklist) · 🇷🇺 [ru](zh-CN‐Release-Checklist) · 🇸🇰 [sk](zh-CN‐Release-Checklist) · 🇸🇪 [sv](zh-CN‐Release-Checklist) · 🇰🇪 [sw](zh-CN‐Release-Checklist) · 🇮🇳 [ta](zh-CN‐Release-Checklist) · 🇮🇳 [te](zh-CN‐Release-Checklist) · 🇹🇭 [th](zh-CN‐Release-Checklist) · 🇹🇷 [tr](zh-CN‐Release-Checklist) · 🇺🇦 [uk-UA](zh-CN‐Release-Checklist) · 🇵🇰 [ur](zh-CN‐Release-Checklist) · 🇻🇳 [vi](zh-CN‐Release-Checklist) · 🇨🇳 [zh-CN](zh-CN‐Release-Checklist)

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
