> **🇻🇳 Tiếng Việt** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Tiếng Việt)

🌐 **Languages:** 🇺🇸 [English](vi‐Release-Checklist) · 🇸🇦 [ar](vi‐Release-Checklist) · 🇧🇬 [bg](vi‐Release-Checklist) · 🇧🇩 [bn](vi‐Release-Checklist) · 🇨🇿 [cs](vi‐Release-Checklist) · 🇩🇰 [da](vi‐Release-Checklist) · 🇩🇪 [de](vi‐Release-Checklist) · 🇪🇸 [es](vi‐Release-Checklist) · 🇮🇷 [fa](vi‐Release-Checklist) · 🇫🇮 [fi](vi‐Release-Checklist) · 🇫🇷 [fr](vi‐Release-Checklist) · 🇮🇳 [gu](vi‐Release-Checklist) · 🇮🇱 [he](vi‐Release-Checklist) · 🇮🇳 [hi](vi‐Release-Checklist) · 🇭🇺 [hu](vi‐Release-Checklist) · 🇮🇩 [id](vi‐Release-Checklist) · 🇮🇹 [it](vi‐Release-Checklist) · 🇯🇵 [ja](vi‐Release-Checklist) · 🇰🇷 [ko](vi‐Release-Checklist) · 🇮🇳 [mr](vi‐Release-Checklist) · 🇲🇾 [ms](vi‐Release-Checklist) · 🇳🇱 [nl](vi‐Release-Checklist) · 🇳🇴 [no](vi‐Release-Checklist) · 🇵🇭 [phi](vi‐Release-Checklist) · 🇵🇱 [pl](vi‐Release-Checklist) · 🇵🇹 [pt](vi‐Release-Checklist) · 🇧🇷 [pt-BR](vi‐Release-Checklist) · 🇷🇴 [ro](vi‐Release-Checklist) · 🇷🇺 [ru](vi‐Release-Checklist) · 🇸🇰 [sk](vi‐Release-Checklist) · 🇸🇪 [sv](vi‐Release-Checklist) · 🇰🇪 [sw](vi‐Release-Checklist) · 🇮🇳 [ta](vi‐Release-Checklist) · 🇮🇳 [te](vi‐Release-Checklist) · 🇹🇭 [th](vi‐Release-Checklist) · 🇹🇷 [tr](vi‐Release-Checklist) · 🇺🇦 [uk-UA](vi‐Release-Checklist) · 🇵🇰 [ur](vi‐Release-Checklist) · 🇻🇳 [vi](vi‐Release-Checklist) · 🇨🇳 [zh-CN](vi‐Release-Checklist)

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
