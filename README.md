# Hostezy — Institutional Hostel & Mess Management System

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Stack](https://img.shields.io/badge/stack-MERN-blue.svg)]()
[![React](https://img.shields.io/badge/frontend-React%2019%20%2B%20Vite%207-61dafb.svg)]()
[![Node](https://img.shields.io/badge/backend-Node.js%20%2B%20Express%205-green.svg)]()
[![Database](https://img.shields.io/badge/database-MongoDB%20%2F%20Mongoose%209-brightgreen.svg)]()
[![License](https://img.shields.io/badge/license-Academic-orange.svg)]()

Hostezy is an institutional-grade, multi-tenant, role-based web application engineered to streamline collegiate hostel operations, accommodation workflows, dining mess subscriptions, digital payment processing, and executive analytical reporting.

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Core Functional Modules](#core-functional-modules)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Installation & Local Setup Guide](#installation--local-setup-guide)
  - [Prerequisites](#1-prerequisites)
  - [Clone Repository](#2-clone-repository)
  - [Backend Setup](#3-backend-setup)
  - [Frontend Setup](#4-frontend-setup)
  - [Database Seeding (Optional)](#5-database-seeding-optional)
- [Environment Variables Reference](#environment-variables-reference)
  - [Backend (`backend/.env`)](#backend-configuration-backendenv)
  - [Frontend (`frontend/.env`)](#frontend-configuration-frontendenv)
- [API Architecture & Endpoints](#api-architecture--endpoints)
- [Real-Time WebSocket Engine](#real-time-websocket-engine)
- [Payment Gateway Flow (Razorpay)](#payment-gateway-flow-razorpay)
- [Automated Semester Renewal Lifecycle](#automated-semester-renewal-lifecycle)
- [Testing & Quality Verification](#testing--quality-verification)
- [Team Ownership & Contributors](#team-ownership--contributors)

---

## Overview

Modern university hostels grapple with disjointed paper processes for room allotments, untracked maintenance complaints, manual meal ticketing, and offline cash reconciliations. **Hostezy** unifies campus life operations into a single digital platform featuring:

- **End-to-End Accommodation Management:** Physical room and block hierarchy builder, gender compatibility filters, and student room requests with automated bed allocation.
- **Maintenance & Complaint Ticketing:** Student issue logging with urgency categorization, photo notes, warden assignment, and resolution audit trails.
- **Dining Mess Ecosystem:** 7-day 4-meal (breakfast, lunch, snacks, dinner) menu scheduler, weekly/monthly meal plan subscriptions, and cancellation/refund workflows.
- **Fintech & Payment Gateway:** Seamless Razorpay integration for room dues, semester fees, and meal subscriptions with server-side HMAC SHA-256 signature verification.
- **Real-Time Notification Hub:** Socket.IO bidirectional event pipeline delivering targeted push alerts and broadcast campus announcements.
- **Executive Analytics:** High-performance MongoDB aggregation pipelines driving interactive Recharts dashboards for occupancy, revenue, and resolution KPIs.

---

## System Architecture

```text
+-------------------------------------------------------------------------+
|                              FRONTEND                                   |
|                      (React 19 + MUI v7 + Vite 7)                       |
|                                                                         |
|  +----------------+  +-----------------+  +--------------------------+  |
|  |  Public Pages  |  | Protected Views |  | Realtime Notification UI |  |
|  | Landing/Login/ |  | Student, Warden |  | In-app toasts, badge     |  |
|  | ResetPassword  |  | Admin, Mess     |  | counters, Socket listener|  |
|  +----------------+  +-----------------+  +--------------------------+  |
+------------------------------------+------------------------------------+
                                     |
               REST APIs (Axios)     |     WebSockets (Socket.IO Client)
           Authorization: Bearer JWT |     Auto-reconnect / User Room Join
                                     v
+------------------------------------+------------------------------------+
|                               BACKEND                                   |
|                     (Node.js / Express 5 / ESM)                         |
|                                                                         |
|  +-------------------------------------------------------------------+  |
|  | Global Middlewares: CORS, express.json(), cookieParser(),         |  |
|  | protect (JWT verification), authorizeRoles (RBAC authorization)   |  |
|  +-------------------------------------------------------------------+  |
|                                    |                                    |
|   +-------------------+  +---------+---------+  +-------------------+   |
|   | Domain Controllers|  |  Domain Services  |  | Realtime Emitter  |   |
|   | Auth, User, Room, |  | Academic Policy,  |  | Socket.IO Server  |   |
|   | Mess, Payment,    |  | Room Renewal,     |  | io.to(userId)     |   |
|   | Report, Vacate,   |  | Notification,     |  | Event broadcasting|   |
|   | Complaint, Hostel |  | Mess Plan, Auth   |  |                   |   |
|   +-------------------+  +-------------------+  +-------------------+   |
|                                    |                                    |
|  +---------------------------------+---------------------------------+  |
|  | Mongoose Models: User, Hostel, Block, Room, RoomAllocation,       |  |
|  | RoomRequest, VacateRequest, Complaint, MessMenu, MessPlan,        |  |
|  | MessSubscription, Payment, Notification, AcademicSettings          |  |
|  +---------------------------------+---------------------------------+  |
+------------------------------------+------------------------------------+
                                     |
             Mongoose Queries / Aggregations
                                     v
+------------------------------------+------------------------------------+
|                         DATABASE LAYER                                  |
|                      MongoDB Database Engine                            |
+-------------------------------------------------------------------------+
```

---

## Core Functional Modules

### 1. Authentication & Security
- Dual-token JWT architecture: Short-lived access tokens (`1h`) and long-lived refresh tokens (`7d`) transported via HTTP-only, secure cookies.
- Silent background access token refreshment interceptor in Axios prevents user session interruption.
- Secure password hashing using `bcryptjs` with salt rounds factor 10.
- Forgot-password password recovery pipeline utilizing time-bounded cryptographic 6-digit OTPs dispatched via Nodemailer SMTP.

### 2. Hostel & Room Management
- Complete hostel modeling: Boys' and Girls' hostels, multiple blocks, floors, and room types (double, triple, quad).
- Real-time occupancy synchronization dynamically recalculating available beds against active student allocations.
- Student room application workflows supporting both specific room discovery and automated random room placement matching student gender and academic parameters.
- Multi-tier vacate workflow: Student application, warden/admin inspection, bed release, and room status updates.

### 3. Student Complaints & Maintenance
- Ticketing system categorized by domain: *Plumbing, Electrical, Furniture, Cleanliness, Wi-Fi / Internet, AC / Heating, Security, Other*.
- Urgency indicators (`normal`, `urgent`) for rapid issue prioritization.
- Real-time warden alert dispatch via Socket.IO upon complaint submission or status escalation.
- Comprehensive resolution audit history with warden remarks and resolution timestamps.

### 4. Mess Operations & Dining
- Weekly 7-day 4-meal (breakfast, lunch, snacks, dinner) menu scheduler with custom serving windows.
- Flexible subscription plan configuration (e.g. 30-day, 90-day, semester-long plans).
- Student mess subscription purchasing and plan renewal with integrated payment gateway.
- Subscription refund and plan cancellation request workflows with administrative approvals.

### 5. Fintech & Razorpay Integration
- Server-side Razorpay order generation (`razorpay.orders.create`) for room fees, renewal dues, and mess subscriptions.
- Cryptographic verification via HMAC SHA-256 signatures before activating student services.
- Detailed transaction recording with order IDs, payment IDs, purpose tags, and downloadable payment receipts.

### 6. Notifications & Announcements
- Multi-channel notification engine dispatching in-app alerts and email notifications.
- Push messaging multiplexed across individual user rooms using Socket.IO.
- Targeted student notifications filtered by hostel, mess plan, or subscription status.
- Campus-wide broadcast announcements managed by Hostel Administrators.

---

## Role-Based Access Control (RBAC)

The application enforces access controls across 4 distinct user roles:

| Role | Scope & Permissions | Key Dashboard Features |
|---|---|---|
| **Student** | Self-service portal: Room applications, payment of dues, vacate requests, complaint lodging, mess menu viewer, plan subscription, transaction receipts | Personal status cards, roommate details, open complaints, fee payment shortcuts |
| **Warden** | Supervisory operations over assigned hostels: Review student room requests, approve vacating requests, assign and resolve complaints, inspect room occupancy | Live room availability stats, pending approval queue, room resident drawers, announcement feed |
| **Hostel Admin** | Top-level hostel management: Create hostels, blocks, and rooms; assign wardens; configure academic calendars and course terms; manage student rosters; review campus-wide financial & occupancy analytics | Comprehensive occupancy reports, revenue bar/line charts, broadcast notification composer, hostel builder |
| **Mess Admin** | Dining facility control: Create and price mess plans, edit 7-day meal schedules, monitor subscriber rosters, process cancellation refunds, review dining revenues | Live subscriber metrics, monthly dining revenue charts, pending refund approvals, menu management table |

---

## Technology Stack

### Frontend
- **Framework:** React 19.2 + Vite 7
- **UI Library:** Material UI (MUI v7) + Emotion Styled Components
- **Routing:** React Router DOM v7
- **HTTP Client:** Axios with request/response interceptors & token refresh queue
- **State & Context:** React Context API (`AuthContext`)
- **Visualizations:** Recharts (Responsive Line, Bar, and Pie Charts)
- **WebSockets:** Socket.IO Client v4.8

### Backend
- **Runtime:** Node.js (ESM Module System)
- **Web Framework:** Express.js 5.2
- **Database:** MongoDB via Mongoose 9.2 ODM
- **Authentication:** JSON Web Tokens (`jsonwebtoken`) + Cookie-Parser
- **Password Security:** `bcryptjs`
- **Payment Processing:** Razorpay Node SDK 2.9
- **Email Service:** Nodemailer 8.0
- **Validation:** Express-Validator 7.3
- **Realtime Server:** Socket.IO Server 4.8
- **Documentation:** Swagger JSDoc & Swagger UI Express

### Testing & Quality Assurance
- **Runner:** Jest 30 (ESM mode), Node.js native test runner (`node --test`)
- **API Testing:** Supertest 7.1
- **End-to-End:** Playwright 1.59
- **Code Quality:** ESLint 9

---

## Repository Structure

```text
SE-IT632-_Project-Dev/
├── backend/
│   ├── src/
│   │   ├── config/         # Database, Razorpay, and Swagger configurations
│   │   ├── controllers/    # Express controllers (auth, room, mess, payment, etc.)
│   │   ├── middlewares/    # Authentication, RBAC, error, and validation middlewares
│   │   ├── models/         # 14 Mongoose models
│   │   ├── routes/         # Express API route modules
│   │   ├── services/       # Academic policy, room renewal, notification services
│   │   ├── utils/          # AppError, apiResponse, asyncHandler, sendEmail
│   │   └── validators/     # Express-validator schemas
│   ├── test/               # Backend smoke test suites
│   ├── server.js           # Server bootstrap, Socket.IO hub, renewal lifecycle cron
│   ├── .env.example        # Backend environment variables template
│   └── package.json        # Backend dependencies & npm scripts
├── frontend/
│   ├── public/             # Branding assets, SVG icons, redirects
│   ├── src/
│   │   ├── api/            # Centralized Axios client with refresh queue
│   │   ├── components/     # UI components (dashboard, mess, admin, student, warden)
│   │   ├── context/        # AuthContext for session management
│   │   ├── hooks/          # Custom hooks (usePayments, useStudents, useSubscriptions)
│   │   ├── layouts/        # RootLayout, AuthLayout, MessAdminLayout
│   │   ├── pages/          # 35 Route-level page components
│   │   ├── services/       # Frontend service clients & socket connection manager
│   │   ├── styles/         # MUI theme palettes & typography
│   │   └── utils/          # Storage helpers & toast event bus
│   ├── .env.example        # Frontend environment variables template
│   ├── vite.config.js      # Vite build configuration
│   └── package.json        # Frontend dependencies & npm scripts
├── tests/                  # Integration, controller, and E2E test suites
│   ├── controllers/        # Controller unit tests
│   ├── integration/        # Route integration tests
│   ├── e2e/                # Playwright end-to-end browser specs
│   └── setup/              # Test database initialization and hooks
├── PROJECT_CODEBASE_ANALYSIS.md   # Detailed architectural report
├── TEAM_CONTRIBUTION_MAPPING.md   # File-by-file ownership mapping
└── README.md               # Master project documentation
```

---

## Installation & Local Setup Guide

### 1. Prerequisites
- **Node.js:** v20.x or higher (LTS recommended)
- **npm:** v10.x or higher
- **MongoDB:** Local MongoDB instance running on `mongodb://localhost:27017` or a MongoDB Atlas connection string.
- **Razorpay Account:** Free test mode credentials from [Razorpay Dashboard](https://dashboard.razorpay.com/).
- **SMTP Account:** Gmail account with an App Password (for email alerts/OTPs).

---

### 2. Clone Repository

```bash
git clone https://github.com/JAIMIN-TRIVEDI/IT645_Web_And_Mobile_Development_Porject.git hostezy
cd hostezy
```

---

### 3. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   *Edit `.env` with your MongoDB URI, JWT secrets, email credentials, and Razorpay test keys.*
4. Start the backend in development mode:
   ```bash
   npm run dev
   ```
   *The backend will run on `http://localhost:5000`.*

---

### 4. Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
4. Start the frontend development server:
   ```bash
   npm run dev
   ```
   *The frontend will run on `http://localhost:5173`.*

---

### 5. Database Seeding (Optional)

To seed initial hostels, rooms, sample users, and mess plans:

```bash
cd backend
npm run seed
```

---

## Environment Variables Reference

### Backend Configuration (`backend/.env`)

| Variable Name | Required | Default / Example Value | Description |
|---|:---:|---|---|
| `PORT` | Yes | `5000` | Port on which the Express server listens |
| `NODE_ENV` | Yes | `development` | Runtime environment (`development` or `production`) |
| `FRONTEND_URL` | Yes | `http://localhost:5173` | Allowed CORS origin for frontend requests |
| `MONGO_URI` | Yes | `mongodb://localhost:27017/hostezy_db` | MongoDB connection URI |
| `JWT_SECRET` | Yes | *64+ character random hex string* | Secret key for signing access tokens |
| `JWT_ACCESS_EXPIRES_IN` | No | `1h` | Access token lifespan |
| `JWT_REFRESH_SECRET` | Yes | *64+ character random hex string* | Secret key for signing refresh tokens |
| `JWT_REFRESH_EXPIRES_IN` | No | `7d` | Refresh token lifespan |
| `EMAIL_USER` | Yes | `your_email@gmail.com` | SMTP username for Nodemailer |
| `EMAIL_PASS` | Yes | `xxxx xxxx xxxx xxxx` | 16-digit Gmail App Password |
| `SUPPORT_EMAIL` | No | `support@hostezy.com` | Recipient address for contact form inquiries |
| `RAZORPAY_KEY_ID` | Yes | `rzp_test_xxxxxxxxxxxxxx` | Razorpay public test Key ID |
| `RAZORPAY_KEY_SECRET` | Yes | *Razorpay test secret* | Razorpay secret for HMAC verification |
| `NOTIFICATION_SOCKET_EVENT` | No | `new_notification` | WebSocket event name for notification broadcasts |
| `HOSTEL_SEMESTER_DAYS` | No | `180` | Default duration in days for academic semesters |
| `HOSTEL_RENEWAL_WINDOW_DAYS`| No | `7` | Days before semester start when renewal window opens |
| `ROOM_RENEWAL_CRON_MS` | No | `3600000` | Renewal lifecycle cron check interval (in ms) |
| `GOOGLE_CLIENT_ID` | No | `your_oauth_client_id.apps.googleusercontent.com` | Google OAuth Client ID for social login |
| `GOOGLE_CLIENT_SECRET` | No | `your_oauth_secret` | Google OAuth Secret |

### Frontend Configuration (`frontend/.env`)

| Variable Name | Required | Default Value | Description |
|---|:---:|---|---|
| `VITE_API_URL` | Yes | `http://localhost:5000/api/v1` | Base URL for REST API calls |
| `VITE_SOCKET_URL` | Yes | `http://localhost:5000` | Base URL for Socket.IO connection |
| `VITE_GOOGLE_CLIENT_ID` | No | *Client ID string* | Google OAuth Client ID for social auth button |

---

## API Architecture & Endpoints

All REST APIs are served under the `/api/v1` base prefix:

### Authentication (`/api/v1/auth`)
- `POST /register` — Register student with academic parameters
- `POST /login` — Authenticate user and issue JWT cookies
- `POST /google` — Authenticate via Google OAuth
- `POST /refresh` — Re-issue access token using refresh token
- `POST /forgot-password` — Generate & email password reset OTP
- `POST /reset-password` — Validate OTP and update password
- `GET  /me` — Retrieve authenticated user profile
- `POST /logout` — Invalidate session and clear auth cookies
- `PUT  /profile` — Update user profile & emergency contacts

### Hostel & Academic Administration (`/api/v1/hostels`)
- `GET    /` — List all hostels with block/room occupancy sync
- `POST   /` — Create hostel with block & room hierarchy *(Hostel Admin)*
- `GET    /:id` — Get detailed hostel metadata
- `PUT    /:id` — Update hostel *(Hostel Admin)*
- `DELETE /:id` — Delete hostel *(Hostel Admin)*
- `POST   /assign-warden` — Assign warden to hostel *(Hostel Admin)*
- `GET    /academic-settings` — Get course term settings & renewal windows
- `PUT    /academic-settings` — Update academic semester dates *(Hostel Admin)*

### Rooms & Allocations (`/api/v1`)
- `GET  /rooms/:id` — Get room details & current occupants
- `POST /rooms/:id/allocate` — Directly allocate student bed *(Hostel Admin)*
- `POST /rooms/:id/vacate` — Directly vacate student *(Hostel Admin)*
- `GET  /room-requests/available` — Discover eligible available rooms
- `POST /room-requests` — Submit room request (specific or random)
- `GET  /room-requests/me` — Get student's latest room request
- `GET  /room-requests/warden` — Review queue for warden *(Warden)*
- `PUT  /room-requests/:id/review` — Approve/reject room request *(Warden)*

### Vacate Workflows (`/api/v1/vacate-requests`)
- `POST /` — Submit vacate application with reason
- `GET  /me` — View student's active vacate request
- `GET  /hostel-admin` — List pending vacate requests *(Warden / Admin)*
- `PUT  /:id/approve` — Approve vacate request and release bed *(Warden / Admin)*
- `PUT  /:id/reject` — Reject vacate request *(Warden / Admin)*

### Complaints & Maintenance (`/api/v1/complaints`)
- `POST  /` — File complaint with category & urgency *(Student)*
- `GET   /` — List complaints filtered by role
- `GET   /:id` — Get complaint details & remarks
- `PATCH /:id/status` — Update status to `in_progress` *(Warden / Admin)*
- `PUT   /:id/resolve` — Mark complaint resolved with remarks *(Warden / Admin)*

### Mess Management (`/api/v1/mess`)
- `GET    /plans` — List active dining subscription plans
- `POST   /plans` — Create new meal plan *(Mess Admin)*
- `PUT    /plans/:id` — Update plan price or duration *(Mess Admin)*
- `DELETE /plans/:id` — Remove plan *(Mess Admin)*
- `POST   /order` — Create Razorpay order for mess subscription
- `POST   /verify` — Verify HMAC signature & activate subscription
- `GET    /subscription/me` — View active mess subscription
- `POST   /refund/request` — Request plan cancellation and refund
- `GET    /subscriptions` — List subscribers with status filters *(Mess Admin)*
- `PATCH  /refund/approve/:id` — Approve refund *(Mess Admin)*
- `GET    /menu` — Retrieve 7-day 4-meal schedule
- `PUT    /menu` — Update daily meal menu & serving hours *(Mess Admin)*

### Payments (`/api/v1/payments`)
- `POST /order` — Create Razorpay order for room fee / renewal
- `GET  /key` — Get public Razorpay Key ID
- `POST /verify` — Verify cryptographic payment signature
- `POST /fail` — Record failed transaction attempt
- `GET  /history` — Get student transaction history
- `GET  /admin/payments` — Administrative payment audit ledger *(Hostel Admin)*

### Notifications & Reports (`/api/v1`)
- `GET    /notifications` — Fetch personal notifications & unread count
- `PUT    /notifications/:id/read` — Mark notification as read
- `PUT    /notifications/read-all` — Mark all notifications as read
- `POST   /notifications/send` — Send targeted notification *(Warden / Mess Admin)*
- `POST   /admin/notifications/broadcast` — Broadcast campus announcement *(Hostel Admin)*
- `GET    /reports/dashboard/admin` — Campus occupancy & revenue analytics *(Hostel Admin)*
- `GET    /warden/dashboard` — Warden operational metrics *(Warden)*
- `GET    /mess/dashboard` — Mess subscriber & revenue metrics *(Mess Admin)*

---

## Real-Time WebSocket Engine

The real-time layer operates via Socket.IO:

1. **User Room Multiplexing:** When an authenticated client connects, it issues a `join` event passing its MongoDB user ID. The backend joins the socket to room `String(userId)`.
2. **Targeted Delivery:** In-app events (room approvals, payment confirmations, refund decisions) emit to `io.to(userId).emit("new_notification", data)`.
3. **Complaint Synchronization:** On any complaint creation, status change, or resolution, the backend emits `warden_update` across the connection pool. Warden dashboard instances automatically perform silent background cache refreshes without reloading the browser.

---

## Payment Gateway Flow (Razorpay)

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant Frontend as React Frontend
    participant Backend as Express Backend
    participant Razorpay as Razorpay API
    participant DB as MongoDB

    Student->>Frontend: Select Room / Mess Plan & Click Pay
    Frontend->>Backend: POST /api/v1/payments/order (or /mess/order)
    Backend->>Razorpay: razorpay.orders.create({ amount, currency: "INR" })
    Razorpay-->>Backend: Return { order_id, amount, currency }
    Backend->>DB: Create Payment record (status: "pending")
    Backend-->>Frontend: Return { order_id, key_id, amount }
    Frontend->>Razorpay: Open Razorpay Checkout Modal
    Student->>Razorpay: Submit Payment (UPI / Card / NetBanking)
    Razorpay-->>Frontend: Return { razorpay_order_id, razorpay_payment_id, razorpay_signature }
    Frontend->>Backend: POST /api/v1/payments/verify with signatures
    Note over Backend: Compute HMAC SHA-256 of orderId|paymentId<br/>Compare with razorpay_signature
    alt Signature Valid
        Backend->>DB: Update Payment (status: "success")
        Backend->>DB: Activate RoomAllocation / MessSubscription
        Backend->>Student: Send In-App & Email Confirmation
        Backend-->>Frontend: Return { success: true }
        Frontend-->>Student: Display Success Receipt
    else Signature Invalid
        Backend->>DB: Update Payment (status: "failed")
        Backend-->>Frontend: Return 400 Payment Verification Failed
    end
```

---

## Automated Semester Renewal Lifecycle

A background service (`roomRenewalService.js`) runs periodically in production:

1. Reads academic cycle dates configured by the Hostel Admin (`oddSemesterStartDate`, `evenSemesterStartDate`, `renewalWindowDays`).
2. Identifies active room allocations entering the upcoming renewal window.
3. Automatically marks allocation status as `due` and triggers payment reminder notifications.
4. If a student fails to renew fees before the deadline, the allocation transitions to `overdue` and is auto-vacated, releasing the bed capacity back to the room inventory.

---

## Testing & Quality Verification

### Run Backend Smoke Tests
```bash
cd backend
npm test
```
*Validates that all protected domain endpoints reject unauthenticated access with HTTP 401 and that public support routes enforce input validation.*

### Run Full System Integration Suite
```bash
cd backend
npm run test:system
```
*Executes all 28 Jest test suites across controllers, services, middlewares, and database integration.*

### Run Frontend Production Build & Lint
```bash
cd frontend
npm run lint
npm run build
```

---

## Team Ownership & Contributors

This project was architected, developed, and maintained by:

| Contributor | Role | Core Responsibility |
|---|---|---|
| **Jaimin Trivedi**<br>`trivedij481@gmail.com` | **Team Lead & Security Architect** | Dual-token JWT authentication, RBAC, user profiles, hostel/block infrastructure, academic policy service, and request validation |
| **Patel Dev Vijaybhai**<br>`devpatel29180@gmail.com` | **Facilities & Operations Lead** | Room inventory management, occupancy tracking, room allocation workflows, semester renewal lifecycle, vacate processing, and complaint ticketing |
| **Modi Garv Rajeshkumar**<br>`garv.modi269@gmail.com` | **Dining & Fintech Lead** | Mess plan administration, 7-day 4-meal menu scheduler, subscriptions, refund workflows, and Razorpay payment integration |
| **Kush Dani**<br>`Kush-Dani-Academic@users.noreply.github.com` | **Integration & Analytics Lead** | Real-time WebSocket engine, multi-channel notifications, MongoDB analytics aggregation pipelines, executive dashboards, and E2E test suites |

---

*Hostezy — Institutional Hostel & Mess Management System.*
