> **🇮🇳 हिन्दी** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (हिन्दी)

🌐 **Languages:** 🇺🇸 [English](hi‐Release-Checklist) · 🇸🇦 [ar](hi‐Release-Checklist) · 🇧🇬 [bg](hi‐Release-Checklist) · 🇧🇩 [bn](hi‐Release-Checklist) · 🇨🇿 [cs](hi‐Release-Checklist) · 🇩🇰 [da](hi‐Release-Checklist) · 🇩🇪 [de](hi‐Release-Checklist) · 🇪🇸 [es](hi‐Release-Checklist) · 🇮🇷 [fa](hi‐Release-Checklist) · 🇫🇮 [fi](hi‐Release-Checklist) · 🇫🇷 [fr](hi‐Release-Checklist) · 🇮🇳 [gu](hi‐Release-Checklist) · 🇮🇱 [he](hi‐Release-Checklist) · 🇮🇳 [hi](hi‐Release-Checklist) · 🇭🇺 [hu](hi‐Release-Checklist) · 🇮🇩 [id](hi‐Release-Checklist) · 🇮🇹 [it](hi‐Release-Checklist) · 🇯🇵 [ja](hi‐Release-Checklist) · 🇰🇷 [ko](hi‐Release-Checklist) · 🇮🇳 [mr](hi‐Release-Checklist) · 🇲🇾 [ms](hi‐Release-Checklist) · 🇳🇱 [nl](hi‐Release-Checklist) · 🇳🇴 [no](hi‐Release-Checklist) · 🇵🇭 [phi](hi‐Release-Checklist) · 🇵🇱 [pl](hi‐Release-Checklist) · 🇵🇹 [pt](hi‐Release-Checklist) · 🇧🇷 [pt-BR](hi‐Release-Checklist) · 🇷🇴 [ro](hi‐Release-Checklist) · 🇷🇺 [ru](hi‐Release-Checklist) · 🇸🇰 [sk](hi‐Release-Checklist) · 🇸🇪 [sv](hi‐Release-Checklist) · 🇰🇪 [sw](hi‐Release-Checklist) · 🇮🇳 [ta](hi‐Release-Checklist) · 🇮🇳 [te](hi‐Release-Checklist) · 🇹🇭 [th](hi‐Release-Checklist) · 🇹🇷 [tr](hi‐Release-Checklist) · 🇺🇦 [uk-UA](hi‐Release-Checklist) · 🇵🇰 [ur](hi‐Release-Checklist) · 🇻🇳 [vi](hi‐Release-Checklist) · 🇨🇳 [zh-CN](hi‐Release-Checklist)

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
