> **🇧🇩 বাংলা** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (বাংলা)

🌐 **Languages:** 🇺🇸 [English](bn‐Release-Checklist) · 🇸🇦 [ar](bn‐Release-Checklist) · 🇧🇬 [bg](bn‐Release-Checklist) · 🇧🇩 [bn](bn‐Release-Checklist) · 🇨🇿 [cs](bn‐Release-Checklist) · 🇩🇰 [da](bn‐Release-Checklist) · 🇩🇪 [de](bn‐Release-Checklist) · 🇪🇸 [es](bn‐Release-Checklist) · 🇮🇷 [fa](bn‐Release-Checklist) · 🇫🇮 [fi](bn‐Release-Checklist) · 🇫🇷 [fr](bn‐Release-Checklist) · 🇮🇳 [gu](bn‐Release-Checklist) · 🇮🇱 [he](bn‐Release-Checklist) · 🇮🇳 [hi](bn‐Release-Checklist) · 🇭🇺 [hu](bn‐Release-Checklist) · 🇮🇩 [id](bn‐Release-Checklist) · 🇮🇹 [it](bn‐Release-Checklist) · 🇯🇵 [ja](bn‐Release-Checklist) · 🇰🇷 [ko](bn‐Release-Checklist) · 🇮🇳 [mr](bn‐Release-Checklist) · 🇲🇾 [ms](bn‐Release-Checklist) · 🇳🇱 [nl](bn‐Release-Checklist) · 🇳🇴 [no](bn‐Release-Checklist) · 🇵🇭 [phi](bn‐Release-Checklist) · 🇵🇱 [pl](bn‐Release-Checklist) · 🇵🇹 [pt](bn‐Release-Checklist) · 🇧🇷 [pt-BR](bn‐Release-Checklist) · 🇷🇴 [ro](bn‐Release-Checklist) · 🇷🇺 [ru](bn‐Release-Checklist) · 🇸🇰 [sk](bn‐Release-Checklist) · 🇸🇪 [sv](bn‐Release-Checklist) · 🇰🇪 [sw](bn‐Release-Checklist) · 🇮🇳 [ta](bn‐Release-Checklist) · 🇮🇳 [te](bn‐Release-Checklist) · 🇹🇭 [th](bn‐Release-Checklist) · 🇹🇷 [tr](bn‐Release-Checklist) · 🇺🇦 [uk-UA](bn‐Release-Checklist) · 🇵🇰 [ur](bn‐Release-Checklist) · 🇻🇳 [vi](bn‐Release-Checklist) · 🇨🇳 [zh-CN](bn‐Release-Checklist)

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
