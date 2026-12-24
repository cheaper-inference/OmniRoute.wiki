> **🇸🇪 Svenska** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Svenska)

🌐 **Languages:** 🇺🇸 [English](sv‐Release-Checklist) · 🇸🇦 [ar](sv‐Release-Checklist) · 🇧🇬 [bg](sv‐Release-Checklist) · 🇧🇩 [bn](sv‐Release-Checklist) · 🇨🇿 [cs](sv‐Release-Checklist) · 🇩🇰 [da](sv‐Release-Checklist) · 🇩🇪 [de](sv‐Release-Checklist) · 🇪🇸 [es](sv‐Release-Checklist) · 🇮🇷 [fa](sv‐Release-Checklist) · 🇫🇮 [fi](sv‐Release-Checklist) · 🇫🇷 [fr](sv‐Release-Checklist) · 🇮🇳 [gu](sv‐Release-Checklist) · 🇮🇱 [he](sv‐Release-Checklist) · 🇮🇳 [hi](sv‐Release-Checklist) · 🇭🇺 [hu](sv‐Release-Checklist) · 🇮🇩 [id](sv‐Release-Checklist) · 🇮🇹 [it](sv‐Release-Checklist) · 🇯🇵 [ja](sv‐Release-Checklist) · 🇰🇷 [ko](sv‐Release-Checklist) · 🇮🇳 [mr](sv‐Release-Checklist) · 🇲🇾 [ms](sv‐Release-Checklist) · 🇳🇱 [nl](sv‐Release-Checklist) · 🇳🇴 [no](sv‐Release-Checklist) · 🇵🇭 [phi](sv‐Release-Checklist) · 🇵🇱 [pl](sv‐Release-Checklist) · 🇵🇹 [pt](sv‐Release-Checklist) · 🇧🇷 [pt-BR](sv‐Release-Checklist) · 🇷🇴 [ro](sv‐Release-Checklist) · 🇷🇺 [ru](sv‐Release-Checklist) · 🇸🇰 [sk](sv‐Release-Checklist) · 🇸🇪 [sv](sv‐Release-Checklist) · 🇰🇪 [sw](sv‐Release-Checklist) · 🇮🇳 [ta](sv‐Release-Checklist) · 🇮🇳 [te](sv‐Release-Checklist) · 🇹🇭 [th](sv‐Release-Checklist) · 🇹🇷 [tr](sv‐Release-Checklist) · 🇺🇦 [uk-UA](sv‐Release-Checklist) · 🇵🇰 [ur](sv‐Release-Checklist) · 🇻🇳 [vi](sv‐Release-Checklist) · 🇨🇳 [zh-CN](sv‐Release-Checklist)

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
