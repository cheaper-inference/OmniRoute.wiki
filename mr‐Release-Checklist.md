> **🇮🇳 मराठी** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (मराठी)

🌐 **Languages:** 🇺🇸 [English](mr‐Release-Checklist) · 🇸🇦 [ar](mr‐Release-Checklist) · 🇧🇬 [bg](mr‐Release-Checklist) · 🇧🇩 [bn](mr‐Release-Checklist) · 🇨🇿 [cs](mr‐Release-Checklist) · 🇩🇰 [da](mr‐Release-Checklist) · 🇩🇪 [de](mr‐Release-Checklist) · 🇪🇸 [es](mr‐Release-Checklist) · 🇮🇷 [fa](mr‐Release-Checklist) · 🇫🇮 [fi](mr‐Release-Checklist) · 🇫🇷 [fr](mr‐Release-Checklist) · 🇮🇳 [gu](mr‐Release-Checklist) · 🇮🇱 [he](mr‐Release-Checklist) · 🇮🇳 [hi](mr‐Release-Checklist) · 🇭🇺 [hu](mr‐Release-Checklist) · 🇮🇩 [id](mr‐Release-Checklist) · 🇮🇹 [it](mr‐Release-Checklist) · 🇯🇵 [ja](mr‐Release-Checklist) · 🇰🇷 [ko](mr‐Release-Checklist) · 🇮🇳 [mr](mr‐Release-Checklist) · 🇲🇾 [ms](mr‐Release-Checklist) · 🇳🇱 [nl](mr‐Release-Checklist) · 🇳🇴 [no](mr‐Release-Checklist) · 🇵🇭 [phi](mr‐Release-Checklist) · 🇵🇱 [pl](mr‐Release-Checklist) · 🇵🇹 [pt](mr‐Release-Checklist) · 🇧🇷 [pt-BR](mr‐Release-Checklist) · 🇷🇴 [ro](mr‐Release-Checklist) · 🇷🇺 [ru](mr‐Release-Checklist) · 🇸🇰 [sk](mr‐Release-Checklist) · 🇸🇪 [sv](mr‐Release-Checklist) · 🇰🇪 [sw](mr‐Release-Checklist) · 🇮🇳 [ta](mr‐Release-Checklist) · 🇮🇳 [te](mr‐Release-Checklist) · 🇹🇭 [th](mr‐Release-Checklist) · 🇹🇷 [tr](mr‐Release-Checklist) · 🇺🇦 [uk-UA](mr‐Release-Checklist) · 🇵🇰 [ur](mr‐Release-Checklist) · 🇻🇳 [vi](mr‐Release-Checklist) · 🇨🇳 [zh-CN](mr‐Release-Checklist)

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
