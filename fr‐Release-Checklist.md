> **🇫🇷 Français** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Français)

🌐 **Languages:** 🇺🇸 [English](fr‐Release-Checklist) · 🇸🇦 [ar](fr‐Release-Checklist) · 🇧🇬 [bg](fr‐Release-Checklist) · 🇧🇩 [bn](fr‐Release-Checklist) · 🇨🇿 [cs](fr‐Release-Checklist) · 🇩🇰 [da](fr‐Release-Checklist) · 🇩🇪 [de](fr‐Release-Checklist) · 🇪🇸 [es](fr‐Release-Checklist) · 🇮🇷 [fa](fr‐Release-Checklist) · 🇫🇮 [fi](fr‐Release-Checklist) · 🇫🇷 [fr](fr‐Release-Checklist) · 🇮🇳 [gu](fr‐Release-Checklist) · 🇮🇱 [he](fr‐Release-Checklist) · 🇮🇳 [hi](fr‐Release-Checklist) · 🇭🇺 [hu](fr‐Release-Checklist) · 🇮🇩 [id](fr‐Release-Checklist) · 🇮🇹 [it](fr‐Release-Checklist) · 🇯🇵 [ja](fr‐Release-Checklist) · 🇰🇷 [ko](fr‐Release-Checklist) · 🇮🇳 [mr](fr‐Release-Checklist) · 🇲🇾 [ms](fr‐Release-Checklist) · 🇳🇱 [nl](fr‐Release-Checklist) · 🇳🇴 [no](fr‐Release-Checklist) · 🇵🇭 [phi](fr‐Release-Checklist) · 🇵🇱 [pl](fr‐Release-Checklist) · 🇵🇹 [pt](fr‐Release-Checklist) · 🇧🇷 [pt-BR](fr‐Release-Checklist) · 🇷🇴 [ro](fr‐Release-Checklist) · 🇷🇺 [ru](fr‐Release-Checklist) · 🇸🇰 [sk](fr‐Release-Checklist) · 🇸🇪 [sv](fr‐Release-Checklist) · 🇰🇪 [sw](fr‐Release-Checklist) · 🇮🇳 [ta](fr‐Release-Checklist) · 🇮🇳 [te](fr‐Release-Checklist) · 🇹🇭 [th](fr‐Release-Checklist) · 🇹🇷 [tr](fr‐Release-Checklist) · 🇺🇦 [uk-UA](fr‐Release-Checklist) · 🇵🇰 [ur](fr‐Release-Checklist) · 🇻🇳 [vi](fr‐Release-Checklist) · 🇨🇳 [zh-CN](fr‐Release-Checklist)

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
