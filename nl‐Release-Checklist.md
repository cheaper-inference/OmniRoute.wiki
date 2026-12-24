> **🇳🇱 Nederlands** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Nederlands)

🌐 **Languages:** 🇺🇸 [English](nl‐Release-Checklist) · 🇸🇦 [ar](nl‐Release-Checklist) · 🇧🇬 [bg](nl‐Release-Checklist) · 🇧🇩 [bn](nl‐Release-Checklist) · 🇨🇿 [cs](nl‐Release-Checklist) · 🇩🇰 [da](nl‐Release-Checklist) · 🇩🇪 [de](nl‐Release-Checklist) · 🇪🇸 [es](nl‐Release-Checklist) · 🇮🇷 [fa](nl‐Release-Checklist) · 🇫🇮 [fi](nl‐Release-Checklist) · 🇫🇷 [fr](nl‐Release-Checklist) · 🇮🇳 [gu](nl‐Release-Checklist) · 🇮🇱 [he](nl‐Release-Checklist) · 🇮🇳 [hi](nl‐Release-Checklist) · 🇭🇺 [hu](nl‐Release-Checklist) · 🇮🇩 [id](nl‐Release-Checklist) · 🇮🇹 [it](nl‐Release-Checklist) · 🇯🇵 [ja](nl‐Release-Checklist) · 🇰🇷 [ko](nl‐Release-Checklist) · 🇮🇳 [mr](nl‐Release-Checklist) · 🇲🇾 [ms](nl‐Release-Checklist) · 🇳🇱 [nl](nl‐Release-Checklist) · 🇳🇴 [no](nl‐Release-Checklist) · 🇵🇭 [phi](nl‐Release-Checklist) · 🇵🇱 [pl](nl‐Release-Checklist) · 🇵🇹 [pt](nl‐Release-Checklist) · 🇧🇷 [pt-BR](nl‐Release-Checklist) · 🇷🇴 [ro](nl‐Release-Checklist) · 🇷🇺 [ru](nl‐Release-Checklist) · 🇸🇰 [sk](nl‐Release-Checklist) · 🇸🇪 [sv](nl‐Release-Checklist) · 🇰🇪 [sw](nl‐Release-Checklist) · 🇮🇳 [ta](nl‐Release-Checklist) · 🇮🇳 [te](nl‐Release-Checklist) · 🇹🇭 [th](nl‐Release-Checklist) · 🇹🇷 [tr](nl‐Release-Checklist) · 🇺🇦 [uk-UA](nl‐Release-Checklist) · 🇵🇰 [ur](nl‐Release-Checklist) · 🇻🇳 [vi](nl‐Release-Checklist) · 🇨🇳 [zh-CN](nl‐Release-Checklist)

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
