# 404Found Restaurant Platform

A sanitized portfolio version of selected repositories from a production restaurant platform used for reservations, takeaway workflows, content management, and internal restaurant operations.

The public repositories preserve representative application structure, business workflows, and deployment patterns while removing or replacing business-identifying information, customer data, credentials, media, and production-specific configuration.

> This organisation is intended for portfolio review and technical discussion. It is not a byte-for-byte copy of the live production environment.

---

## Relationship to the production system

This GitHub organisation is based on selected work from a live commercial restaurant project.

- No real customer, reservation, order, or staff data is included.
- Secrets, credentials, private keys, and production environment files are not included.
- Business names, contact details, branding, images, domains, and account information have been removed or replaced.
- Some integrations, configuration values, deployment details, and operational documentation have been simplified or sanitized.
- The repositories are provided as representative portfolio code rather than a complete production backup.

---

## Platform overview

The platform is organised as six services:

- four customer-facing Next.js applications
- one internal administrator application
- one shared Express and Prisma backend

```text
                          ┌──────────────────────────────┐
                          │        404found-net          │
                          │    Docker bridge network     │
                          │                              │
  company-page ───────────┤  Landing page / service hub  │
  restaurant-frontend ────┤  Reservations and takeaway   │
  market-frontend ────────┤  Product showcase            │
  milktea-frontend ───────┤  Menu and location content   │
  admin-frontend ─────────┤  Internal staff application  │
  backend ────────────────┤  Shared REST API + Postgres  │
                          │                              │
                          └──────────────────────────────┘
```

The frontend applications communicate with a shared Express and Prisma backend. The services are separated into individual repositories and include their own application and container configuration.

---

## Repositories

| Repository | Description |
|---|---|
| [404found-backend](https://github.com/restaurant-manage-system/404found-backend) | Shared REST API built with Express, TypeScript, Prisma, and PostgreSQL. Includes authentication, reservations, takeaway orders, product content, announcements, feedback, and administrator workflows. |
| [404found-company-page](https://github.com/restaurant-manage-system/404found-company-page) | Landing page connecting the customer-facing services. |
| [404found-restaurant-frontend](https://github.com/restaurant-manage-system/404found-restaurant-frontend) | Customer application for table reservations, restaurant content, and takeaway workflows. |
| [404found-market-frontend](https://github.com/restaurant-manage-system/404found-market-frontend) | Customer-facing product and store-content application. |
| [404found-milktea-frontend](https://github.com/restaurant-manage-system/404found-milktea-frontend) | Customer-facing menu, location, and product-content application. |
| [404found-admin-frontend](https://github.com/restaurant-manage-system/404found-admin-frontend) | Internal application for managing reservations, orders, products, announcements, feedback, notifications, and role-based access. |
| [docs](https://github.com/restaurant-manage-system/docs) | Sanitized technical, deployment, usage, and operations documentation for the public portfolio version. |

---

## Technology overview

### Frontend

- Next.js
- React
- TypeScript
- CSS Modules
- Finnish and English content support

### Backend and data

- Node.js
- Express
- TypeScript
- Prisma ORM
- PostgreSQL
- REST APIs
- Swagger / OpenAPI

### Tools and delivery

- Git
- Docker
- Docker Compose
- Nginx
- GitHub Actions

### Selected integrations

- JWT-based administrator authentication
- OTP email workflows
- email notifications
- image hosting and delivery
- printer-related workflows
- Google Maps

Some integration details and production-specific configuration are intentionally excluded or replaced in the public repositories.

---

## Representative architecture and workflow features

- Separate customer-facing and administrator applications sharing one backend API
- Independent application repositories and container configurations
- Server-side proxying between frontend applications and the backend
- Role-based administrator access
- Reservation availability and capacity-related business rules
- Takeaway ordering and product-management workflows
- Finnish and English content support
- Nginx routing and HTTPS deployment patterns
- Database migrations and seed-data support
- API documentation with Swagger / OpenAPI
- Selected GitHub Actions workflow examples

---

## Production context

The original live platform supports day-to-day restaurant operations, including reservations, takeaway content, announcements, customer communication, and administrator workflows.

The reservation system processed more than 2,000 non-cancelled reservations by August 2026.

Live customer-facing site:

[https://okiniiri.fi/restaurant/en](https://okiniiri.fi/restaurant/en)

---

## Portfolio note

These repositories are intended to demonstrate representative project structure, business workflows, integration patterns, troubleshooting context, and deployment-related experience.

They should not be interpreted as:

- a complete copy of the production infrastructure
- a complete production data export
- a record of every historical implementation or configuration
- a claim that every component was designed or implemented independently by one person
