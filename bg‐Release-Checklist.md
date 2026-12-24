> **🇧🇬 Български** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Български)

🌐 **Languages:** 🇺🇸 [English](bg‐Release-Checklist) · 🇸🇦 [ar](bg‐Release-Checklist) · 🇧🇬 [bg](bg‐Release-Checklist) · 🇧🇩 [bn](bg‐Release-Checklist) · 🇨🇿 [cs](bg‐Release-Checklist) · 🇩🇰 [da](bg‐Release-Checklist) · 🇩🇪 [de](bg‐Release-Checklist) · 🇪🇸 [es](bg‐Release-Checklist) · 🇮🇷 [fa](bg‐Release-Checklist) · 🇫🇮 [fi](bg‐Release-Checklist) · 🇫🇷 [fr](bg‐Release-Checklist) · 🇮🇳 [gu](bg‐Release-Checklist) · 🇮🇱 [he](bg‐Release-Checklist) · 🇮🇳 [hi](bg‐Release-Checklist) · 🇭🇺 [hu](bg‐Release-Checklist) · 🇮🇩 [id](bg‐Release-Checklist) · 🇮🇹 [it](bg‐Release-Checklist) · 🇯🇵 [ja](bg‐Release-Checklist) · 🇰🇷 [ko](bg‐Release-Checklist) · 🇮🇳 [mr](bg‐Release-Checklist) · 🇲🇾 [ms](bg‐Release-Checklist) · 🇳🇱 [nl](bg‐Release-Checklist) · 🇳🇴 [no](bg‐Release-Checklist) · 🇵🇭 [phi](bg‐Release-Checklist) · 🇵🇱 [pl](bg‐Release-Checklist) · 🇵🇹 [pt](bg‐Release-Checklist) · 🇧🇷 [pt-BR](bg‐Release-Checklist) · 🇷🇴 [ro](bg‐Release-Checklist) · 🇷🇺 [ru](bg‐Release-Checklist) · 🇸🇰 [sk](bg‐Release-Checklist) · 🇸🇪 [sv](bg‐Release-Checklist) · 🇰🇪 [sw](bg‐Release-Checklist) · 🇮🇳 [ta](bg‐Release-Checklist) · 🇮🇳 [te](bg‐Release-Checklist) · 🇹🇭 [th](bg‐Release-Checklist) · 🇹🇷 [tr](bg‐Release-Checklist) · 🇺🇦 [uk-UA](bg‐Release-Checklist) · 🇵🇰 [ur](bg‐Release-Checklist) · 🇻🇳 [vi](bg‐Release-Checklist) · 🇨🇳 [zh-CN](bg‐Release-Checklist)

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
