> **🇩🇪 Deutsch** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Deutsch)

🌐 **Languages:** 🇺🇸 [English](de‐Release-Checklist) · 🇸🇦 [ar](de‐Release-Checklist) · 🇧🇬 [bg](de‐Release-Checklist) · 🇧🇩 [bn](de‐Release-Checklist) · 🇨🇿 [cs](de‐Release-Checklist) · 🇩🇰 [da](de‐Release-Checklist) · 🇩🇪 [de](de‐Release-Checklist) · 🇪🇸 [es](de‐Release-Checklist) · 🇮🇷 [fa](de‐Release-Checklist) · 🇫🇮 [fi](de‐Release-Checklist) · 🇫🇷 [fr](de‐Release-Checklist) · 🇮🇳 [gu](de‐Release-Checklist) · 🇮🇱 [he](de‐Release-Checklist) · 🇮🇳 [hi](de‐Release-Checklist) · 🇭🇺 [hu](de‐Release-Checklist) · 🇮🇩 [id](de‐Release-Checklist) · 🇮🇹 [it](de‐Release-Checklist) · 🇯🇵 [ja](de‐Release-Checklist) · 🇰🇷 [ko](de‐Release-Checklist) · 🇮🇳 [mr](de‐Release-Checklist) · 🇲🇾 [ms](de‐Release-Checklist) · 🇳🇱 [nl](de‐Release-Checklist) · 🇳🇴 [no](de‐Release-Checklist) · 🇵🇭 [phi](de‐Release-Checklist) · 🇵🇱 [pl](de‐Release-Checklist) · 🇵🇹 [pt](de‐Release-Checklist) · 🇧🇷 [pt-BR](de‐Release-Checklist) · 🇷🇴 [ro](de‐Release-Checklist) · 🇷🇺 [ru](de‐Release-Checklist) · 🇸🇰 [sk](de‐Release-Checklist) · 🇸🇪 [sv](de‐Release-Checklist) · 🇰🇪 [sw](de‐Release-Checklist) · 🇮🇳 [ta](de‐Release-Checklist) · 🇮🇳 [te](de‐Release-Checklist) · 🇹🇭 [th](de‐Release-Checklist) · 🇹🇷 [tr](de‐Release-Checklist) · 🇺🇦 [uk-UA](de‐Release-Checklist) · 🇵🇰 [ur](de‐Release-Checklist) · 🇻🇳 [vi](de‐Release-Checklist) · 🇨🇳 [zh-CN](de‐Release-Checklist)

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
