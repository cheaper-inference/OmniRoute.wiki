> **🇵🇭 Filipino** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Filipino)

🌐 **Languages:** 🇺🇸 [English](phi‐Release-Checklist) · 🇸🇦 [ar](phi‐Release-Checklist) · 🇧🇬 [bg](phi‐Release-Checklist) · 🇧🇩 [bn](phi‐Release-Checklist) · 🇨🇿 [cs](phi‐Release-Checklist) · 🇩🇰 [da](phi‐Release-Checklist) · 🇩🇪 [de](phi‐Release-Checklist) · 🇪🇸 [es](phi‐Release-Checklist) · 🇮🇷 [fa](phi‐Release-Checklist) · 🇫🇮 [fi](phi‐Release-Checklist) · 🇫🇷 [fr](phi‐Release-Checklist) · 🇮🇳 [gu](phi‐Release-Checklist) · 🇮🇱 [he](phi‐Release-Checklist) · 🇮🇳 [hi](phi‐Release-Checklist) · 🇭🇺 [hu](phi‐Release-Checklist) · 🇮🇩 [id](phi‐Release-Checklist) · 🇮🇹 [it](phi‐Release-Checklist) · 🇯🇵 [ja](phi‐Release-Checklist) · 🇰🇷 [ko](phi‐Release-Checklist) · 🇮🇳 [mr](phi‐Release-Checklist) · 🇲🇾 [ms](phi‐Release-Checklist) · 🇳🇱 [nl](phi‐Release-Checklist) · 🇳🇴 [no](phi‐Release-Checklist) · 🇵🇭 [phi](phi‐Release-Checklist) · 🇵🇱 [pl](phi‐Release-Checklist) · 🇵🇹 [pt](phi‐Release-Checklist) · 🇧🇷 [pt-BR](phi‐Release-Checklist) · 🇷🇴 [ro](phi‐Release-Checklist) · 🇷🇺 [ru](phi‐Release-Checklist) · 🇸🇰 [sk](phi‐Release-Checklist) · 🇸🇪 [sv](phi‐Release-Checklist) · 🇰🇪 [sw](phi‐Release-Checklist) · 🇮🇳 [ta](phi‐Release-Checklist) · 🇮🇳 [te](phi‐Release-Checklist) · 🇹🇭 [th](phi‐Release-Checklist) · 🇹🇷 [tr](phi‐Release-Checklist) · 🇺🇦 [uk-UA](phi‐Release-Checklist) · 🇵🇰 [ur](phi‐Release-Checklist) · 🇻🇳 [vi](phi‐Release-Checklist) · 🇨🇳 [zh-CN](phi‐Release-Checklist)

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
