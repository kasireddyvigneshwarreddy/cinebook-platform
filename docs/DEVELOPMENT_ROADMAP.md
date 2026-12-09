# CineBook Development Roadmap

## Milestones & Target PR Plan (100+ PRs, 150+ Commits)

### Phase 1: Repository & Foundation (PRs 1–6)
- PR 1: Repository structure, npm workspaces, `.gitignore`, `.env.example`, `.editorconfig`
- PR 2: Architecture documentation, roadmap, and GitHub progress trackers
- PR 3: GitHub Actions CI pipeline for lint, test, and build
- PR 4: Backend Express server bootstrap, config, and health endpoints
- PR 5: Frontend Vite + React + Tailwind CSS cinematic design theme setup
- PR 6: PostgreSQL local dev runner and Prisma client initialization

### Phase 2: Database Schema, Migrations & Seed Data (PRs 7–14)
- PR 7: Users, roles, wishlist, notification preferences, and reset tokens schema
- PR 8: Movies, genres, cast, and reviews schema
- PR 9: Cities, theatres, screens, seats, and theatre manager schema
- PR 10: Shows and `ShowSeat` concurrency schema
- PR 11: Bookings, booking seats, payments, refunds, and coupons schema
- PR 12: Events, categories, ticket tiers, notifications, banners, and audit logs schema
- PR 13: Initial Prisma migration generation
- PR 14: Rich Indian cities seed data (Hyderabad, Vijayawada, Guntur, Bengaluru, Chennai, Mumbai)

### Phase 3: Backend Security & Auth (PRs 15–22)
- PR 15–22: Error handling, security headers/CORS/rate-limiting, Zod validation, JWT auth, password reset, RBAC middleware, user profile/wishlist/recently-viewed, referral engine

### Phase 4: Core Domain APIs (PRs 23–37)
- PR 23–37: Cities, movies discovery, movie details & recommendations, search suggestions, reviews, theatres & screens, shows, seat locking, Socket.IO real-time sync, lock expiry worker, coupons & GST pricing, transactional bookings, cancellations/refunds, events & event bookings

### Phase 5: Integrations (PRs 38–45)
- PR 38–45: Razorpay + mock adapter, payment verification, webhooks & transactions, QR signing & verification, PDF ticket generation, real-time & email notifications, Cloudinary/local uploads, promotional banners

### Phase 6: Admin & Theatre Manager APIs (PRs 46–52)
- PR 46–52: Admin analytics, catalog CRUD, user & booking management, review moderation & audit logs, manager theatre/screens, manager shows/reports, manager QR scanner verification

### Phase 7–9: Frontend Application & Portals (PRs 53–86)
- PR 53–60: Design system, UI primitives, Axios/React Query, Auth/Location/Socket contexts, navbar, city selector modal, layout/footer, routing guards
- PR 61–77: Home hero & rails, movie discovery, movie details, reviews, showtimes, theatre directory, interactive seat grid & real-time sync, checkout & coupons, payment states, digital QR/PDF ticket, events discovery & checkout, auth flows, user account/history/wishlist/notifications/referrals
- PR 78–86: Admin portal (dashboard, movies, cities/theatres, shows/events, users/bookings/coupons, reviews/audit) & Theatre Manager portal (dashboard, screens/seats/shows, bookings/QR scanner)

### Phase 10: Testing, Hardening, Deployment & Docs (PRs 87–106)
- PR 87–97: Jest/Supertest backend & concurrency suites, Vitest + RTL frontend suites, Playwright E2E suites
- PR 98–106: Code splitting & performance, accessibility, security audit, Vercel/Render/Docker configs, CI/CD, API docs, Deployment guide, README, final tracker sync
