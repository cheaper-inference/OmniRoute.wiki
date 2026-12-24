> **🇺🇦 Українська** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Українська)

🌐 **Languages:** 🇺🇸 [English](uk-UA‐Release-Checklist) · 🇸🇦 [ar](uk-UA‐Release-Checklist) · 🇧🇬 [bg](uk-UA‐Release-Checklist) · 🇧🇩 [bn](uk-UA‐Release-Checklist) · 🇨🇿 [cs](uk-UA‐Release-Checklist) · 🇩🇰 [da](uk-UA‐Release-Checklist) · 🇩🇪 [de](uk-UA‐Release-Checklist) · 🇪🇸 [es](uk-UA‐Release-Checklist) · 🇮🇷 [fa](uk-UA‐Release-Checklist) · 🇫🇮 [fi](uk-UA‐Release-Checklist) · 🇫🇷 [fr](uk-UA‐Release-Checklist) · 🇮🇳 [gu](uk-UA‐Release-Checklist) · 🇮🇱 [he](uk-UA‐Release-Checklist) · 🇮🇳 [hi](uk-UA‐Release-Checklist) · 🇭🇺 [hu](uk-UA‐Release-Checklist) · 🇮🇩 [id](uk-UA‐Release-Checklist) · 🇮🇹 [it](uk-UA‐Release-Checklist) · 🇯🇵 [ja](uk-UA‐Release-Checklist) · 🇰🇷 [ko](uk-UA‐Release-Checklist) · 🇮🇳 [mr](uk-UA‐Release-Checklist) · 🇲🇾 [ms](uk-UA‐Release-Checklist) · 🇳🇱 [nl](uk-UA‐Release-Checklist) · 🇳🇴 [no](uk-UA‐Release-Checklist) · 🇵🇭 [phi](uk-UA‐Release-Checklist) · 🇵🇱 [pl](uk-UA‐Release-Checklist) · 🇵🇹 [pt](uk-UA‐Release-Checklist) · 🇧🇷 [pt-BR](uk-UA‐Release-Checklist) · 🇷🇴 [ro](uk-UA‐Release-Checklist) · 🇷🇺 [ru](uk-UA‐Release-Checklist) · 🇸🇰 [sk](uk-UA‐Release-Checklist) · 🇸🇪 [sv](uk-UA‐Release-Checklist) · 🇰🇪 [sw](uk-UA‐Release-Checklist) · 🇮🇳 [ta](uk-UA‐Release-Checklist) · 🇮🇳 [te](uk-UA‐Release-Checklist) · 🇹🇭 [th](uk-UA‐Release-Checklist) · 🇹🇷 [tr](uk-UA‐Release-Checklist) · 🇺🇦 [uk-UA](uk-UA‐Release-Checklist) · 🇵🇰 [ur](uk-UA‐Release-Checklist) · 🇻🇳 [vi](uk-UA‐Release-Checklist) · 🇨🇳 [zh-CN](uk-UA‐Release-Checklist)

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
