> **🇮🇳 தமிழ்** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (தமிழ்)

🌐 **Languages:** 🇺🇸 [English](ta‐Release-Checklist) · 🇸🇦 [ar](ta‐Release-Checklist) · 🇧🇬 [bg](ta‐Release-Checklist) · 🇧🇩 [bn](ta‐Release-Checklist) · 🇨🇿 [cs](ta‐Release-Checklist) · 🇩🇰 [da](ta‐Release-Checklist) · 🇩🇪 [de](ta‐Release-Checklist) · 🇪🇸 [es](ta‐Release-Checklist) · 🇮🇷 [fa](ta‐Release-Checklist) · 🇫🇮 [fi](ta‐Release-Checklist) · 🇫🇷 [fr](ta‐Release-Checklist) · 🇮🇳 [gu](ta‐Release-Checklist) · 🇮🇱 [he](ta‐Release-Checklist) · 🇮🇳 [hi](ta‐Release-Checklist) · 🇭🇺 [hu](ta‐Release-Checklist) · 🇮🇩 [id](ta‐Release-Checklist) · 🇮🇹 [it](ta‐Release-Checklist) · 🇯🇵 [ja](ta‐Release-Checklist) · 🇰🇷 [ko](ta‐Release-Checklist) · 🇮🇳 [mr](ta‐Release-Checklist) · 🇲🇾 [ms](ta‐Release-Checklist) · 🇳🇱 [nl](ta‐Release-Checklist) · 🇳🇴 [no](ta‐Release-Checklist) · 🇵🇭 [phi](ta‐Release-Checklist) · 🇵🇱 [pl](ta‐Release-Checklist) · 🇵🇹 [pt](ta‐Release-Checklist) · 🇧🇷 [pt-BR](ta‐Release-Checklist) · 🇷🇴 [ro](ta‐Release-Checklist) · 🇷🇺 [ru](ta‐Release-Checklist) · 🇸🇰 [sk](ta‐Release-Checklist) · 🇸🇪 [sv](ta‐Release-Checklist) · 🇰🇪 [sw](ta‐Release-Checklist) · 🇮🇳 [ta](ta‐Release-Checklist) · 🇮🇳 [te](ta‐Release-Checklist) · 🇹🇭 [th](ta‐Release-Checklist) · 🇹🇷 [tr](ta‐Release-Checklist) · 🇺🇦 [uk-UA](ta‐Release-Checklist) · 🇵🇰 [ur](ta‐Release-Checklist) · 🇻🇳 [vi](ta‐Release-Checklist) · 🇨🇳 [zh-CN](ta‐Release-Checklist)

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
