# CineBook System Architecture

## 1. Overview
CineBook is a full-stack movie and live-event ticket-booking platform designed with a modular monorepo workspace (`client/` and `server/`), backed by PostgreSQL + Prisma ORM and real-time Socket.IO synchronization.

## 2. Technology Stack
- **Frontend:** React 18, Vite, Tailwind CSS, React Router v6, TanStack React Query, Axios, Lucide Icons
- **Backend:** Node.js, Express.js, Socket.IO, JWT, bcryptjs, Zod, Helmet, express-rate-limit, PDFKit, QRCode, Nodemailer, Multer
- **Database:** PostgreSQL with Prisma ORM (Serializable transactions for seat locking & booking)
- **Payments:** Razorpay Test Mode adapter + deterministic local Mock Payment adapter
- **Testing:** Vitest + React Testing Library (frontend), Jest + Supertest (backend), Playwright (E2E)

## 3. High-Level Component Diagram
```
[React SPA (Vite)] <--- HTTPS REST (/api/v1) ---> [Express API + RBAC + Zod]
        ^                                                    |
        |--- WebSocket (Socket.IO: show:<id>, user:<id>) ----|
                                                             v
                                              [Prisma ORM + PostgreSQL]
                                              (SERIALIZABLE TX + Locks)
                                                             |
                              +------------------------------+------------------------------+
                              v                              v                              v
                     [Razorpay / Mock]            [QRCode + PDFKit]           [Nodemailer / Cloudinary]
```

## 4. Concurrency & Double-Booking Prevention
1. **Temporary Seat Lock:** When a user selects seats in `show:<id>`, `POST /api/v1/shows/:id/lock-seats` runs inside a PostgreSQL transaction checking `ShowSeat` status (`AVAILABLE`, `LOCKED`, `BOOKED`) and `lockExpiresAt`.
2. **Socket.IO Broadcast:** Successful locks/unlocks broadcast `seat_status_updated` to all clients in `show:<id>`.
3. **Atomic Booking Confirmation:** `POST /api/v1/bookings` executes in `Prisma.TransactionIsolationLevel.Serializable` verifying every `ShowSeat` is either `AVAILABLE` or `LOCKED` by the requesting user and not expired.
4. **Background Expiry Worker:** Periodically releases expired locks (`LOCKED` where `lockExpiresAt < now()`) and emits updates to connected rooms.
5. **Payment Idempotency:** Payment verification checks existing confirmed payment records and Razorpay order/payment IDs to prevent duplicate charges or double confirmations.

## 5. Role-Based Access Control (RBAC)
- `USER`: Discovery, seat locking, movie & event bookings, payments, cancellations, reviews, wishlist, profile
- `THEATRE_MANAGER`: Scoped via `TheatreManager` assignment to specific theatres only; manages screens, seats, shows, pricing, occupancy reports, and QR verification
- `ADMIN`: Platform-wide analytics, movie/genre/city/theatre/event/coupon/banner CRUD, user management, review moderation, and audit logs
