# Lovable to GitHub to Hostinger Deployment Kit

Interactive diagnostic tool, GitHub Actions workflow generator, Apache `.htaccess` builder, and safe handoff checklist for deploying Lovable (Vite + React + TypeScript) repositories from GitHub onto Hostinger Shared, Business, Cloud, or VPS hosting.

Built by **Rizqi Aulia Widianto** (Design Engineer).

## Live Tool

Open the interactive kit here:
https://rizqiauliawidianto.github.io/lovable-hostinger-deploy-kit/

## Why Raw Lovable GitHub Exports Fail on Hostinger

1. **Source files instead of compiled output:** Lovable syncs raw TypeScript/React source files (`index.html` referencing `/src/main.tsx`) to GitHub. Standard Hostinger Apache/LiteSpeed hosting cannot run Vite or compile `.tsx` files directly inside `public_html/`, resulting in a blank white page or JavaScript console errors.
2. **Missing SPA routing fallback:** Once compiled into `dist/`, refreshing a deep link (such as `/pricing` or `/dashboard`) returns a `404 Not Found` unless `public/.htaccess` includes an Apache `mod_rewrite` fallback to `/index.html`.
3. **Missing build-time environment keys:** `VITE_*` variables (such as `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`) must be injected during `npm run build` inside GitHub Actions rather than added manually to Hostinger later.

## Included in This Repository

- `index.html`: Self-contained interactive deployment kit featuring:
  - Plain-English root-cause comparison (`GitHub src/` vs `Hostinger dist/`).
  - Live `.github/workflows/deploy-hostinger.yml` generator for Hostinger FTPS (Shared/Business) and SSH/Rsync (Cloud/VPS).
  - Live `public/.htaccess` generator with React Router SPA fallback and static asset cache headers.
  - Copyable GitHub Secrets mapping guide (`Hostinger hPanel -> FTP Accounts / SSH Access`).
  - Interactive 3-step handoff readiness checklist for safe collaborator deployment.

## Zero-Exposure Credential Standard

Never share main account passwords in public forums or chat threads. Use a domain-scoped FTP account in Hostinger hPanel (or hPanel Account Sharing) together with repository GitHub Actions Secrets so every push to `main` builds `dist/` cleanly and syncs automatically to `public_html/`.
