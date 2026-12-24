> **🇨🇿 Čeština** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Čeština)

🌐 **Languages:** 🇺🇸 [English](cs‐Release-Checklist) · 🇸🇦 [ar](cs‐Release-Checklist) · 🇧🇬 [bg](cs‐Release-Checklist) · 🇧🇩 [bn](cs‐Release-Checklist) · 🇨🇿 [cs](cs‐Release-Checklist) · 🇩🇰 [da](cs‐Release-Checklist) · 🇩🇪 [de](cs‐Release-Checklist) · 🇪🇸 [es](cs‐Release-Checklist) · 🇮🇷 [fa](cs‐Release-Checklist) · 🇫🇮 [fi](cs‐Release-Checklist) · 🇫🇷 [fr](cs‐Release-Checklist) · 🇮🇳 [gu](cs‐Release-Checklist) · 🇮🇱 [he](cs‐Release-Checklist) · 🇮🇳 [hi](cs‐Release-Checklist) · 🇭🇺 [hu](cs‐Release-Checklist) · 🇮🇩 [id](cs‐Release-Checklist) · 🇮🇹 [it](cs‐Release-Checklist) · 🇯🇵 [ja](cs‐Release-Checklist) · 🇰🇷 [ko](cs‐Release-Checklist) · 🇮🇳 [mr](cs‐Release-Checklist) · 🇲🇾 [ms](cs‐Release-Checklist) · 🇳🇱 [nl](cs‐Release-Checklist) · 🇳🇴 [no](cs‐Release-Checklist) · 🇵🇭 [phi](cs‐Release-Checklist) · 🇵🇱 [pl](cs‐Release-Checklist) · 🇵🇹 [pt](cs‐Release-Checklist) · 🇧🇷 [pt-BR](cs‐Release-Checklist) · 🇷🇴 [ro](cs‐Release-Checklist) · 🇷🇺 [ru](cs‐Release-Checklist) · 🇸🇰 [sk](cs‐Release-Checklist) · 🇸🇪 [sv](cs‐Release-Checklist) · 🇰🇪 [sw](cs‐Release-Checklist) · 🇮🇳 [ta](cs‐Release-Checklist) · 🇮🇳 [te](cs‐Release-Checklist) · 🇹🇭 [th](cs‐Release-Checklist) · 🇹🇷 [tr](cs‐Release-Checklist) · 🇺🇦 [uk-UA](cs‐Release-Checklist) · 🇵🇰 [ur](cs‐Release-Checklist) · 🇻🇳 [vi](cs‐Release-Checklist) · 🇨🇳 [zh-CN](cs‐Release-Checklist)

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
