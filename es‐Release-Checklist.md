> **🇪🇸 Español** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Español)

🌐 **Languages:** 🇺🇸 [English](es‐Release-Checklist) · 🇸🇦 [ar](es‐Release-Checklist) · 🇧🇬 [bg](es‐Release-Checklist) · 🇧🇩 [bn](es‐Release-Checklist) · 🇨🇿 [cs](es‐Release-Checklist) · 🇩🇰 [da](es‐Release-Checklist) · 🇩🇪 [de](es‐Release-Checklist) · 🇪🇸 [es](es‐Release-Checklist) · 🇮🇷 [fa](es‐Release-Checklist) · 🇫🇮 [fi](es‐Release-Checklist) · 🇫🇷 [fr](es‐Release-Checklist) · 🇮🇳 [gu](es‐Release-Checklist) · 🇮🇱 [he](es‐Release-Checklist) · 🇮🇳 [hi](es‐Release-Checklist) · 🇭🇺 [hu](es‐Release-Checklist) · 🇮🇩 [id](es‐Release-Checklist) · 🇮🇹 [it](es‐Release-Checklist) · 🇯🇵 [ja](es‐Release-Checklist) · 🇰🇷 [ko](es‐Release-Checklist) · 🇮🇳 [mr](es‐Release-Checklist) · 🇲🇾 [ms](es‐Release-Checklist) · 🇳🇱 [nl](es‐Release-Checklist) · 🇳🇴 [no](es‐Release-Checklist) · 🇵🇭 [phi](es‐Release-Checklist) · 🇵🇱 [pl](es‐Release-Checklist) · 🇵🇹 [pt](es‐Release-Checklist) · 🇧🇷 [pt-BR](es‐Release-Checklist) · 🇷🇴 [ro](es‐Release-Checklist) · 🇷🇺 [ru](es‐Release-Checklist) · 🇸🇰 [sk](es‐Release-Checklist) · 🇸🇪 [sv](es‐Release-Checklist) · 🇰🇪 [sw](es‐Release-Checklist) · 🇮🇳 [ta](es‐Release-Checklist) · 🇮🇳 [te](es‐Release-Checklist) · 🇹🇭 [th](es‐Release-Checklist) · 🇹🇷 [tr](es‐Release-Checklist) · 🇺🇦 [uk-UA](es‐Release-Checklist) · 🇵🇰 [ur](es‐Release-Checklist) · 🇻🇳 [vi](es‐Release-Checklist) · 🇨🇳 [zh-CN](es‐Release-Checklist)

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
