> **🇮🇱 עברית** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (עברית)

🌐 **Languages:** 🇺🇸 [English](he‐Release-Checklist) · 🇸🇦 [ar](he‐Release-Checklist) · 🇧🇬 [bg](he‐Release-Checklist) · 🇧🇩 [bn](he‐Release-Checklist) · 🇨🇿 [cs](he‐Release-Checklist) · 🇩🇰 [da](he‐Release-Checklist) · 🇩🇪 [de](he‐Release-Checklist) · 🇪🇸 [es](he‐Release-Checklist) · 🇮🇷 [fa](he‐Release-Checklist) · 🇫🇮 [fi](he‐Release-Checklist) · 🇫🇷 [fr](he‐Release-Checklist) · 🇮🇳 [gu](he‐Release-Checklist) · 🇮🇱 [he](he‐Release-Checklist) · 🇮🇳 [hi](he‐Release-Checklist) · 🇭🇺 [hu](he‐Release-Checklist) · 🇮🇩 [id](he‐Release-Checklist) · 🇮🇹 [it](he‐Release-Checklist) · 🇯🇵 [ja](he‐Release-Checklist) · 🇰🇷 [ko](he‐Release-Checklist) · 🇮🇳 [mr](he‐Release-Checklist) · 🇲🇾 [ms](he‐Release-Checklist) · 🇳🇱 [nl](he‐Release-Checklist) · 🇳🇴 [no](he‐Release-Checklist) · 🇵🇭 [phi](he‐Release-Checklist) · 🇵🇱 [pl](he‐Release-Checklist) · 🇵🇹 [pt](he‐Release-Checklist) · 🇧🇷 [pt-BR](he‐Release-Checklist) · 🇷🇴 [ro](he‐Release-Checklist) · 🇷🇺 [ru](he‐Release-Checklist) · 🇸🇰 [sk](he‐Release-Checklist) · 🇸🇪 [sv](he‐Release-Checklist) · 🇰🇪 [sw](he‐Release-Checklist) · 🇮🇳 [ta](he‐Release-Checklist) · 🇮🇳 [te](he‐Release-Checklist) · 🇹🇭 [th](he‐Release-Checklist) · 🇹🇷 [tr](he‐Release-Checklist) · 🇺🇦 [uk-UA](he‐Release-Checklist) · 🇵🇰 [ur](he‐Release-Checklist) · 🇻🇳 [vi](he‐Release-Checklist) · 🇨🇳 [zh-CN](he‐Release-Checklist)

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
