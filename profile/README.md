# 404Found

A multi-brand restaurant & retail platform — built as a full-stack portfolio project showcasing a real-world, multi-service production architecture.

> **Note:** This is a sanitized portfolio version of a commercial project. All branding, contact details, media, and credentials have been replaced with fictional placeholders. No real business data is included.

---

## What this is

A single shared backend powers four independent customer-facing storefronts plus an internal admin panel — six services in total, each independently built, containerized, and deployable.

```
                          ┌──────────────────────────────┐
                          │        404found-net           │
                          │   (Docker bridge network)     │
                          │                                │
  company-page  ──────────┤  Landing page (brand hub)      │
  restaurant-frontend ─────┤  Reservations + takeaway       │
  market-frontend  ────────┤  Grocery store showcase        │
  milktea-frontend  ───────┤  Bubble tea & sushi bowls       │
  admin-frontend  ─────────┤  Staff dashboard (internal)    │
  backend  ─────────────────┤  Shared REST API + Postgres    │
                          │                                │
                          └──────────────────────────────┘
```

All frontends are independent Next.js apps that talk to one shared Express/Prisma backend through a server-side proxy. Each service has its own Dockerfile, docker-compose setup, and CI/CD pipeline.

---

## Repositories

| Repo | Description |
|------|-------------|
| [404found-backend](https://github.com/restaurant-manage-system/404found-backend) | Shared REST API — Express, TypeScript, Prisma, PostgreSQL. Auth, reservations, takeaway orders, product catalog, announcements, feedback. |
| [404found-company-page](https://github.com/restaurant-manage-system/404found-company-page) | Brand landing page linking to all three storefronts. |
| [404found-restaurant-frontend](https://github.com/restaurant-manage-system/404found-restaurant-frontend) | Table reservations + takeaway ordering for the restaurant brand. |
| [404found-market-frontend](https://github.com/restaurant-manage-system/404found-market-frontend) | Product showcase for the grocery store brand. |
| [404found-milktea-frontend](https://github.com/restaurant-manage-system/404found-milktea-frontend) | Menu, locations, and ordering info for the milk tea brand. |
| [404found-admin-frontend](https://github.com/restaurant-manage-system/404found-admin-frontend) | Internal staff dashboard — reservations, orders, product/announcement management, role-based access. |

---

## Tech stack

- **Frontend:** Next.js (Pages Router), TypeScript, CSS Modules, i18n (Finnish/English)
- **Backend:** Express, TypeScript, Prisma ORM, PostgreSQL
- **Infra:** Docker, Docker Compose, Nginx reverse proxy, GitHub Actions
- **Integrations:** JWT auth, OTP email flows, image CDN, thermal printer API, Google Maps

---

## Architecture highlights

- Independently deployable services sharing one Docker network and one backend API
- Server-side API proxying so backend credentials never reach the browser
- Role-based admin access (`boss` / `restaurant`) with JWT auth
- Per-service Nginx subdomain/path-based routing with HTTPS
- CI/CD pipelines per service (build → test → deploy)
