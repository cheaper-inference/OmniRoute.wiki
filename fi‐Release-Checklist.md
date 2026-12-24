> **🇫🇮 Suomi** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Suomi)

🌐 **Languages:** 🇺🇸 [English](fi‐Release-Checklist) · 🇸🇦 [ar](fi‐Release-Checklist) · 🇧🇬 [bg](fi‐Release-Checklist) · 🇧🇩 [bn](fi‐Release-Checklist) · 🇨🇿 [cs](fi‐Release-Checklist) · 🇩🇰 [da](fi‐Release-Checklist) · 🇩🇪 [de](fi‐Release-Checklist) · 🇪🇸 [es](fi‐Release-Checklist) · 🇮🇷 [fa](fi‐Release-Checklist) · 🇫🇮 [fi](fi‐Release-Checklist) · 🇫🇷 [fr](fi‐Release-Checklist) · 🇮🇳 [gu](fi‐Release-Checklist) · 🇮🇱 [he](fi‐Release-Checklist) · 🇮🇳 [hi](fi‐Release-Checklist) · 🇭🇺 [hu](fi‐Release-Checklist) · 🇮🇩 [id](fi‐Release-Checklist) · 🇮🇹 [it](fi‐Release-Checklist) · 🇯🇵 [ja](fi‐Release-Checklist) · 🇰🇷 [ko](fi‐Release-Checklist) · 🇮🇳 [mr](fi‐Release-Checklist) · 🇲🇾 [ms](fi‐Release-Checklist) · 🇳🇱 [nl](fi‐Release-Checklist) · 🇳🇴 [no](fi‐Release-Checklist) · 🇵🇭 [phi](fi‐Release-Checklist) · 🇵🇱 [pl](fi‐Release-Checklist) · 🇵🇹 [pt](fi‐Release-Checklist) · 🇧🇷 [pt-BR](fi‐Release-Checklist) · 🇷🇴 [ro](fi‐Release-Checklist) · 🇷🇺 [ru](fi‐Release-Checklist) · 🇸🇰 [sk](fi‐Release-Checklist) · 🇸🇪 [sv](fi‐Release-Checklist) · 🇰🇪 [sw](fi‐Release-Checklist) · 🇮🇳 [ta](fi‐Release-Checklist) · 🇮🇳 [te](fi‐Release-Checklist) · 🇹🇭 [th](fi‐Release-Checklist) · 🇹🇷 [tr](fi‐Release-Checklist) · 🇺🇦 [uk-UA](fi‐Release-Checklist) · 🇵🇰 [ur](fi‐Release-Checklist) · 🇻🇳 [vi](fi‐Release-Checklist) · 🇨🇳 [zh-CN](fi‐Release-Checklist)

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
