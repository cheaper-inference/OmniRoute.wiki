> **🇵🇹 Português** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Português (Portugal))

🌐 **Languages:** 🇺🇸 [English](pt‐Release-Checklist) · 🇸🇦 [ar](pt‐Release-Checklist) · 🇧🇬 [bg](pt‐Release-Checklist) · 🇧🇩 [bn](pt‐Release-Checklist) · 🇨🇿 [cs](pt‐Release-Checklist) · 🇩🇰 [da](pt‐Release-Checklist) · 🇩🇪 [de](pt‐Release-Checklist) · 🇪🇸 [es](pt‐Release-Checklist) · 🇮🇷 [fa](pt‐Release-Checklist) · 🇫🇮 [fi](pt‐Release-Checklist) · 🇫🇷 [fr](pt‐Release-Checklist) · 🇮🇳 [gu](pt‐Release-Checklist) · 🇮🇱 [he](pt‐Release-Checklist) · 🇮🇳 [hi](pt‐Release-Checklist) · 🇭🇺 [hu](pt‐Release-Checklist) · 🇮🇩 [id](pt‐Release-Checklist) · 🇮🇹 [it](pt‐Release-Checklist) · 🇯🇵 [ja](pt‐Release-Checklist) · 🇰🇷 [ko](pt‐Release-Checklist) · 🇮🇳 [mr](pt‐Release-Checklist) · 🇲🇾 [ms](pt‐Release-Checklist) · 🇳🇱 [nl](pt‐Release-Checklist) · 🇳🇴 [no](pt‐Release-Checklist) · 🇵🇭 [phi](pt‐Release-Checklist) · 🇵🇱 [pl](pt‐Release-Checklist) · 🇵🇹 [pt](pt‐Release-Checklist) · 🇧🇷 [pt-BR](pt‐Release-Checklist) · 🇷🇴 [ro](pt‐Release-Checklist) · 🇷🇺 [ru](pt‐Release-Checklist) · 🇸🇰 [sk](pt‐Release-Checklist) · 🇸🇪 [sv](pt‐Release-Checklist) · 🇰🇪 [sw](pt‐Release-Checklist) · 🇮🇳 [ta](pt‐Release-Checklist) · 🇮🇳 [te](pt‐Release-Checklist) · 🇹🇭 [th](pt‐Release-Checklist) · 🇹🇷 [tr](pt‐Release-Checklist) · 🇺🇦 [uk-UA](pt‐Release-Checklist) · 🇵🇰 [ur](pt‐Release-Checklist) · 🇻🇳 [vi](pt‐Release-Checklist) · 🇨🇳 [zh-CN](pt‐Release-Checklist)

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
