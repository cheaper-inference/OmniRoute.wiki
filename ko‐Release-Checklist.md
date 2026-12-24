> **🇰🇷 한국어** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (한국어)

🌐 **Languages:** 🇺🇸 [English](ko‐Release-Checklist) · 🇸🇦 [ar](ko‐Release-Checklist) · 🇧🇬 [bg](ko‐Release-Checklist) · 🇧🇩 [bn](ko‐Release-Checklist) · 🇨🇿 [cs](ko‐Release-Checklist) · 🇩🇰 [da](ko‐Release-Checklist) · 🇩🇪 [de](ko‐Release-Checklist) · 🇪🇸 [es](ko‐Release-Checklist) · 🇮🇷 [fa](ko‐Release-Checklist) · 🇫🇮 [fi](ko‐Release-Checklist) · 🇫🇷 [fr](ko‐Release-Checklist) · 🇮🇳 [gu](ko‐Release-Checklist) · 🇮🇱 [he](ko‐Release-Checklist) · 🇮🇳 [hi](ko‐Release-Checklist) · 🇭🇺 [hu](ko‐Release-Checklist) · 🇮🇩 [id](ko‐Release-Checklist) · 🇮🇹 [it](ko‐Release-Checklist) · 🇯🇵 [ja](ko‐Release-Checklist) · 🇰🇷 [ko](ko‐Release-Checklist) · 🇮🇳 [mr](ko‐Release-Checklist) · 🇲🇾 [ms](ko‐Release-Checklist) · 🇳🇱 [nl](ko‐Release-Checklist) · 🇳🇴 [no](ko‐Release-Checklist) · 🇵🇭 [phi](ko‐Release-Checklist) · 🇵🇱 [pl](ko‐Release-Checklist) · 🇵🇹 [pt](ko‐Release-Checklist) · 🇧🇷 [pt-BR](ko‐Release-Checklist) · 🇷🇴 [ro](ko‐Release-Checklist) · 🇷🇺 [ru](ko‐Release-Checklist) · 🇸🇰 [sk](ko‐Release-Checklist) · 🇸🇪 [sv](ko‐Release-Checklist) · 🇰🇪 [sw](ko‐Release-Checklist) · 🇮🇳 [ta](ko‐Release-Checklist) · 🇮🇳 [te](ko‐Release-Checklist) · 🇹🇭 [th](ko‐Release-Checklist) · 🇹🇷 [tr](ko‐Release-Checklist) · 🇺🇦 [uk-UA](ko‐Release-Checklist) · 🇵🇰 [ur](ko‐Release-Checklist) · 🇻🇳 [vi](ko‐Release-Checklist) · 🇨🇳 [zh-CN](ko‐Release-Checklist)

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
