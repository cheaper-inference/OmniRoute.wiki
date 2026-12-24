> **🇧🇷 Português (Brasil)** | [🇺🇸 English](Release-Checklist) | [Language Hub](Languages)

# Release Checklist (Português (Brasil))

🌐 **Languages:** 🇺🇸 [English](pt-BR‐Release-Checklist) · 🇸🇦 [ar](pt-BR‐Release-Checklist) · 🇧🇬 [bg](pt-BR‐Release-Checklist) · 🇧🇩 [bn](pt-BR‐Release-Checklist) · 🇨🇿 [cs](pt-BR‐Release-Checklist) · 🇩🇰 [da](pt-BR‐Release-Checklist) · 🇩🇪 [de](pt-BR‐Release-Checklist) · 🇪🇸 [es](pt-BR‐Release-Checklist) · 🇮🇷 [fa](pt-BR‐Release-Checklist) · 🇫🇮 [fi](pt-BR‐Release-Checklist) · 🇫🇷 [fr](pt-BR‐Release-Checklist) · 🇮🇳 [gu](pt-BR‐Release-Checklist) · 🇮🇱 [he](pt-BR‐Release-Checklist) · 🇮🇳 [hi](pt-BR‐Release-Checklist) · 🇭🇺 [hu](pt-BR‐Release-Checklist) · 🇮🇩 [id](pt-BR‐Release-Checklist) · 🇮🇹 [it](pt-BR‐Release-Checklist) · 🇯🇵 [ja](pt-BR‐Release-Checklist) · 🇰🇷 [ko](pt-BR‐Release-Checklist) · 🇮🇳 [mr](pt-BR‐Release-Checklist) · 🇲🇾 [ms](pt-BR‐Release-Checklist) · 🇳🇱 [nl](pt-BR‐Release-Checklist) · 🇳🇴 [no](pt-BR‐Release-Checklist) · 🇵🇭 [phi](pt-BR‐Release-Checklist) · 🇵🇱 [pl](pt-BR‐Release-Checklist) · 🇵🇹 [pt](pt-BR‐Release-Checklist) · 🇧🇷 [pt-BR](pt-BR‐Release-Checklist) · 🇷🇴 [ro](pt-BR‐Release-Checklist) · 🇷🇺 [ru](pt-BR‐Release-Checklist) · 🇸🇰 [sk](pt-BR‐Release-Checklist) · 🇸🇪 [sv](pt-BR‐Release-Checklist) · 🇰🇪 [sw](pt-BR‐Release-Checklist) · 🇮🇳 [ta](pt-BR‐Release-Checklist) · 🇮🇳 [te](pt-BR‐Release-Checklist) · 🇹🇭 [th](pt-BR‐Release-Checklist) · 🇹🇷 [tr](pt-BR‐Release-Checklist) · 🇺🇦 [uk-UA](pt-BR‐Release-Checklist) · 🇵🇰 [ur](pt-BR‐Release-Checklist) · 🇻🇳 [vi](pt-BR‐Release-Checklist) · 🇨🇳 [zh-CN](pt-BR‐Release-Checklist)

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
