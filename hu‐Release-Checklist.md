> **🇭🇺 Magyar** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Magyar)

🌐 **Languages:** 🇺🇸 [English](hu‐Release-Checklist) · 🇸🇦 [ar](hu‐Release-Checklist) · 🇧🇬 [bg](hu‐Release-Checklist) · 🇧🇩 [bn](hu‐Release-Checklist) · 🇨🇿 [cs](hu‐Release-Checklist) · 🇩🇰 [da](hu‐Release-Checklist) · 🇩🇪 [de](hu‐Release-Checklist) · 🇪🇸 [es](hu‐Release-Checklist) · 🇮🇷 [fa](hu‐Release-Checklist) · 🇫🇮 [fi](hu‐Release-Checklist) · 🇫🇷 [fr](hu‐Release-Checklist) · 🇮🇳 [gu](hu‐Release-Checklist) · 🇮🇱 [he](hu‐Release-Checklist) · 🇮🇳 [hi](hu‐Release-Checklist) · 🇭🇺 [hu](hu‐Release-Checklist) · 🇮🇩 [id](hu‐Release-Checklist) · 🇮🇹 [it](hu‐Release-Checklist) · 🇯🇵 [ja](hu‐Release-Checklist) · 🇰🇷 [ko](hu‐Release-Checklist) · 🇮🇳 [mr](hu‐Release-Checklist) · 🇲🇾 [ms](hu‐Release-Checklist) · 🇳🇱 [nl](hu‐Release-Checklist) · 🇳🇴 [no](hu‐Release-Checklist) · 🇵🇭 [phi](hu‐Release-Checklist) · 🇵🇱 [pl](hu‐Release-Checklist) · 🇵🇹 [pt](hu‐Release-Checklist) · 🇧🇷 [pt-BR](hu‐Release-Checklist) · 🇷🇴 [ro](hu‐Release-Checklist) · 🇷🇺 [ru](hu‐Release-Checklist) · 🇸🇰 [sk](hu‐Release-Checklist) · 🇸🇪 [sv](hu‐Release-Checklist) · 🇰🇪 [sw](hu‐Release-Checklist) · 🇮🇳 [ta](hu‐Release-Checklist) · 🇮🇳 [te](hu‐Release-Checklist) · 🇹🇭 [th](hu‐Release-Checklist) · 🇹🇷 [tr](hu‐Release-Checklist) · 🇺🇦 [uk-UA](hu‐Release-Checklist) · 🇵🇰 [ur](hu‐Release-Checklist) · 🇻🇳 [vi](hu‐Release-Checklist) · 🇨🇳 [zh-CN](hu‐Release-Checklist)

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
