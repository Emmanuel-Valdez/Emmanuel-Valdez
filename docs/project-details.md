# Emmanuel Valdez - Software Engineer .NET Portfolio

Personal developer portfolio for Emmanuel Valdez, a Software Engineer .NET who builds, deploys, and operates real applications.

## Live Site

```text
https://evaldez.ar
```

## Positioning

Software Engineer .NET who can take a web application from local development to a real Linux VPS deployment. Built, deployed, and operates VaultShop as the primary case study. Backend is the depth, not the whole identity.

Primary focus areas:

- Software engineering with .NET, C#, ASP.NET Core, and PostgreSQL.
- E-commerce systems, business logic, roles, payments, and operational workflows.
- Deployment with Docker Compose, Nginx HTTPS, Ubuntu VPS, and MinIO object storage.
- Database backup/restore, uptime monitoring, and production-style operations.

## Featured Project: VaultShop

```text
https://vaultshop.evaldez.ar
```

VaultShop is a self-hosted ASP.NET Core 10 MVC e-commerce application deployed on an Ubuntu VPS with PostgreSQL 16, Docker Compose, MinIO object storage, Stripe + Mercado Pago + Bank Transfer (signed webhooks, server-side verification, reconciliation), ASP.NET Core Identity + Google OAuth, localization ES/EN, QuestPDF order summaries, and Nginx HTTPS. Second tenant UkiyoStudio runs isolated on the same codebase (separate DB/bucket/credentials).

VaultShop is presented as a portfolio case study with demo data and protected admin areas; it is not marketed as a production business platform.

### What it proves

- Built and deployed a realistic e-commerce application end to end (901 tests, `dotnet test` green).
- Implemented Identity roles + Google OAuth, multi-provider payments (Stripe + Mercado Pago + transfer) with verification/refunds, PostgreSQL/Npgsql, and MinIO storage.
- Validated backup/restore for PostgreSQL (`pg_dump -Fc`) and MinIO (`mc mirror`) with freshness/disk checks and cron per store.
- Health endpoints `/health/live` + `/health/ready` (DB + storage) and uptime/TLS monitoring.
- Configurable theme/branding system with server-side validation.
- Server-side admin order guards (defense in depth), rate limiting + lockout, branded 404/500.
- Stock with cart/checkout guards + atomic decrement, branch pickup cascade (province→locality→branch), order notifications + admin hub.
- Dynamic PWA manifest endpoint; pagination `PagedList<T>` 12/page; SEO canonical/hreflang.
- CI pipeline via GitHub Actions (restore, build, test — 901 tests).

### Stack

- ASP.NET Core 10 MVC · EF Core 10 + Npgsql 10 (PostgreSQL 16)
- ASP.NET Core Identity roles + Google OAuth · Rate limiting + lockout · Health checks
- Stripe Checkout + Mercado Pago Checkout Pro + Bank Transfer (signed webhooks, reconciliation, refunds)
- QuestPDF (order summary PDF, community license) · Resend email (Fake/Unconfigured)
- MinIO / S3-compatible object storage (per-store bucket isolation)
- Docker Compose (platform + per-store) + Nginx HTTPS reverse proxy
- Ubuntu 24.04 VPS (Oracle Cloud, shared platform)
- GitHub Actions CI

## Supporting Projects (client work)

**Pastelería Ivanna** — `https://pasteleriaivanna.evaldez.ar` (`https://github.com/Emmanuel-Valdez/Pasteleria_Ivanna`, local `D:\Programacion\repos\Tortas`): single-page Astro 4 + Content Collections (19 cakes in `src/content/cakes/*.md`), `astro:assets` WebP responsive, branded palette (`cream/cocoa/rose/gold/whatsapp`), `<dialog>` lightbox, `src/data/site.ts` `whatsappHref()` for `wa.me` CTAs. No backend. Deploy via GHCR multi-arch image `ghcr.io/emmanuel-valdez/pasteleria_ivanna:latest` on `127.0.0.1:8082` (`Dockerfile`+`nginx.conf`), CI `docker-build.yml` (build + Tailscale deploy).

**Tarjeta Cumple — juli30** — `https://juli30.evaldez.ar` (`https://github.com/Emmanuel-Valdez/tarjetacumple`, local `D:\Programacion\repos\tarjeta_cumple`): private event invitation “fiesta en el cine” — RSVP, collaborative playlist, Oscar-style contest. Astro 7 SSR (`@astrojs/node`), SQLite + Drizzle (better-sqlite3 WAL), sharp WebP, Tailwind 4. Contest is a 3-state machine `idle→open→closed` (open freezes `awards.ts`, close freezes winners, reset requires typing `reiniciar`), `visitor_id` cookie, `/votar` + `/admin` (roles: `juli`). Deployed on VPS `/opt/juli30/app` Docker volume `juli30_data`, build on VPS via Tailscale, Nginx → `127.0.0.1:3000`.

## Portfolio Tech Stack

- Astro 4
- Tailwind CSS
- TypeScript
- Dockerized static Astro build

## Local Development

```sh
npm install
npm run dev
```

Build production:

```sh
npm run build
```

## Deployment

Primary deployment target: Dockerized static Astro build on Ubuntu VPS behind Nginx HTTPS -> `https://evaldez.ar`

```sh
npm run build
```

Manual deploy runs from GitHub Actions (`workflow_dispatch`) through Tailscale OAuth and SSH to `/opt/evaldez-portfolio`:

```sh
git pull --ff-only
docker compose build
docker compose up -d
```

Runtime: Nginx container serving `dist/` generated during Docker build.

## Repository Notes

- Do not commit local assistant context files.
- Keep generated build output out of Git.
- Keep secrets out of the repository.
- Spanish and English public UI copy should stay synchronized.

## License

This repository is public for portfolio review. All personal content, CV files, images, screenshots, and written copy are not licensed for reuse.
