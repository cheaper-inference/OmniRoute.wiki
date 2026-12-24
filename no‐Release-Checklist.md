> **🇳🇴 Norsk** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Norsk)

🌐 **Languages:** 🇺🇸 [English](no‐Release-Checklist) · 🇸🇦 [ar](no‐Release-Checklist) · 🇧🇬 [bg](no‐Release-Checklist) · 🇧🇩 [bn](no‐Release-Checklist) · 🇨🇿 [cs](no‐Release-Checklist) · 🇩🇰 [da](no‐Release-Checklist) · 🇩🇪 [de](no‐Release-Checklist) · 🇪🇸 [es](no‐Release-Checklist) · 🇮🇷 [fa](no‐Release-Checklist) · 🇫🇮 [fi](no‐Release-Checklist) · 🇫🇷 [fr](no‐Release-Checklist) · 🇮🇳 [gu](no‐Release-Checklist) · 🇮🇱 [he](no‐Release-Checklist) · 🇮🇳 [hi](no‐Release-Checklist) · 🇭🇺 [hu](no‐Release-Checklist) · 🇮🇩 [id](no‐Release-Checklist) · 🇮🇹 [it](no‐Release-Checklist) · 🇯🇵 [ja](no‐Release-Checklist) · 🇰🇷 [ko](no‐Release-Checklist) · 🇮🇳 [mr](no‐Release-Checklist) · 🇲🇾 [ms](no‐Release-Checklist) · 🇳🇱 [nl](no‐Release-Checklist) · 🇳🇴 [no](no‐Release-Checklist) · 🇵🇭 [phi](no‐Release-Checklist) · 🇵🇱 [pl](no‐Release-Checklist) · 🇵🇹 [pt](no‐Release-Checklist) · 🇧🇷 [pt-BR](no‐Release-Checklist) · 🇷🇴 [ro](no‐Release-Checklist) · 🇷🇺 [ru](no‐Release-Checklist) · 🇸🇰 [sk](no‐Release-Checklist) · 🇸🇪 [sv](no‐Release-Checklist) · 🇰🇪 [sw](no‐Release-Checklist) · 🇮🇳 [ta](no‐Release-Checklist) · 🇮🇳 [te](no‐Release-Checklist) · 🇹🇭 [th](no‐Release-Checklist) · 🇹🇷 [tr](no‐Release-Checklist) · 🇺🇦 [uk-UA](no‐Release-Checklist) · 🇵🇰 [ur](no‐Release-Checklist) · 🇻🇳 [vi](no‐Release-Checklist) · 🇨🇳 [zh-CN](no‐Release-Checklist)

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
