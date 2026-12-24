> **🇵🇰 اردو** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (اردو)

🌐 **Languages:** 🇺🇸 [English](ur‐Release-Checklist) · 🇸🇦 [ar](ur‐Release-Checklist) · 🇧🇬 [bg](ur‐Release-Checklist) · 🇧🇩 [bn](ur‐Release-Checklist) · 🇨🇿 [cs](ur‐Release-Checklist) · 🇩🇰 [da](ur‐Release-Checklist) · 🇩🇪 [de](ur‐Release-Checklist) · 🇪🇸 [es](ur‐Release-Checklist) · 🇮🇷 [fa](ur‐Release-Checklist) · 🇫🇮 [fi](ur‐Release-Checklist) · 🇫🇷 [fr](ur‐Release-Checklist) · 🇮🇳 [gu](ur‐Release-Checklist) · 🇮🇱 [he](ur‐Release-Checklist) · 🇮🇳 [hi](ur‐Release-Checklist) · 🇭🇺 [hu](ur‐Release-Checklist) · 🇮🇩 [id](ur‐Release-Checklist) · 🇮🇹 [it](ur‐Release-Checklist) · 🇯🇵 [ja](ur‐Release-Checklist) · 🇰🇷 [ko](ur‐Release-Checklist) · 🇮🇳 [mr](ur‐Release-Checklist) · 🇲🇾 [ms](ur‐Release-Checklist) · 🇳🇱 [nl](ur‐Release-Checklist) · 🇳🇴 [no](ur‐Release-Checklist) · 🇵🇭 [phi](ur‐Release-Checklist) · 🇵🇱 [pl](ur‐Release-Checklist) · 🇵🇹 [pt](ur‐Release-Checklist) · 🇧🇷 [pt-BR](ur‐Release-Checklist) · 🇷🇴 [ro](ur‐Release-Checklist) · 🇷🇺 [ru](ur‐Release-Checklist) · 🇸🇰 [sk](ur‐Release-Checklist) · 🇸🇪 [sv](ur‐Release-Checklist) · 🇰🇪 [sw](ur‐Release-Checklist) · 🇮🇳 [ta](ur‐Release-Checklist) · 🇮🇳 [te](ur‐Release-Checklist) · 🇹🇭 [th](ur‐Release-Checklist) · 🇹🇷 [tr](ur‐Release-Checklist) · 🇺🇦 [uk-UA](ur‐Release-Checklist) · 🇵🇰 [ur](ur‐Release-Checklist) · 🇻🇳 [vi](ur‐Release-Checklist) · 🇨🇳 [zh-CN](ur‐Release-Checklist)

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
