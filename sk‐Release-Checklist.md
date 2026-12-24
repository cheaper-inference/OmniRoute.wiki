> **🇸🇰 Slovenčina** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Slovenčina)

🌐 **Languages:** 🇺🇸 [English](sk‐Release-Checklist) · 🇸🇦 [ar](sk‐Release-Checklist) · 🇧🇬 [bg](sk‐Release-Checklist) · 🇧🇩 [bn](sk‐Release-Checklist) · 🇨🇿 [cs](sk‐Release-Checklist) · 🇩🇰 [da](sk‐Release-Checklist) · 🇩🇪 [de](sk‐Release-Checklist) · 🇪🇸 [es](sk‐Release-Checklist) · 🇮🇷 [fa](sk‐Release-Checklist) · 🇫🇮 [fi](sk‐Release-Checklist) · 🇫🇷 [fr](sk‐Release-Checklist) · 🇮🇳 [gu](sk‐Release-Checklist) · 🇮🇱 [he](sk‐Release-Checklist) · 🇮🇳 [hi](sk‐Release-Checklist) · 🇭🇺 [hu](sk‐Release-Checklist) · 🇮🇩 [id](sk‐Release-Checklist) · 🇮🇹 [it](sk‐Release-Checklist) · 🇯🇵 [ja](sk‐Release-Checklist) · 🇰🇷 [ko](sk‐Release-Checklist) · 🇮🇳 [mr](sk‐Release-Checklist) · 🇲🇾 [ms](sk‐Release-Checklist) · 🇳🇱 [nl](sk‐Release-Checklist) · 🇳🇴 [no](sk‐Release-Checklist) · 🇵🇭 [phi](sk‐Release-Checklist) · 🇵🇱 [pl](sk‐Release-Checklist) · 🇵🇹 [pt](sk‐Release-Checklist) · 🇧🇷 [pt-BR](sk‐Release-Checklist) · 🇷🇴 [ro](sk‐Release-Checklist) · 🇷🇺 [ru](sk‐Release-Checklist) · 🇸🇰 [sk](sk‐Release-Checklist) · 🇸🇪 [sv](sk‐Release-Checklist) · 🇰🇪 [sw](sk‐Release-Checklist) · 🇮🇳 [ta](sk‐Release-Checklist) · 🇮🇳 [te](sk‐Release-Checklist) · 🇹🇭 [th](sk‐Release-Checklist) · 🇹🇷 [tr](sk‐Release-Checklist) · 🇺🇦 [uk-UA](sk‐Release-Checklist) · 🇵🇰 [ur](sk‐Release-Checklist) · 🇻🇳 [vi](sk‐Release-Checklist) · 🇨🇳 [zh-CN](sk‐Release-Checklist)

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
