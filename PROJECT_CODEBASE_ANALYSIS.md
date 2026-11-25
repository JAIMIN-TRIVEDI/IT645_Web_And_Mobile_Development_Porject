# HOSTEL MANAGEMENT SYSTEM (HOSTEZY) — CODEBASE ANALYSIS REPORT

**Document Version:** 1.0.0  
**Project Name:** Hostezy — Institutional Hostel & Mess Management System  
**Architecture:** Multi-Tier Decoupled Client-Server (MERN Stack with Realtime WebSocket & Payment Gateway)  
**Analysis Date:** 11 November 2026  
**Audience:** Software Architects, Engineering Leads, Academic Evaluators, and Git Repository Coordinators  

---

## 1. PROJECT OVERVIEW

**Hostezy** is an institutional-grade, role-based Hostel and Mess Management web application architected on the MERN stack (MongoDB, Express.js, React, Node.js). It solves multi-stakeholder operational friction across collegiate residential campuses by digitizing student admissions, room allocations, semester renewal lifecycles, maintenance/complaints logging, daily mess schedules, monthly meal subscriptions, Razorpay digital payment processing, automated notifications, and executive analytical reporting.

The system enforces strict **Role-Based Access Control (RBAC)** across four distinct operational roles:
1. **Student:** Handles self-registration, student profile management with emergency contact information, room requests (specific room vs. automated random allocation), semester fee renewal and dues tracking, vacate applications, complaint ticketing, mess plan purchases, meal menu visibility, and payment receipt logs.
2. **Warden:** Manages assigned hostel blocks and rooms, reviews incoming student room allocation requests, approves/rejects vacating requests, monitors occupancy and availability, inspects and assigns student maintenance complaints, provides resolution remarks, and publishes wing/hostel announcements.
3. **Hostel Admin:** Holds top-level administrative authority over hostels, blocks, room inventory creation, pricing and capacity configurations, warden hostel assignments, academic calendar and course policy configurations, student rosters, high-level vacating approvals, and campus-wide payment/occupancy analytics.
4. **Mess Admin:** Operates mess facilities, configures weekly/monthly mess plans, publishes 7-day 4-meal schedules (Breakfast, Lunch, Snacks, Dinner), processes student subscription refund requests, monitors active mess subscribers, and tracks dining revenue and plan popularities.

---

## 2. TECHNOLOGY STACK

| Layer | Technologies & Libraries | Version / Key Details |
|---|---|---|
| **Frontend Framework** | React 19, Vite 7 | Modern React 19.2 with ESM modules and Vite fast HMR |
| **UI Component Library** | Material UI (MUI v7), Emotion | Responsive design, modern typography, elevation styling, dark/light theme switching |
| **Routing & Client State** | React Router DOM v7 | Nested route hierarchies, client-side route guards, URL synchronizers |
| **HTTP Client** | Axios 1.14 | Centralized instance, request interceptor token injection, response 401 refresh queue, toast bus error dispatching |
| **Data Visualization** | Recharts 3.7 | Responsive container charts, BarCharts, LineCharts, PieCharts for revenue and occupancy |
| **Realtime Client** | Socket.IO Client 4.8 | WebSocket transports, room-based user multiplexing |
| **Backend Runtime** | Node.js (v20+ / ESM Mode) | Full ECMAScript Modules (`"type": "module"`) |
| **Backend Framework** | Express.js 5.2 | High-throughput HTTP routing, async handlers, custom error pipeline |
| **Database & ODM** | MongoDB, Mongoose 9.2 | Strongly typed schemas, schema hooks, multi-field indexing, complex aggregation pipelines |
| **Security & Auth** | JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cookie-parser` | Access token (1h) + Refresh token (7d) dual-token auth stored in httpOnly cookies, password hashing with salt factor 10 |
| **Payment Gateway** | Razorpay SDK 2.9 | Server-side Razorpay order generation and HMAC SHA256 cryptographic signature verification |
| **Email Utility** | Nodemailer 8.0 | SMTP integration for password reset OTPs and critical notification dispatches |
| **Testing Suites** | Jest 30, Playwright 1.59, Supertest 7.1, Node Test Runner | Unit tests, controller tests, middleware tests, end-to-end full flow specs |
| **API Documentation** | Swagger JSDoc, Swagger UI Express | OpenAPI specification configuration |

---

## 3. SYSTEM ARCHITECTURE & DATA FLOW

The application adopts a decoupled client-server architecture with asynchronous event-driven notifications:

```
+-------------------------------------------------------------------------+
|                              FRONTEND                                   |
|                      (React 19 + MUI + Vite)                            |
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

### Authentication & Authorization Pipeline
1. **Credentials Ingestion:** Client issues a POST request with email and password to `/api/v1/auth/login`.
2. **Verification & Token Minting:** Backend verifies credentials against MongoDB `User` record via `bcrypt.compare`. On success, generates an `accessToken` (1-hour lifespan) and a cryptographically signed `refreshToken` (7-day lifespan).
3. **Cookie & Header Transport:** Tokens are dispatched to the client via secure, `httpOnly` cookies (`accessToken`, `refreshToken`) alongside a JSON response containing the access token and user profile metadata for client storage.
4. **Token Interceptor & Re-issuance:** The frontend Axios client automatically injects the `Bearer <token>` in the `Authorization` header. On receiving a `401 Unauthorized`, an Axios interceptor holds failing requests in a singleton promise queue, calls `/api/v1/auth/refresh`, updates the tokens, and retries the original request seamlessly.
5. **RBAC Protection:** Route-level middleware `protect` validates JWT authenticity and hydrates `req.user`. Subsequent middleware `authorizeRoles("student", "warden", ...)` restricts route access to authorized system actors.

---

## 4. WORKSPACE FOLDER STRUCTURE

```text
SE-IT632-_Project-Dev/
|-- .gitignore                              # Root Git ignore rules
|-- README.md                               # Project presentation and setup documentation
|-- TEST_SUBMISSION_REPORT.md               # Historical test verification report
|-- backend/                                # Node.js Express server backend
|   |-- .env                                # Local environment variable declarations
|   |-- .gitignore                          # Backend specific git ignore
|   |-- package.json                        # Backend npm manifest and run scripts
|   |-- package-lock.json                   # Backend dependency lockfile
|   |-- server.js                           # Entry point: HTTP server, Socket.IO, renewal cron
|   |-- test/
|   |   `-- module-smoke.test.js            # Node:test runner endpoint protection smoke tests
|   `-- src/
|       |-- app.js                          # Express application configuration and route bindings
|       |-- config/
|       |   |-- db.js                       # Mongoose MongoDB connection establishment
|       |   |-- razorpay.js                 # Razorpay instance initializer
|       |   |-- swagger.js                  # OpenAPI/Swagger API documentation setup
|       |-- controllers/                    # Business logic and request handling controllers
|       |   |-- academicSettingsController.js # Course, semester, and academic cycle settings
|       |   |-- authController.js           # Register, login, googleLogin, refresh, logout, reset
|       |   |-- complaintController.js      # Student complaints, statuses, resolution, socket emits
|       |   |-- hostelController.js         # Hostel, block, room creation, warden assignment
|       |   |-- messController.js           # Subscriptions, meal plans, refunds, mess analytics
|       |   |-- messPlanController.js       # Mess plan CRUD and express-validator validations
|       |   |-- notificationController.js   # Notification CRUD, targeted push, broadcast
|       |   |-- paymentController.js        # Razorpay room/mess orders, verification, refunds
|       |   |-- reportController.js         # Occupancy, financial, and student aggregation reports
|       |   |-- roomController.js           # Room inventory CRUD, direct allocation, vacating
|       |   |-- roomRequestController.js    # Student room applications and warden review flow
|       |   |-- supportController.js        # Contact and newsletter subscription endpoints
|       |   |-- userController.js           # Student profile retrieval
|       |   `-- vacateController.js         # Student vacate requests and admin approval flow
|       |-- middlewares/                    # Request interception and validation middleware
|       |   |-- authMiddleware.js           # JWT token verification and user hydration
|       |   |-- errorMiddleware.js          # Centralized error formatting and dispatch
|       |   |-- roleMiddleware.js           # Role-based authorization gatekeeper
|       |   `-- validationMiddleware.js     # express-validator result handler
|       |-- models/                         # Mongoose schemas and database models
|       |   |-- AcademicSettings.js         # Course structures, semester start dates, windows
|       |   |-- Block.js                    # Hostel block categorization
|       |   |-- Complaint.js                # Complaint tickets, categories, urgencies, status
|       |   |-- Hostel.js                   # Hostel entities, gender types, assigned wardens
|       |   |-- MessMenu.js                 # 7-day 4-meal daily menu scheduling
|       |   |-- MessPlan.js                 # Mess subscription plan pricing and durations
|       |   |-- MessSubscription.js         # Student subscription instances and refund records
|       |   |-- Notification.js             # Notification records, target users, read status
|       |   |-- Payment.js                  # Razorpay transactions, order IDs, payment types
|       |   |-- Room.js                     # Room capacity, occupancy count, status, pricing
|       |   |-- RoomAllocation.js           # Active student room assignments and renewal cycles
|       |   |-- RoomRequest.js              # Student room applications and review statuses
|       |   |-- User.js                     # User entity, hashed password, roles, profiles
|       |   `-- VacateRequest.js            # Vacate request workflows and approval metadata
|       |-- routes/                         # Express API route declarations
|       |   |-- authRoutes.js               # /api/v1/auth routes
|       |   |-- complaintRoutes.js          # /api/v1/complaints routes
|       |   |-- hostelRoutes.js             # /api/v1/hostels routes
|       |   |-- messRoutes.js               # /api/v1/mess routes
|       |   |-- notificationRoutes.js       # /api/v1/notifications routes
|       |   |-- paymentRoutes.js            # /api/v1/payments routes
|       |   |-- reportRoutes.js             # /api/v1/reports routes
|       |   |-- roomRequestRoutes.js        # /api/v1/room-requests routes
|       |   |-- roomRoutes.js               # /api/v1/rooms routes
|       |   |-- supportRoutes.js            # /api/v1/support routes
|       |   |-- userRoutes.js               # /api/v1/user routes
|       |   |-- vacateRoutes.js             # /api/v1/vacate-requests routes
|       |   `-- wardenRoutes.js             # /api/v1/warden/dashboard route
|       |-- services/                       # Reusable domain business services
|       |   |-- academicPolicyService.js    # Academic calendar calculations and validation
|       |   |-- authService.js              # User registration, login, and password reset logic
|       |   |-- messPlanService.js          # Mess plan business rule processing
|       |   |-- notificationService.js      # Multi-channel notification dispatch (realtime/email)
|       |   `-- roomRenewalService.js       # Semester room renewal window and auto-vacate cron
|       `-- utils/                          # Cross-cutting utility modules
|           |-- apiResponse.js              # Standardized JSON response formatting
|           |-- AppError.js                 # Custom operational HTTP error subclass
|           |-- asyncHandler.js             # Promise resolution wrapper for Express handlers
|           |-- messMealAccess.js           # Meal access permission evaluator
|           `-- sendEmail.js                # Nodemailer email dispatcher
|-- frontend/                               # React 19 single page application
|   |-- .gitignore                          # Frontend build artifacts and node_modules ignore
|   |-- eslint.config.js                    # ESLint 9 configuration
|   |-- index.html                          # Single page HTML host
|   |-- package.json                        # Frontend dependencies and Vite build scripts
|   |-- vite.config.js                      # Vite bundler configuration
|   `-- src/
|       |-- App.jsx                         # Main router, theme provider, and route tree
|       |-- main.jsx                        # React root mounter
|       |-- api/
|       |   `-- api.js                      # Centralized Axios instance with refresh interceptor
|       |-- assets/                         # SVG icons, images, and branding assets
|       |-- components/                     # Reusable UI components
|       |   |-- AuthBranding.jsx            # Shared authentication hero visual banner
|       |   |-- AuthFooter.jsx              # Auth layout footer
|       |   |-- AuthHeader.jsx              # Auth layout header and logo
|       |   |-- BrandImage.jsx              # Brand visual icon
|       |   |-- FeatureCard.jsx             # Landing page feature card
|       |   |-- FeaturesSection.jsx         # Landing page features showcase
|       |   |-- FooterSection.jsx           # Public site footer with contact dialog
|       |   |-- FormInput.jsx               # Form text field with error state handling
|       |   |-- Header.jsx                  # Public navigation navbar
|       |   |-- HeroSection.jsx             # Public hero banner with CTAs
|       |   |-- HighlightMatch.jsx          # Substring match highlighter for search queries
|       |   |-- LogoMark.jsx                # Hostezy stylized logo component
|       |   |-- LogoutButton.jsx            # Logout action button
|       |   |-- ProtectedRoute.jsx          # Client-side RBAC route gatekeeper
|       |   |-- SectionTitle.jsx            # Shared section header typography
|       |   |-- SocialAuthButtons.jsx       # Google login integration buttons
|       |   |-- TestimonialCard.jsx         # User feedback card
|       |   |-- TestimonialsSection.jsx     # Landing page testimonial showcase
|       |   |-- common/
|       |   |   `-- GlobalToast.jsx         # App-wide floating alert toast component
|       |   |-- dashboard/                  # Dashboard layout, navigation, and summary cards
|       |   |   |-- DashboardCard.jsx       # Base card wrapper
|       |   |   |-- DashboardHeader.jsx     # Header banner
|       |   |   |-- DashboardNavbar.jsx     # Admin dashboard top bar
|       |   |   |-- PendingFeesCard.jsx     # Unpaid fees reminder card
|       |   |   |-- RecentActivityCard.jsx  # Activity log feed
|       |   |   |-- RevenueChartCard.jsx    # Monthly financial bar/line chart
|       |   |   |-- SidebarNav.jsx          # Admin sidebar menu
|       |   |   |-- StatCard.jsx            # Metric KPI card
|       |   |   |-- StatsGrid.jsx           # Metric grid organizer
|       |   |   |-- TopBar.jsx              # Top user profile and search bar
|       |   |   |-- admin/                  # Hostel Admin view components
|       |   |   |   |-- HostelCard.jsx      # Hostel summary card
|       |   |   |   |-- HostelFormDialog.jsx# Multi-step hostel, block & room builder
|       |   |   |   |-- HostelsView.jsx     # Hostels directory view
|       |   |   |   |-- NotificationsView.jsx# Admin broadcast notification composer
|       |   |   |   |-- ReportsView.jsx     # Comprehensive hostel analytics and charts
|       |   |   |   |-- StudentsView.jsx    # Student roster and filter view
|       |   |   |   |-- notifications/      # Composer and recent broadcast cards
|       |   |   |   |-- payments/           # Admin payment KPI cards and transaction table
|       |   |   |   `-- students/           # Student filter bars and summary statistics
|       |   |   |-- student/                # Student dashboard components
|       |   |   |   |-- HeroBanner.jsx      # Personalized greeting banner
|       |   |   |   |-- StudentAttendanceCard.jsx # Attendance placeholder widget
|       |   |   |   |-- StudentNoticesCard.jsx  # Campus announcements widget
|       |   |   |   |-- StudentQuickActions.jsx  # Shortcuts to room, mess, complaints
|       |   |   |   |-- StudentRecentNotifications.jsx # Recent notifications widget
|       |   |   |   |-- StudentRoommatesCard.jsx # Current room co-occupants list
|       |   |   |   |-- StudentScheduleCard.jsx  # Class/meal schedule overview
|       |   |   |   |-- StudentServicesCard.jsx  # Facility request shortcuts
|       |   |   |   |-- StudentSidebarNav.jsx    # Student sidebar navigation
|       |   |   |   |-- StudentStatCard.jsx      # Individual student KPI stat
|       |   |   |   |-- StudentStatusCards.jsx   # Room status & mess subscription KPI cards
|       |   |   |   |-- StudentTopBar.jsx        # Student navigation top bar
|       |   |   |   |-- mess/                    # Student mess menu card
|       |   |   |   |-- myroom/                  # Room details, roommates, vacate request
|       |   |   |   `-- payments/                # Student payment summary & invoice table
|       |   |   `-- warden/                 # Warden dashboard components
|       |   |       |-- WardenActivityTableCard.jsx # Pending approvals table
|       |   |       |-- WardenAnnouncementsCard.jsx # Warden announcement feed
|       |   |       |-- WardenAvailabilityCard.jsx  # Quick room availability summary
|       |   |       |-- WardenSidebarNav.jsx        # Warden navigation menu
|       |   |       |-- WardenStatCard.jsx          # Warden operational stat card
|       |   |       |-- WardenTopBar.jsx            # Warden top bar
|       |   |       `-- rooms/                      # Room card, status chip, student drawer
|       |   |-- mess/                       # Mess Admin specific widgets
|       |   |   |-- ActiveMessPlan.jsx      # Currently active meal plan card
|       |   |   |-- MessSidebar.jsx         # Mess admin sidebar
|       |   |   |-- MessTopbar.jsx          # Mess admin top header
|       |   |   |-- RecentActivity.jsx      # Recent subscription/refund activity
|       |   |   |-- RecordsTable.jsx        # Student meal logs table
|       |   |   |-- RevenueChart.jsx        # Mess revenue breakdown chart
|       |   |   `-- StatCard.jsx            # Mess KPI stat card
|       |   `-- notifications/              # Shared notification cards and lists
|       |       |-- NotificationCard.jsx    # Individual notification card with read toggle
|       |       |-- NotificationList.jsx    # Simple notification listing
|       |       `-- NotificationsList.jsx   # Comprehensive notification list
|       |-- context/
|       |   `-- AuthContext.jsx             # React Context for session and user state
|       |-- hooks/                          # Custom React Hooks
|       |   |-- usePayments.js              # Hook managing payment data fetching & pagination
|       |   |-- useSearch.js                # Generic search query filter hook
|       |   |-- useStudents.js              # Student roster loading and filtration hook
|       |   `-- useSubscriptions.js         # Mess subscription management hook
|       |-- layouts/                        # Page container layouts
|       |   |-- AuthLayout.jsx              # Split-screen auth layout
|       |   |-- MessAdminLayout.jsx         # Sidebar-topbar layout for mess administrator
|       |   `-- RootLayout.jsx              # General public site container
|       |-- pages/                          # Primary application screen components
|       |   |-- AboutPage.jsx               # Institutional about and overview page
|       |   |-- AdminDashboard.jsx          # Hostel Admin operational center
|       |   |-- ApplyMessPlan.jsx           # Student mess subscription and payment checkout
|       |   |-- ApplyRoom.jsx               # Student room discovery and application wizard
|       |   |-- ForgotPassword.jsx          # OTP request page for password recovery
|       |   |-- HomeLinkedPage.jsx          # Informational subpages linked from landing page
|       |   |-- LandingPage.jsx             # Marketing landing page
|       |   |-- LoginPage.jsx               # Sign in page
|       |   |-- MessAdminDashboard.jsx      # Mess administrator KPI and revenue overview
|       |   |-- MessAdminProfile.jsx        # Mess administrator profile settings
|       |   |-- MessMenu.jsx                # Student and warden daily meal schedule viewer
|       |   |-- MessMenuManagement.jsx      # Mess admin 7-day meal editor
|       |   |-- MessNotifications.jsx       # Mess admin targeted notifications dashboard
|       |   |-- MessPayments.jsx            # Mess billing and transaction records
|       |   |-- MessPlans.jsx               # Mess plan creation, price adjustment, and deletion
|       |   |-- MessRecords.jsx             # Dining attendance records and subscriber lists
|       |   |-- MessReports.jsx             # Mess financial reports with CSV export
|       |   |-- MessStudents.jsx            # Mess subscriber student roster
|       |   |-- MessSubscriptions.jsx       # Student subscription status & refund approvals
|       |   |-- MyRoom.jsx                  # Student assigned room details and vacate trigger
|       |   |-- Payments.jsx                # Student payment history and dues
|       |   |-- RegisterPage.jsx            # Student registration page
|       |   |-- ResetPassword.jsx           # OTP verification and new password submission
|       |   |-- StudentComplaints.jsx       # Student complaint ticketing portal
|       |   |-- StudentDashboard.jsx        # Student home dashboard
|       |   |-- StudentNotifications.jsx    # Student personal notification center
|       |   |-- StudentProfile.jsx          # Student profile & emergency contact editor
|       |   |-- WardenDashboard.jsx         # Warden operations control center
|       |   `-- warden/                     # Warden dedicated sub-pages
|       |       |-- WardenComplaints.jsx    # Warden complaint assignment and resolution
|       |       |-- WardenNotifications.jsx # Warden notifications center
|       |       |-- WardenProfile.jsx       # Warden personal profile
|       |       |-- WardenRoomRequests.jsx  # Student room request review queue
|       |       |-- WardenRooms.jsx         # Room inspection and student roster by room
|       |       |-- WardenStudents.jsx      # Student roster for assigned hostels
|       |       `-- WardenVacateRequests.jsx# Student vacating request review queue
|       |-- services/                       # Frontend API client service modules
|       |   |-- adminPaymentService.js      # Admin payment queries
|       |   |-- hostelService.js            # Hostel, block, room API calls
|       |   |-- messRecordsService.js       # Mess subscriber records calls
|       |   |-- messService.js              # Mess plan and menu API calls
|       |   |-- notificationService.js      # Notification fetch and read status calls
|       |   |-- socket.js                   # Client-side Socket.IO instance and user room join
|       |   |-- studentService.js           # Student metadata API calls
|       |   `-- supportService.js           # Public contact and newsletter API calls
|       |-- styles/                         # CSS stylesheets and MUI theme configs
|       |   |-- app.css                     # Global utility animations and resets
|       |   |-- globals.css                 # Base document typography and scrollbar styles
|       |   `-- theme.js                    # Comprehensive MUI palette, typography, components
|       `-- utils/                          # Frontend helpers
|           |-- authStorage.js              # Token and expiry timestamp persistence in localStorage
|           |-- roleRoutes.js               # Default navigation redirects per user role
|           `-- toastBus.js                 # Event-driven toast notification emitter
`-- tests/                                  # Full system integration and controller test suite
    |-- jest.config.js                      # Jest test configuration
    |-- package.json                        # Test runner manifest
    |-- playwright.config.js                # Playwright end-to-end configuration
    |-- controllers/                        # Unit tests for backend controllers
    |   |-- academicSettingsController.test.js
    |   |-- complaintController.test.js
    |   |-- hostelController.test.js
    |   |-- messPlanController.test.js
    |   |-- supportController.test.js
    |   `-- vacateController.test.js
    |-- e2e/
    |   `-- fullFlow.spec.js                # End-to-end browser specs
    |-- fixtures/                           # Seed datasets and mock users
    |   |-- data.js
    |   `-- users.js
    |-- integration/                        # API route and database integration tests
    |   |-- allocation.test.js
    |   |-- auth.test.js
    |   |-- complaint.test.js
    |   |-- hostel.test.js
    |   |-- mess.test.js
    |   |-- notification.test.js
    |   |-- payment.test.js
    |   |-- report.test.js
    |   |-- role.test.js
    |   |-- room.test.js
    |   |-- roomRequest.test.js
    |   |-- support.test.js
    |   |-- user.test.js
    |   |-- vacate.test.js
    |   `-- warden.test.js
    |-- middlewares/                        # Middleware unit tests
    |   |-- errorMiddleware.test.js
    |   |-- roleMiddleware.test.js
    |   `-- validationMiddleware.test.js
    |-- models/
    |   `-- User.test.js                    # User schema and bcrypt pre-save test
    |-- services/
    |   `-- messPlanService.test.js         # Mess plan business logic test
    |-- setup/                              # Test database lifecycle
    |   |-- db.js                           # Test MongoDB connection setup
    |   `-- setup.js                        # BeforeAll/AfterEach teardown hooks
    `-- utils/                              # Utility tests
        |-- apiResponse.test.js
        |-- AppError.test.js
        `-- messMenuAccess.test.js
```

---

## 5. DATABASE SCHEMAS & RELATIONSHIPS

The database consists of 14 Mongoose models operating with strong referential integrity:

```mermaid
erDiagram
    User ||--o{ Hostel : "administers (as warden)"
    User ||--o{ RoomAllocation : "occupies"
    User ||--o{ RoomRequest : "submits"
    User ||--o{ VacateRequest : "requests"
    User ||--o{ Complaint : "files"
    User ||--o{ MessSubscription : "subscribes"
    User ||--o{ Payment : "makes"
    User ||--o{ Notification : "receives"

    Hostel ||--|{ Block : "contains"
    Hostel ||--|{ Room : "houses"
    Block ||--|{ Room : "groups"

    Room ||--o{ RoomAllocation : "allocated in"
    Room ||--o{ RoomRequest : "requested for"
    Room ||--o{ Complaint : "associated with"

    MessPlan ||--o{ MessSubscription : "defines pricing/duration"
    MessSubscription ||--o{ Payment : "generates fee"
    RoomAllocation ||--o{ Payment : "generates semester fee"
```

### Detailed Schema Specifications

1. **User (`User.js`):**
   - Fields: `name`, `email` (unique, lowercase), `password` (bcrypt hashed), `phone`, `enrollmentNo`, `course`, `studyYear`, `admissionYear`, `gender` (`male|female|other`), `role` (`student|warden|hostel_admin|mess_admin`), `isActive` (boolean, default true).
   - Emergency Contacts: `emergencyName`, `emergencyRelationship`, `emergencyPhone`, `emergencyAddress`.
   - Security: `resetPasswordOTP` (SHA-256 hashed), `resetPasswordExpire` (Date).

2. **Hostel (`Hostel.js`):**
   - Fields: `name` (string), `type` (`boy|girl`), `wardenId` (ref `User`), `createdBy` (ref `User`).

3. **Block (`Block.js`):**
   - Fields: `name` (string, e.g. "Block A"), `hostelId` (ref `Hostel`), `gender` (`boy|girl`), `description`.

4. **Room (`Room.js`):**
   - Fields: `roomNumber` (string), `hostelId` (ref `Hostel`), `blockId` (ref `Block`), `floor` (number), `roomType` (`double|triple|quad`), `price` (number), `capacity` (number, min 1), `occupiedCount` (number, dynamically synchronized), `status` (`available|full|maintenance`).

5. **RoomAllocation (`RoomAllocation.js`):**
   - Fields: `studentId` (ref `User`), `roomId` (ref `Room`), `hostelId` (ref `Hostel`), `status` (`active|vacated`), `allocatedAt` (Date), `currentSemester` (number), `totalSemesters` (number), `admissionYear` (number), `courseName` (string), `semesterStartDate` (Date), `semesterEndDate` (Date), `renewalWindowStart` (Date), `renewalWindowEnd` (Date), `renewalStatus` (`not_due|due|paid|overdue|vacated`), `lastRenewedAt` (Date), `autoVacatedReason` (string), `vacatedAt` (Date).

6. **RoomRequest (`RoomRequest.js`):**
   - Fields: `studentId` (ref `User`), `hostelId` (ref `Hostel`), `roomId` (ref `Room`), `roomType` (string), `amount` (number), `status` (`pending|approved|rejected`), `paymentStatus` (`pending|paid`), `requestMode` (`random|specific`), `reviewedBy` (ref `User`), `reviewedAt` (Date), `rejectionReason` (string).

7. **VacateRequest (`VacateRequest.js`):**
   - Fields: `studentId` (ref `User`), `hostelId` (ref `Hostel`), `roomId` (ref `Room`), `reason` (string), `vacateDate` (Date), `status` (`pending|approved|rejected`), `processedBy` (ref `User`), `processedAt` (Date), `remarks` (string).

8. **Complaint (`Complaint.js`):**
   - Fields: `studentId` (ref `User`), `hostelId` (ref `Hostel`), `roomId` (ref `Room`), `category` (`Plumbing|Electrical|Furniture|Cleanliness|Wi-Fi / Internet|AC / Heating|Security|Other`), `title` (string), `urgency` (`normal|urgent`), `description` (string), `status` (`pending|in_progress|resolved`), `assignedTo` (ref `User`), `remark` (string), `resolvedAt` (Date).

9. **MessMenu (`MessMenu.js`):**
   - Fields: `day` (`Monday` - `Sunday`), `meals` with `breakfast`, `lunch`, `snacks`, `dinner` subdocuments containing `items` (array of strings) and `time` range string.

10. **MessPlan (`MessPlan.js`):**
    - Fields: `name` (string), `description` (string), `durationInDays` (number), `price` (number), `isActive` (boolean).

11. **MessSubscription (`MessSubscription.js`):**
    - Fields: `studentId` (ref `User`), `planId` (ref `MessPlan`), `startDate` (Date), `endDate` (Date), `status` (`active|expired|cancelled|refund_pending|refund_approved`), `refund` subdocument with `requested` (bool), `approved` (bool), `amount` (number), `transferReference` (string).

12. **Payment (`Payment.js`):**
    - Fields: `userId` (ref `User`), `type` (`hostel|mess|room_request|other`), `amount` (number), `orderId` (Razorpay order ID), `paymentId` (Razorpay payment ID), `purpose` (string), `subscriptionId` (ref `RoomRequest`), `allocationId` (ref `RoomAllocation`), `billingCycleKey` (string), `status` (`success|failed|pending|refunded`), `failureReason` (string), `refundedAt` (Date).

13. **Notification (`Notification.js`):**
    - Fields: `userId` (ref `User`), `message` (string), `type` (string), `sentBy` (ref `User`), `notificationBatchId` (string), `targetType` (`all|subscription|users`), `targetUsers` (array of refs), `targetPlanId` (ref `MessPlan`), `isRead` (boolean), `isDeleted` (boolean), `deletedAt` (Date).

14. **AcademicSettings (`AcademicSettings.js`):**
    - Fields: `renewalWindowDays` (number, default 7), `courses` array containing `name`, `totalSemesters`, `oddSemesterStartDate`, `evenSemesterStartDate`, `isActive`.

---

## 6. BACKEND API ROUTE DIRECTORY

| Method | Endpoint | Protection / Roles | Controller Function | Description |
|---|---|---|---|---|
| **POST** | `/api/v1/auth/register` | Public | `registerUser` | Student self-registration with academic validation |
| **POST** | `/api/v1/auth/login` | Public | `loginUser` | JWT authentication and cookie generation |
| **POST** | `/api/v1/auth/google` | Public | `googleLogin` | Google OAuth token verification and login |
| **POST** | `/api/v1/auth/refresh` | Public | `refreshToken` | Re-issues access token using valid refresh token |
| **POST** | `/api/v1/auth/forgot-password`| Public | `forgotPassword` | Generates 6-digit OTP and emails student |
| **POST** | `/api/v1/auth/reset-password` | Public | `resetPassword` | Validates OTP and updates password |
| **GET** | `/api/v1/auth/me` | Authenticated | `getMe` | Returns authenticated user profile |
| **POST** | `/api/v1/auth/logout` | Authenticated | `logout` | Clears authentication cookies |
| **PUT** | `/api/v1/auth/profile` | Authenticated | `updateProfile` | Updates profile and emergency contact details |
| **GET** | `/api/v1/user/profile` | Authenticated | `getProfile` | Retrieves user profile entity |
| **GET** | `/api/v1/user/student/dashboard`| Student | Inline in `userRoutes` | Aggregates room, mess, roommates, dues, renewal |
| **GET** | `/api/v1/hostels` | Authenticated | `getHostels` | Lists hostels with populated blocks and synced rooms |
| **POST** | `/api/v1/hostels` | Hostel Admin | `createHostel` | Creates hostel, blocks, and initial rooms |
| **GET** | `/api/v1/hostels/:id` | Authenticated | `getHostelById` | Retrieves individual hostel details |
| **PUT** | `/api/v1/hostels/:id` | Hostel Admin | `updateHostel` | Updates hostel metadata |
| **DELETE** | `/api/v1/hostels/:id` | Hostel Admin | `deleteHostel` | Deletes hostel and associated blocks/rooms |
| **POST** | `/api/v1/hostels/assign-warden` | Hostel Admin | `assignWarden` | Assigns a warden to a hostel |
| **GET** | `/api/v1/hostels/academic-settings` | Authenticated | `getPublicAcademicSettings`| Fetches active course settings |
| **PUT** | `/api/v1/hostels/academic-settings` | Hostel Admin | `updateAcademicSettings`| Updates academic semester dates and window |
| **POST** | `/api/v1/rooms` | Hostel Admin | `createRoom` | Adds an individual room to a block |
| **GET** | `/api/v1/rooms/:id` | Authenticated | `getRoom` | Retrieves room information |
| **PUT** | `/api/v1/rooms/:id` | Hostel Admin | `updateRoom` | Updates room capacity, pricing, status |
| **DELETE** | `/api/v1/rooms/:id` | Hostel Admin | `deleteRoom` | Removes room from inventory |
| **POST** | `/api/v1/rooms/:id/allocate` | Hostel Admin | `allocateRoom` | Directly assigns a student to a room |
| **POST** | `/api/v1/rooms/:id/vacate` | Hostel Admin | `vacateRoom` | Directly vacates a student from a room |
| **GET** | `/api/v1/room-requests/available` | Student | `getAvailableRooms` | Finds available rooms matching student gender/course |
| **POST** | `/api/v1/room-requests` | Student | `createRoomRequest` | Submits specific or random room application |
| **GET** | `/api/v1/room-requests/me` | Student | `getMyRoomRequest` | Fetches student's latest room application |
| **GET** | `/api/v1/room-requests/warden` | Warden | `getWardenRoomRequests`| Lists pending room applications for warden's hostel |
| **PUT** | `/api/v1/room-requests/:id/review`| Warden | `reviewRoomRequest` | Approves or rejects room application |
| **POST** | `/api/v1/vacate-requests` | Student | `requestVacate` | Submits room vacating request |
| **GET** | `/api/v1/vacate-requests/me` | Student | `getMyVacateRequest` | Retrieves student's active vacate request |
| **GET** | `/api/v1/vacate-requests/hostel-admin`| Hostel Admin, Warden | `getHostelAdminVacateRequests` | Lists pending vacate requests |
| **PUT** | `/api/v1/vacate-requests/:id/approve`| Hostel Admin, Warden | `approveVacate` | Approves vacate, frees room bed, updates status |
| **PUT** | `/api/v1/vacate-requests/:id/reject` | Hostel Admin, Warden | `rejectVacate` | Rejects vacate application with remarks |
| **POST** | `/api/v1/complaints` | Student | `createComplaint` | Registers complaint, emits Socket.IO alert |
| **GET** | `/api/v1/complaints` | Authenticated | `getComplaints` | Role-filtered complaints list |
| **GET** | `/api/v1/complaints/:id` | Authenticated | `getComplaintById` | Retrieves individual complaint ticket |
| **PATCH** | `/api/v1/complaints/:id/status` | Warden, Admin | `updateComplaintStatus`| Updates complaint status (pending -> in_progress) |
| **PUT** | `/api/v1/complaints/:id/resolve` | Warden, Admin | `resolveComplaint` | Resolves complaint with remarks, emits Socket |
| **DELETE** | `/api/v1/complaints/:id` | Hostel Admin | `deleteComplaint` | Deletes complaint record |
| **GET** | `/api/v1/mess/plans` | Authenticated | `getAllMessPlans` | Lists all active mess subscription plans |
| **POST** | `/api/v1/mess/plans` | Mess Admin | `createMessPlan` | Creates a new meal plan |
| **PUT** | `/api/v1/mess/plans/:id` | Mess Admin | `updateMessPlan` | Updates meal plan pricing or duration |
| **DELETE** | `/api/v1/mess/plans/:id` | Mess Admin | `deleteMessPlan` | Removes meal plan |
| **POST** | `/api/v1/mess/order` | Student | `createMessOrder` | Generates Razorpay order for mess plan |
| **POST** | `/api/v1/mess/verify` | Student | `verifyMessPayment` | Verifies signature and activates mess subscription |
| **GET** | `/api/v1/mess/subscription/me`| Student | `getMySubscription` | Retrieves student active mess subscription |
| **POST** | `/api/v1/refund/request` | Student | `requestRefund` | Submits refund and plan cancellation request |
| **POST** | `/api/v1/mess/subscription/renew` | Student | `renewSubscription` | Extends subscription duration |
| **GET** | `/api/v1/mess/subscriptions` | Mess Admin | `getSubscriptions` | Lists subscribers with status and refund filters |
| **PATCH** | `/api/v1/refund/approve/:id` | Mess Admin | `approveRefund` | Approves refund and cancels subscription |
| **PATCH** | `/api/v1/refund/reject/:id` | Mess Admin | `rejectRefund` | Rejects refund request |
| **GET** | `/api/v1/mess/menu` | Authenticated | `getMenu` | Retrieves weekly 7-day 4-meal menu schedule |
| **PUT** | `/api/v1/mess/menu` | Mess Admin | `updateMenu` | Updates weekly menu items and timings |
| **POST** | `/api/v1/payments/order` | Student | `createOrder` | Generates Razorpay order for hostel room / renewal |
| **GET** | `/api/v1/payments/key` | Student | `getRazorpayKey` | Dispatches public Razorpay Key ID |
| **POST** | `/api/v1/payments/verify` | Student | `verifyPayment` | Verifies signature, updates allocation/payment status |
| **POST** | `/api/v1/payments/fail` | Student | `markPaymentFailed` | Records payment failure audit log |
| **GET** | `/api/v1/payments/history` | Student | `getPaymentHistory` | Retrieves student transaction receipts |
| **GET** | `/api/v1/admin/payments` | Hostel Admin | `getAllPayments` | Comprehensive payment log with KPI cards |
| **POST** | `/api/v1/payments/refund/:id`| Hostel Admin | `refundPayment` | Initiates payment refund |
| **GET** | `/api/v1/notifications` | Authenticated | `getNotifications` | Retrieves unread and recent personal notifications |
| **PUT** | `/api/v1/notifications/:id/read` | Authenticated | `markRead` | Marks single notification as read |
| **PUT** | `/api/v1/notifications/read-all`| Authenticated | `markAllRead` | Marks all user notifications as read |
| **DELETE** | `/api/v1/notifications/:id` | Authenticated | `deleteNotification` | Soft-deletes notification |
| **POST** | `/api/v1/notifications/send` | Warden, Mess Admin | `sendNotificationToStudents`| Sends targeted push notifications to students |
| **POST** | `/api/v1/admin/notifications/broadcast` | Hostel Admin | `broadcastNotification`| Broadcasts announcement to all students |
| **GET** | `/api/v1/reports/dashboard/admin` | Hostel Admin | `adminDashboard` | Aggregates campus occupancy, revenue, complaints |
| **GET** | `/api/v1/warden/dashboard` | Warden | `wardenDashboard` | Aggregates warden occupancy, room requests, complaints |
| **GET** | `/api/v1/mess/dashboard` | Mess Admin | `getMessAdminDashboardStats`| Aggregates mess revenue, active plans, refunds |
| **GET** | `/api/v1/reports/occupancy` | Hostel Admin | `occupancyReport` | Detailed occupancy breakdown by hostel/block |
| **GET** | `/api/v1/reports/revenue` | Hostel Admin | `paymentReport` | Monthly financial revenue aggregations |
| **GET** | `/api/v1/reports/complaints` | Hostel Admin | `complaintReport` | Complaint resolution performance and metrics |
| **GET** | `/api/v1/reports/mess` | Hostel Admin | `messReport` | Campus mess plan adoption and revenue metrics |
| **GET** | `/api/v1/reports/students` | Hostel Admin | `hostelStudentsReport`| Student residential rosters with payment status |
| **GET** | `/api/v1/reports/warden/students` | Warden | `wardenHostelStudentsReport`| Assigned hostel student rosters |
| **POST** | `/api/v1/support/contact` | Public | `submitContactMessage`| Public contact form submission |
| **POST** | `/api/v1/support/subscribe` | Public | `subscribeNewsletter`| Public newsletter subscription |

---

## 7. REALTIME COMMUNICATION (SOCKET.IO)

Hostezy leverages Socket.IO 4.8 on the backend and frontend for real-time synchronization:
- **Server Hub (`backend/server.js`):** Initializes Socket.IO server wrapped around the Node HTTP server. On connection, listens for `socket.on("join", (userId))` and joins client sockets into personal rooms matching their MongoDB user ID string (`socket.join(room)`).
- **Targeted Notifications:** The notification emitter (`notificationService.js`) calls `io.to(room).emit("new_notification", notificationData)`. If `userId` is omitted, broadcasts across the entire connection pool.
- **Complaint Synchronization:** In `complaintController.js`, any state change (`createComplaint`, `updateComplaintStatus`, `resolveComplaint`) triggers `io.emit("warden_update", { source: "complaint", at: timestamp })`.
- **Client Receivers:**
  - `WardenDashboard.jsx` listens on `warden_update` and automatically performs background cache invalidation and silent dashboard re-fetching.
  - `StudentNotifications.jsx`, `WardenNotifications.jsx`, and `MessNotifications.jsx` listen on `new_notification` and `delete_notification` to dynamically prepend newly received alerts and update unread notification counters without page refreshes.

---

## 8. PAYMENT PROCESSING (RAZORPAY)

1. **Order Initiation:** Student invokes either `/api/v1/payments/order` (for hostel admission or semester renewal dues) or `/api/v1/mess/order` (for mess plans).
2. **Gateway Order Generation:** The backend calls Razorpay SDK `razorpay.orders.create({ amount: amountInPaise, currency: "INR", receipt: ... })`.
3. **Transaction Logging:** The backend saves a `Payment` document with status `"pending"`, recording the Razorpay `orderId`.
4. **Client-Side Checkout:** The frontend receives the `orderId` and launches the official Razorpay Checkout modal with institutional branding.
5. **HMAC Signature Verification:** Upon payment completion in the Razorpay modal, the frontend sends `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature` to `/api/v1/payments/verify` or `/api/v1/mess/verify`. The backend executes cryptographic verification using Node's native `crypto.createHmac("sha256", process.env.RAZORPAY_KEY_SECRET)`:
   ```javascript
   const expectedSignature = crypto
     .createHmac("sha256", process.env.RAZORPAY_KEY_SECRET)
     .update(`${orderId}|${paymentId}`)
     .digest("hex");
   ```
6. **State Finalization:** If signatures match, the payment status transitions to `"success"`, the student's room allocation or mess subscription is activated, and in-app and email confirmation receipts are dispatched.

---

## 9. EXISTING VS. MISSING FUNCTIONALITY ANALYSIS

To ensure total accuracy for academic evaluation, the codebase was inspected against all intended feature sets:

### Verified Existing Functionality
- Full dual-token JWT authentication with httpOnly cookie storage, silent token refreshing, and OTP-based password recovery.
- Role-based route guarding across 4 roles (Student, Warden, Hostel Admin, Mess Admin).
- Hostel, block, and room inventory builder with floor, capacity, pricing, and gender constraints.
- Real-time room occupancy synchronization against active allocations (`occupiedCount`).
- Student room application workflows supporting both specific room selection and automated random placement based on gender compatibility.
- Warden room request review queue (approve, reject with reasons).
- Vacate request workflow with warden/admin multi-level review and automatic room capacity recovery.
- Automated semester room renewal lifecycle cron (`roomRenewalService.js`) checking academic calendar end dates, generating renewal windows, and auto-vacating expired allocations.
- Student complaint ticketing with category tagging, urgency flags, warden assignment, resolution remarks, and Socket.IO real-time notification to wardens.
- Mess plan management (creation, pricing, durations) and weekly 7-day 4-meal menu scheduling.
- Student mess subscription purchasing and plan renewal with Razorpay integration.
- Mess subscription refund request and cancellation workflow with admin approval/rejection.
- Role-specific analytical dashboards (Hostel Admin, Warden, Mess Admin, Student) with Recharts charts.
- Notification dispatch engine supporting system notifications, broadcast announcements, and targeted student pushes.
- Client-side CSV export of mess refund records in `MessReports.jsx`.

### Verified Incomplete or Missing Functionality
- **Daily Meal Attendance Tracking:** Claimed in some overview text, but **NOT implemented**. No schema, controller, or UI exists for scanning or marking daily student breakfast/lunch/dinner attendance.
- **Razorpay Webhooks:** Webhook receivers (`/api/v1/payments/webhook`) are **NOT implemented**. Payment verification relies exclusively on client-initiated HMAC signature verification.
- **Server-Side PDF/Excel Export:** Reports display rich interactive SVG charts and tables, but server-side binary PDF or Excel document generation is **NOT implemented** (only client-side CSV string generation exists in `MessReports.jsx`).
- **Dedicated Room-to-Room Transfer Workflow:** No dedicated single-step transfer API exists; students achieve reallocation by vacating and submitting a new room request.
- **System Admin / Account Deactivation Management:** The `User` model contains an `isActive` boolean enforced during room application and payment, but there is no dedicated administrative UI or API endpoint to toggle user activation/deactivation.

---

## 10. INTER-MODULE DEPENDENCY MATRIX

```
+---------------------------------------------------------------------------------------+
| Core Module       | Depends On                        | Depended On By               |
+-------------------+-----------------------------------+-------------------------------+
| Auth & User       | User Model, AcademicPolicyService | All Modules (Token & Identity)|
| Hostel & Rooms    | Hostel, Block, Room, User Models  | Room Requests, Allocations    |
| Room Allocation   | Room, Hostel, User, AcademicPolicy| Payments, Dashboard, Vacate   |
| Room Requests     | Room, Hostel, User Models         | Warden Dashboard, Payments    |
| Complaints        | RoomAllocation, Hostel, Socket.IO | Warden Dashboard, Student UI  |
| Mess Management   | MessPlan, MessMenu, Razorpay      | Subscriptions, Mess Dashboard |
| Payments          | Razorpay, RoomAllocation, Subscrip| Student Dashboard, Admin KPIs |
| Notifications     | Socket.IO, Nodemailer, User Model | All Workflows (Event alerts)  |
| Reports & Analytics| MongoDB Aggregation on all models | Executive Dashboards          |
+---------------------------------------------------------------------------------------+
```

---

*Analysis verified and compiled directly from raw source code across `backend/src/`, `frontend/src/`, and `tests/`.*

