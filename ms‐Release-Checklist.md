> **🇲🇾 Bahasa Melayu** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Bahasa Melayu)

🌐 **Languages:** 🇺🇸 [English](ms‐Release-Checklist) · 🇸🇦 [ar](ms‐Release-Checklist) · 🇧🇬 [bg](ms‐Release-Checklist) · 🇧🇩 [bn](ms‐Release-Checklist) · 🇨🇿 [cs](ms‐Release-Checklist) · 🇩🇰 [da](ms‐Release-Checklist) · 🇩🇪 [de](ms‐Release-Checklist) · 🇪🇸 [es](ms‐Release-Checklist) · 🇮🇷 [fa](ms‐Release-Checklist) · 🇫🇮 [fi](ms‐Release-Checklist) · 🇫🇷 [fr](ms‐Release-Checklist) · 🇮🇳 [gu](ms‐Release-Checklist) · 🇮🇱 [he](ms‐Release-Checklist) · 🇮🇳 [hi](ms‐Release-Checklist) · 🇭🇺 [hu](ms‐Release-Checklist) · 🇮🇩 [id](ms‐Release-Checklist) · 🇮🇹 [it](ms‐Release-Checklist) · 🇯🇵 [ja](ms‐Release-Checklist) · 🇰🇷 [ko](ms‐Release-Checklist) · 🇮🇳 [mr](ms‐Release-Checklist) · 🇲🇾 [ms](ms‐Release-Checklist) · 🇳🇱 [nl](ms‐Release-Checklist) · 🇳🇴 [no](ms‐Release-Checklist) · 🇵🇭 [phi](ms‐Release-Checklist) · 🇵🇱 [pl](ms‐Release-Checklist) · 🇵🇹 [pt](ms‐Release-Checklist) · 🇧🇷 [pt-BR](ms‐Release-Checklist) · 🇷🇴 [ro](ms‐Release-Checklist) · 🇷🇺 [ru](ms‐Release-Checklist) · 🇸🇰 [sk](ms‐Release-Checklist) · 🇸🇪 [sv](ms‐Release-Checklist) · 🇰🇪 [sw](ms‐Release-Checklist) · 🇮🇳 [ta](ms‐Release-Checklist) · 🇮🇳 [te](ms‐Release-Checklist) · 🇹🇭 [th](ms‐Release-Checklist) · 🇹🇷 [tr](ms‐Release-Checklist) · 🇺🇦 [uk-UA](ms‐Release-Checklist) · 🇵🇰 [ur](ms‐Release-Checklist) · 🇻🇳 [vi](ms‐Release-Checklist) · 🇨🇳 [zh-CN](ms‐Release-Checklist)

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
