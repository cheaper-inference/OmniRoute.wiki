> **🇷🇺 Русский** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Русский)

🌐 **Languages:** 🇺🇸 [English](ru‐Release-Checklist) · 🇸🇦 [ar](ru‐Release-Checklist) · 🇧🇬 [bg](ru‐Release-Checklist) · 🇧🇩 [bn](ru‐Release-Checklist) · 🇨🇿 [cs](ru‐Release-Checklist) · 🇩🇰 [da](ru‐Release-Checklist) · 🇩🇪 [de](ru‐Release-Checklist) · 🇪🇸 [es](ru‐Release-Checklist) · 🇮🇷 [fa](ru‐Release-Checklist) · 🇫🇮 [fi](ru‐Release-Checklist) · 🇫🇷 [fr](ru‐Release-Checklist) · 🇮🇳 [gu](ru‐Release-Checklist) · 🇮🇱 [he](ru‐Release-Checklist) · 🇮🇳 [hi](ru‐Release-Checklist) · 🇭🇺 [hu](ru‐Release-Checklist) · 🇮🇩 [id](ru‐Release-Checklist) · 🇮🇹 [it](ru‐Release-Checklist) · 🇯🇵 [ja](ru‐Release-Checklist) · 🇰🇷 [ko](ru‐Release-Checklist) · 🇮🇳 [mr](ru‐Release-Checklist) · 🇲🇾 [ms](ru‐Release-Checklist) · 🇳🇱 [nl](ru‐Release-Checklist) · 🇳🇴 [no](ru‐Release-Checklist) · 🇵🇭 [phi](ru‐Release-Checklist) · 🇵🇱 [pl](ru‐Release-Checklist) · 🇵🇹 [pt](ru‐Release-Checklist) · 🇧🇷 [pt-BR](ru‐Release-Checklist) · 🇷🇴 [ro](ru‐Release-Checklist) · 🇷🇺 [ru](ru‐Release-Checklist) · 🇸🇰 [sk](ru‐Release-Checklist) · 🇸🇪 [sv](ru‐Release-Checklist) · 🇰🇪 [sw](ru‐Release-Checklist) · 🇮🇳 [ta](ru‐Release-Checklist) · 🇮🇳 [te](ru‐Release-Checklist) · 🇹🇭 [th](ru‐Release-Checklist) · 🇹🇷 [tr](ru‐Release-Checklist) · 🇺🇦 [uk-UA](ru‐Release-Checklist) · 🇵🇰 [ur](ru‐Release-Checklist) · 🇻🇳 [vi](ru‐Release-Checklist) · 🇨🇳 [zh-CN](ru‐Release-Checklist)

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
