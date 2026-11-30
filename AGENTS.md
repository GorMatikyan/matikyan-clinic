# AGENTS.md

Instructions for AI collaborators and developers working in `matikyan-clinic`, the public website of Matikyan Dental Clinic (https://matikyan.am).

## Read first

1. [CLAUDE.md](CLAUDE.md): architecture, commands, the places a route must be kept in sync, i18n.
2. The business side lives in the workspace, not here: [business-workspace/projects/matikyan](https://github.com/GorMatikyan/business-workspace/tree/main/projects/matikyan) has the context, decisions, open questions, tasks, SEO history and status. Check its `tasks.md` and `seo/README.md` before changing SEO, routes or content.
3. Servers, deploy and operations: [`infra/OPERATIONS.md`](https://github.com/GorMatikyan/matikyan-website-service/blob/main/infra/OPERATIONS.md) in `matikyan-website-service` (this site has no deploy mechanism of its own).

## Rules that matter here

- **Production and accounts need Gor's approval.** Read-only checks are fine. Do not deploy, change Google/Yandex/analytics accounts or edit production data without it.
- **Shipping:** push to `main`, then Deploy to Stage/Production from the admin panel (`matikyan-admin.am/deploy`); the confirmation is a browser popup a person must click. Backend/admin changes ship from `matikyan-website-service` instead.
- **Approved constraints:** pages, images and the colour palette are approved; copy and UI/UX are open to improvement.
- **Search engines must be able to render pages.** Blog content is fetched at runtime from `matikyan-admin.am/api/public/...`; the admin host's `robots.txt` must keep allowing `/api/public/` and `/cms-media/`, otherwise blog posts drop out of Google and Yandex.
- **Adding a route** means updating `routeChildren`, `STATIC_ROUTES` in `scripts/export-seo-files.mjs`, the `.htaccess` whitelist, and (ideally) a `page_seo` row; see CLAUDE.md. The backend's sitemap builder keeps its own copy of `STATIC_ROUTES`: keep it in sync.
- **Never commit credentials, tokens or private keys.** `.env` files stay out of the repository.
- The clinic CRM (`medical-management-service`) is a different project; never call into it.
