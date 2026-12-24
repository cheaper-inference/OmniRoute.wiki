> **🇮🇩 Bahasa Indonesia** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Bahasa Indonesia)

🌐 **Languages:** 🇺🇸 [English](id‐Release-Checklist) · 🇸🇦 [ar](id‐Release-Checklist) · 🇧🇬 [bg](id‐Release-Checklist) · 🇧🇩 [bn](id‐Release-Checklist) · 🇨🇿 [cs](id‐Release-Checklist) · 🇩🇰 [da](id‐Release-Checklist) · 🇩🇪 [de](id‐Release-Checklist) · 🇪🇸 [es](id‐Release-Checklist) · 🇮🇷 [fa](id‐Release-Checklist) · 🇫🇮 [fi](id‐Release-Checklist) · 🇫🇷 [fr](id‐Release-Checklist) · 🇮🇳 [gu](id‐Release-Checklist) · 🇮🇱 [he](id‐Release-Checklist) · 🇮🇳 [hi](id‐Release-Checklist) · 🇭🇺 [hu](id‐Release-Checklist) · 🇮🇩 [id](id‐Release-Checklist) · 🇮🇹 [it](id‐Release-Checklist) · 🇯🇵 [ja](id‐Release-Checklist) · 🇰🇷 [ko](id‐Release-Checklist) · 🇮🇳 [mr](id‐Release-Checklist) · 🇲🇾 [ms](id‐Release-Checklist) · 🇳🇱 [nl](id‐Release-Checklist) · 🇳🇴 [no](id‐Release-Checklist) · 🇵🇭 [phi](id‐Release-Checklist) · 🇵🇱 [pl](id‐Release-Checklist) · 🇵🇹 [pt](id‐Release-Checklist) · 🇧🇷 [pt-BR](id‐Release-Checklist) · 🇷🇴 [ro](id‐Release-Checklist) · 🇷🇺 [ru](id‐Release-Checklist) · 🇸🇰 [sk](id‐Release-Checklist) · 🇸🇪 [sv](id‐Release-Checklist) · 🇰🇪 [sw](id‐Release-Checklist) · 🇮🇳 [ta](id‐Release-Checklist) · 🇮🇳 [te](id‐Release-Checklist) · 🇹🇭 [th](id‐Release-Checklist) · 🇹🇷 [tr](id‐Release-Checklist) · 🇺🇦 [uk-UA](id‐Release-Checklist) · 🇵🇰 [ur](id‐Release-Checklist) · 🇻🇳 [vi](id‐Release-Checklist) · 🇨🇳 [zh-CN](id‐Release-Checklist)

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
