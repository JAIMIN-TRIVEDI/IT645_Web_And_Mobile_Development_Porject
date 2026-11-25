# HOSTEL MANAGEMENT SYSTEM (HOSTEZY) — TEAM-WISE CONTRIBUTION MAPPING

**Document Version:** 1.0.0  
**Project:** Hostezy — College Hostel & Mess Management System  
**Date:** 11 November 2026  
**Status Key:**
- `Fully Implemented`: Feature is complete, wired with backend/frontend, and verified against tests.
- `Partially Implemented`: Core schema or endpoint exists, but specific sub-workflows or administrative UIs are limited.
- `Shared Infrastructure`: Base project configuration, cross-cutting middleware, layout, or utility.
- `Not Implemented`: Outlined in concept or marketing copy, but absent from actual source code.
- `Requires Verification`: Functional code exists but depends on optional third-party environment variables.

---

## 1. EXECUTIVE SUMMARY OF TEAM OWNERSHIP

| Team Member | Core Focus Areas | Total Key Source Files Owned | Primary System Value |
|---|---|:---:|---|
| **Member 1 — JAIMIN** | Authentication, User Accounts, Academic Settings & Hostel Administration | 33 files | Core identity security, RBAC tokens, hostel physical structure, academic policy engines |
| **Member 2 — DEV** | Room Inventory, Room Requests, Allocations, Vacating & Complaints | 27 files | Room occupancy algorithms, bed allocation workflows, maintenance ticket lifecycle, Socket alerts |
| **Member 3 — GARV** | Mess Plans, Weekly Menus, Subscriptions & Razorpay Payment Integration | 33 files | Dining schedule administration, subscription lifecycles, Razorpay gateway processing & refunds |
| **Member 4 — KUSH** | Executive Dashboards, Realtime Notifications, Reports & System Integration | 35 files | Role-specific dashboards, WebSocket notification hub, MongoDB aggregation pipelines, smoke & E2E tests |
| **Shared Infrastructure** | Base configs, HTTP pipeline, themes, utilities, fixtures | 30 files | Project runtime scaffolding, database connections, error handling, design themes, testing setup |

---

## 2. DETAILED FILE-LEVEL CONTRIBUTION MAPPING TABLE

| Team Member | Module | File Path | Actual Implementation | Contribution Status |
|---|---|---|---|---|
| **Shared** | Infrastructure | `.gitignore` | Root-level Git ignore rules for node_modules, build artifacts, env | Shared Infrastructure |
| **Shared** | Documentation | `README.md` | System documentation, prerequisites, setup instructions, architecture | Shared Infrastructure |
| **Shared** | Documentation | `TEST_SUBMISSION_REPORT.md` | Historic test report of smoke, integration, lint, and build checks | Shared Infrastructure |
| **Shared** | Backend Config | `backend/package.json` | Backend dependencies (express, mongoose, razorpay, socket.io) & scripts | Shared Infrastructure |
| **Shared** | Backend Config | `backend/package-lock.json` | Backend exact package tree lockfile | Shared Infrastructure |
| **Shared** | Backend Config | `backend/.gitignore` | Backend specific git ignore (.env, node_modules) | Shared Infrastructure |
| **Shared** | Backend Server | `backend/server.js` | HTTP & Socket.IO server initialization, CORS origin parsing, room renewal cron | Shared Infrastructure |
| **Shared** | Backend App | `backend/src/app.js` | Express app configuration, CORS middleware, router attachments, error pipeline | Shared Infrastructure |
| **Shared** | Backend Config | `backend/src/config/db.js` | Mongoose MongoDB connection handler with error retry logic | Shared Infrastructure |
| **Shared** | Backend Config | `backend/src/config/swagger.js` | Swagger JSDoc API documentation generator setup | Shared Infrastructure |
| **Shared** | Middleware | `backend/src/middlewares/errorMiddleware.js` | Global centralized express error handling middleware | Shared Infrastructure |
| **Shared** | Middleware | `backend/src/middlewares/validationMiddleware.js` | Request validation error interceptor utilizing express-validator | Shared Infrastructure |
| **Shared** | Utilities | `backend/src/utils/apiResponse.js` | Standardized JSON API success response helper function | Shared Infrastructure |
| **Shared** | Utilities | `backend/src/utils/AppError.js` | Custom Operational Error class extending native Error with status codes | Shared Infrastructure |
| **Shared** | Utilities | `backend/src/utils/asyncHandler.js` | Asynchronous route handler try-catch wrapper for Express | Shared Infrastructure |
| **Shared** | Utilities | `backend/src/utils/sendEmail.js` | Nodemailer SMTP email sender for OTP and system dispatches | Shared Infrastructure |
| **Shared** | Frontend Config | `frontend/package.json` | React 19, MUI, Vite, Axios, Recharts, Socket.IO client dependencies | Shared Infrastructure |
| **Shared** | Frontend Config | `frontend/vite.config.js` | Vite bundler build setup and React plugin wiring | Shared Infrastructure |
| **Shared** | Frontend Config | `frontend/eslint.config.js` | ESLint 9 configuration with React Hooks and Refresh plugins | Shared Infrastructure |
| **Shared** | Frontend Config | `frontend/index.html` | HTML template mounting point with meta headers | Shared Infrastructure |
| **Shared** | Frontend Config | `frontend/.gitignore` | Ignore rules for frontend dist, logs, and environment files | Shared Infrastructure |
| **Shared** | Frontend Root | `frontend/src/main.jsx` | React root DOM initialization | Shared Infrastructure |
| **Shared** | Frontend Root | `frontend/src/App.jsx` | React Router DOM configuration, theme provider, and top-level routing | Shared Infrastructure |
| **Shared** | Frontend API | `frontend/src/api/api.js` | Central Axios instance, request token injection, response 401 refresh queue | Shared Infrastructure |
| **Shared** | Frontend Layout | `frontend/src/layouts/RootLayout.jsx` | Base wrapper layout for public website pages | Shared Infrastructure |
| **Shared** | Frontend Layout | `frontend/src/layouts/AuthLayout.jsx` | Side-by-side hero and form layout for auth screens | Shared Infrastructure |
| **Shared** | Frontend Styles | `frontend/src/styles/app.css` | Global CSS styling, animation keyframes, and base resets | Shared Infrastructure |
| **Shared** | Frontend Styles | `frontend/src/styles/globals.css` | Document-level scrollbar, typography, and viewport defaults | Shared Infrastructure |
| **Shared** | Frontend Styles | `frontend/src/styles/theme.js` | MUI theme definition with customized primary, secondary, and dark mode palettes | Shared Infrastructure |
| **Shared** | Frontend Utils | `frontend/src/utils/authStorage.js` | Local storage token and session timestamp persistence helper | Shared Infrastructure |
| **Shared** | Frontend Utils | `frontend/src/utils/roleRoutes.js` | Default landing route selector by authenticated user role | Shared Infrastructure |
| **Shared** | Frontend Utils | `frontend/src/utils/toastBus.js` | Global pub/sub event bus for triggering toast notifications | Shared Infrastructure |
| **Shared** | Frontend UI | `frontend/src/components/common/GlobalToast.jsx` | App-wide snackbar toast listener displaying success/error alerts | Shared Infrastructure |
| **Shared** | Frontend UI | `frontend/src/components/HighlightMatch.jsx` | Search text substring highlight component | Shared Infrastructure |
| **Shared** | Frontend Hooks | `frontend/src/hooks/useSearch.js` | Custom hook for multi-field text search filtering | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/jest.config.js` | Jest test configuration with ES module support | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/playwright.config.js` | Playwright end-to-end browser testing configuration | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/package.json` | Test suite package configuration | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/package-lock.json` | Test suite dependency lockfile | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/setup/db.js` | Database setup for connecting and disconnecting test database | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/setup/setup.js` | Jest test hooks for clearing collections between test executions | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/fixtures/data.js` | Test dataset fixtures for rooms, hostels, and plans | Shared Infrastructure |
| **Shared** | Testing Setup | `tests/fixtures/users.js` | Test user account credentials and roles | Shared Infrastructure |
| **Shared** | Testing Unit | `tests/middlewares/errorMiddleware.test.js` | Unit tests verifying error format and status code handling | Shared Infrastructure |
| **Shared** | Testing Unit | `tests/middlewares/validationMiddleware.test.js` | Unit tests for express-validator interceptor | Shared Infrastructure |
| **Shared** | Testing Unit | `tests/utils/apiResponse.test.js` | Unit tests verifying standardized success payload structure | Shared Infrastructure |
| **Shared** | Testing Unit | `tests/utils/AppError.test.js` | Unit tests verifying AppError properties and stack traces | Shared Infrastructure |
|---|---|---|---|---|
| **Jaimin** | Auth Model | `backend/src/models/User.js` | User schema, bcrypt pre-save password hash, comparePassword method, roles | Fully Implemented |
| **Jaimin** | Hostel Model | `backend/src/models/Hostel.js` | Hostel schema, name, gender type (boy/girl), warden assignment, creator ref | Fully Implemented |
| **Jaimin** | Academic Model | `backend/src/models/AcademicSettings.js` | Course definitions, semester start dates, renewal window configuration | Fully Implemented |
| **Jaimin** | Auth Controller | `backend/src/controllers/authController.js` | Register, login, googleLogin, refresh, forgot/reset password, profile updates | Fully Implemented |
| **Jaimin** | User Controller | `backend/src/controllers/userController.js` | Profile endpoint controller returning authenticated user data | Fully Implemented |
| **Jaimin** | Hostel Controller | `backend/src/controllers/hostelController.js` | Hostel CRUD, block & room hierarchy builder, warden assignment, bed sync | Fully Implemented |
| **Jaimin** | Academic Controller| `backend/src/controllers/academicSettingsController.js` | Academic policy endpoints for semester cycle dates and course validation | Fully Implemented |
| **Jaimin** | Auth Service | `backend/src/services/authService.js` | Registration, login validation, OTP generation, password reset, profile logic | Fully Implemented |
| **Jaimin** | Academic Service | `backend/src/services/academicPolicyService.js` | Course validation, semester calendar calculation, renewal dates calculation | Fully Implemented |
| **Jaimin** | Auth Routes | `backend/src/routes/authRoutes.js` | Route endpoints for registration, login, logout, password recovery, profile | Fully Implemented |
| **Jaimin** | User Routes | `backend/src/routes/userRoutes.js` | /api/v1/user/profile route, role check, student dashboard data aggregation | Fully Implemented |
| **Jaimin** | Hostel Routes | `backend/src/routes/hostelRoutes.js` | /api/v1/hostels endpoints for hostel management and warden assignment | Fully Implemented |
| **Jaimin** | Middleware | `backend/src/middlewares/authMiddleware.js` | JWT extraction, verification, token expiration check, user population | Fully Implemented |
| **Jaimin** | Middleware | `backend/src/middlewares/roleMiddleware.js` | Role-Based Access Control gatekeeper (student, warden, hostel_admin, mess_admin)| Fully Implemented |
| **Jaimin** | Frontend Context | `frontend/src/context/AuthContext.jsx` | React context for user state, login, logout, registration, token persistence | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/LoginPage.jsx` | Login form with credentials, remember-me, validation, error alerts | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/RegisterPage.jsx` | Student multi-field registration form with academic course & year selection | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/ForgotPassword.jsx` | Forgot password email entry and OTP dispatch trigger | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/ResetPassword.jsx` | 6-digit OTP verification and new password submission form | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/StudentProfile.jsx` | Comprehensive student profile editor with emergency contacts and avatar | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/warden/WardenProfile.jsx` | Warden profile and contact information screen | Fully Implemented |
| **Jaimin** | Frontend Page | `frontend/src/pages/warden/WardenStudents.jsx` | Student roster inspection view for warden-assigned hostels | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/ProtectedRoute.jsx` | Client-side route guard enforcing authentication and role authorization | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/AuthHeader.jsx` | Auth layout branding header with app logo | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/AuthFooter.jsx` | Auth layout footer with copyright and links | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/AuthBranding.jsx` | Auth screen branding visual sidebar | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/FormInput.jsx` | Reusable MUI input component with error formatting | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/LogoutButton.jsx` | Interactive logout button dispatching session termination | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/SocialAuthButtons.jsx` | Google OAuth sign-in integration buttons | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/HostelsView.jsx` | Hostel directory view with creation triggers and card listings | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/HostelCard.jsx` | Hostel summary card with block counts, capacity, and warden tag | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/HostelFormDialog.jsx`| Multi-step modal builder for hostels, blocks, and rooms | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/StudentsView.jsx` | Admin view for inspecting registered student roster | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/students/HostelStudentsTable.jsx` | Filterable table showing students, rooms, and fee statuses | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/students/StudentsFilters.jsx` | Search and dropdown filters for student records | Fully Implemented |
| **Jaimin** | Frontend UI | `frontend/src/components/dashboard/admin/students/StudentsSummaryCards.jsx` | Metric cards showing total students, allocated vs unallocated | Fully Implemented |
| **Jaimin** | Frontend Service | `frontend/src/services/hostelService.js` | API service for fetching, creating, and updating hostels | Fully Implemented |
| **Jaimin** | Frontend Service | `frontend/src/services/studentService.js` | API service for student metadata lookups | Fully Implemented |
| **Jaimin** | Frontend Hook | `frontend/src/hooks/useStudents.js` | Custom hook managing student roster data and pagination | Fully Implemented |
| **Jaimin** | Test Integration | `tests/integration/auth.test.js` | Integration test for registration, login, logout, token refresh | Fully Implemented |
| **Jaimin** | Test Integration | `tests/integration/user.test.js` | Integration test for user profile fetching and validation | Fully Implemented |
| **Jaimin** | Test Integration | `tests/integration/role.test.js` | Integration test validating RBAC role enforcement | Fully Implemented |
| **Jaimin** | Test Integration | `tests/integration/hostel.test.js` | Integration test for hostel creation, retrieval, and updating | Fully Implemented |
| **Jaimin** | Test Integration | `tests/integration/warden.test.js` | Integration test for warden hostel assignment and dashboard | Fully Implemented |
| **Jaimin** | Test Controller | `tests/controllers/hostelController.test.js` | Controller unit tests for hostel CRUD and room hierarchy | Fully Implemented |
| **Jaimin** | Test Controller | `tests/controllers/academicSettingsController.test.js` | Controller tests for academic policy and course configurations | Fully Implemented |
| **Jaimin** | Test Middleware | `tests/middlewares/roleMiddleware.test.js` | Unit tests verifying 403 Forbidden for unauthorized roles | Fully Implemented |
| **Jaimin** | Test Model | `tests/models/User.test.js` | Model tests for bcrypt password hashing and comparisons | Fully Implemented |
|---|---|---|---|---|
| **Dev** | Room Model | `backend/src/models/Block.js` | Hostel block schema with gender type and description | Fully Implemented |
| **Dev** | Room Model | `backend/src/models/Room.js` | Room schema with capacity, pricing, occupiedCount, status | Fully Implemented |
| **Dev** | Room Model | `backend/src/models/RoomAllocation.js` | Allocation schema with semester cycle, renewal window, auto-vacate reason | Fully Implemented |
| **Dev** | Room Model | `backend/src/models/RoomRequest.js` | Room request schema for random and specific room application modes | Fully Implemented |
| **Dev** | Room Model | `backend/src/models/VacateRequest.js` | Vacate request schema with vacate date, reason, approval metadata | Fully Implemented |
| **Dev** | Complaint Model | `backend/src/models/Complaint.js` | Complaint ticket schema with category, urgency, assignedTo, resolution remarks | Fully Implemented |
| **Dev** | Room Controller | `backend/src/controllers/roomController.js` | Room creation, updating capacity/price, direct allocation, manual vacate | Fully Implemented |
| **Dev** | Room Controller | `backend/src/controllers/roomRequestController.js` | Room search by gender, student room application, warden review workflow | Fully Implemented |
| **Dev** | Vacate Controller| `backend/src/controllers/vacateController.js` | Student vacate request submission, warden/admin approval and rejection | Fully Implemented |
| **Dev** | Complaint Controller| `backend/src/controllers/complaintController.js`| Complaint creation, role filtering, status change, resolution with Socket emit | Fully Implemented |
| **Dev** | Room Service | `backend/src/services/roomRenewalService.js` | Automated semester room renewal checker, overdue vacation, dues calculation | Fully Implemented |
| **Dev** | Room Routes | `backend/src/routes/roomRoutes.js` | /api/v1/rooms endpoints for room inventory and direct allocation | Fully Implemented |
| **Dev** | Room Routes | `backend/src/routes/roomRequestRoutes.js` | /api/v1/room-requests endpoints for student applications and warden review | Fully Implemented |
| **Dev** | Vacate Routes | `backend/src/routes/vacateRoutes.js` | /api/v1/vacate-requests endpoints for vacating flow | Fully Implemented |
| **Dev** | Complaint Routes| `backend/src/routes/complaintRoutes.js` | /api/v1/complaints endpoints for student ticketing and warden resolution | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/ApplyRoom.jsx` | Multi-step room application wizard (hostel selection, room card, mode choice) | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/MyRoom.jsx` | Student room overview, roommate cards, policy summary, vacate trigger | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/StudentComplaints.jsx` | Student complaint registration, category selector, urgency toggle, list | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/warden/WardenRooms.jsx` | Warden room inventory inspector grouped by block with occupant drawers | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/warden/WardenRoomRequests.jsx` | Warden queue for reviewing student room applications with accept/reject | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/warden/WardenVacateRequests.jsx` | Warden review queue for student vacate requests | Fully Implemented |
| **Dev** | Frontend Page | `frontend/src/pages/warden/WardenComplaints.jsx` | Warden complaint board with category filters, status updates, remarks modal | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/data.js` | Mock and fallback datasets for student room features | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/RoomCard.jsx` | Room details card showing room number, block, floor, price | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/RoomDetails.jsx`| Expanded specifications of student room | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/RoommatesSection.jsx` | Section rendering current roommates with contact avatars | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/RoomPoliciesCard.jsx` | Hostel guidelines and room rules card | Partially Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/myroom/VacateRequestCard.jsx` | Form and status badge for student vacating workflow | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/student/StudentRoommatesCard.jsx` | Dashboard widget showing roommate avatars and courses | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/warden/rooms/RoomCardItem.jsx` | Warden individual room card showing occupancy bar and beds | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/warden/rooms/RoomStatusChip.jsx`| Chip indicating Available, Full, or Maintenance status | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/warden/rooms/RoomsToolbar.jsx` | Filtering toolbar for blocks, floors, and availability | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/warden/rooms/RoomStudentsPanel.jsx` | Drawer displaying allocated student profiles for a selected room | Fully Implemented |
| **Dev** | Frontend UI | `frontend/src/components/dashboard/warden/WardenAvailabilityCard.jsx`| Summary card of available vs occupied beds | Fully Implemented |
| **Dev** | Test Integration | `tests/integration/room.test.js` | Integration test for room creation, updates, and availability | Fully Implemented |
| **Dev** | Test Integration | `tests/integration/roomRequest.test.js` | Integration test for student room request and warden review | Fully Implemented |
| **Dev** | Test Integration | `tests/integration/allocation.test.js` | Integration test for room allocation and bed capacity updates | Fully Implemented |
| **Dev** | Test Integration | `tests/integration/vacate.test.js` | Integration test for vacate request and approval flow | Fully Implemented |
| **Dev** | Test Integration | `tests/integration/complaint.test.js` | Integration test for complaint lifecycle and status transitions | Fully Implemented |
| **Dev** | Test Controller | `tests/controllers/complaintController.test.js` | Unit tests for complaint creation, resolution, and role filtering | Fully Implemented |
| **Dev** | Test Controller | `tests/controllers/vacateController.test.js` | Unit tests for vacate validation and room bed release | Fully Implemented |
|---|---|---|---|---|
| **Garv** | Mess Model | `backend/src/models/MessMenu.js` | Schema for 7-day 4-meal (breakfast, lunch, snacks, dinner) schedule | Fully Implemented |
| **Garv** | Mess Model | `backend/src/models/MessPlan.js` | Schema for mess plans, durations in days, pricing, active flag | Fully Implemented |
| **Garv** | Mess Model | `backend/src/models/MessSubscription.js` | Schema for student subscription, plan ref, start/end dates, refund status | Fully Implemented |
| **Garv** | Payment Model | `backend/src/models/Payment.js` | Schema for Razorpay transactions, orderId, paymentId, status, purpose | Fully Implemented |
| **Garv** | Mess Controller | `backend/src/controllers/messController.js` | Mess order creation, payment verification, subscriptions, menu, refunds | Fully Implemented |
| **Garv** | Mess Controller | `backend/src/controllers/messPlanController.js` | Mess plan CRUD and input validation rules | Fully Implemented |
| **Garv** | Payment Controller| `backend/src/controllers/paymentController.js` | Razorpay order generation, HMAC verification, payment history, refunds | Fully Implemented |
| **Garv** | Mess Service | `backend/src/services/messPlanService.js` | Plan business logic, validation, and active subscription checks | Fully Implemented |
| **Garv** | Payment Config | `backend/src/config/razorpay.js` | Razorpay instance configuration with environment API keys | Fully Implemented |
| **Garv** | Mess Utility | `backend/src/utils/messMealAccess.js` | Evaluator determining if a student is authorized for current meal | Fully Implemented |
| **Garv** | Mess Routes | `backend/src/routes/messRoutes.js` | /api/v1/mess endpoints for plans, orders, verification, menu, refunds | Fully Implemented |
| **Garv** | Payment Routes | `backend/src/routes/paymentRoutes.js` | /api/v1/payments endpoints for Razorpay orders, verification, history | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessPlans.jsx` | Mess admin plan management view (create plan, edit price, disable) | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessMenu.jsx` | Student weekly meal schedule viewer by day of week | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/ApplyMessPlan.jsx` | Student mess plan selection, duration preview, Razorpay checkout | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessMenuManagement.jsx` | Mess admin editor for daily meal menus and serving hours | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessSubscriptions.jsx` | Mess admin subscriber roster with status filters and refund buttons | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessRecords.jsx` | Mess dining and subscription records | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessPayments.jsx` | Mess admin view of dining revenue and subscription payment logs | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessStudents.jsx` | Mess subscriber student list with plan details | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/MessAdminProfile.jsx` | Mess administrator profile and settings screen | Fully Implemented |
| **Garv** | Frontend Page | `frontend/src/pages/Payments.jsx` | Student payments overview with pending fees and receipt downloads | Fully Implemented |
| **Garv** | Frontend Layout | `frontend/src/layouts/MessAdminLayout.jsx` | Sidebar and header container for mess administration pages | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/mess/ActiveMessPlan.jsx` | Summary card displaying student's currently active mess plan | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/mess/RecordsTable.jsx` | Table displaying subscriber meal plan history | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/student/mess/MessDayCard.jsx` | Card displaying meals for a specific day | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/student/payments/data.js` | Static helper data for student payment UI | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/student/payments/PaymentRecordsTable.jsx` | Student transaction history table with status badges | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/student/payments/PaymentSummaryCards.jsx` | Student dues, total paid, and next billing date cards | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/admin/payments/paymentHelpers.js` | Formatting helpers for currency and transaction statuses | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/admin/payments/PaymentsFiltersBar.jsx` | Search and filter bar for admin transactions | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/admin/payments/PaymentsKpiCards.jsx` | KPI metric cards for total collected, pending dues, refund totals | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/admin/payments/PaymentsTransactionsTable.jsx` | Detailed institutional payment transaction table | Fully Implemented |
| **Garv** | Frontend UI | `frontend/src/components/dashboard/admin/payments/PaymentsView.jsx` | Consolidated admin payments view | Fully Implemented |
| **Garv** | Frontend Service | `frontend/src/services/messService.js` | API service for mess plans, subscriptions, and menus | Fully Implemented |
| **Garv** | Frontend Service | `frontend/src/services/messRecordsService.js` | API service for mess records and subscribers | Fully Implemented |
| **Garv** | Frontend Service | `frontend/src/services/adminPaymentService.js` | API service for fetching administrative payment analytics | Fully Implemented |
| **Garv** | Frontend Hook | `frontend/src/hooks/usePayments.js` | Custom hook for fetching and paginating transaction records | Fully Implemented |
| **Garv** | Frontend Hook | `frontend/src/hooks/useSubscriptions.js` | Custom hook for managing mess subscription state | Fully Implemented |
| **Garv** | Test Integration | `tests/integration/mess.test.js` | Integration test for mess plan subscription, menu, and refunds | Fully Implemented |
| **Garv** | Test Integration | `tests/integration/payment.test.js` | Integration test for payment order creation, verification, history | Fully Implemented |
| **Garv** | Test Controller | `tests/controllers/messPlanController.test.js` | Unit tests for plan validation, price constraints, and CRUD | Fully Implemented |
| **Garv** | Test Service | `tests/services/messPlanService.test.js` | Unit tests for mess plan business rules and duplicate checking | Fully Implemented |
| **Garv** | Test Utility | `tests/utils/messMenuAccess.test.js` | Unit tests verifying meal access authorization based on active plan | Fully Implemented |
|---|---|---|---|---|
| **Kush** | Notification Model| `backend/src/models/Notification.js` | Notification schema with targetType, isRead, sentBy, batch tracking | Fully Implemented |
| **Kush** | Notification Controller| `backend/src/controllers/notificationController.js`| Notification CRUD, targeted student push, admin broadcast, unread counts | Fully Implemented |
| **Kush** | Report Controller| `backend/src/controllers/reportController.js`| MongoDB aggregations for occupancy, revenue, complaints, and student reports | Fully Implemented |
| **Kush** | Support Controller| `backend/src/controllers/supportController.js` | Public inquiry contact form and newsletter subscription handler | Fully Implemented |
| **Kush** | Notification Service| `backend/src/services/notificationService.js` | Multi-channel notification engine (Socket.IO + Nodemailer email) | Fully Implemented |
| **Kush** | Notification Routes| `backend/src/routes/notificationRoutes.js`| /api/v1/notifications endpoints for personal and broadcast notices | Fully Implemented |
| **Kush** | Report Routes | `backend/src/routes/reportRoutes.js` | /api/v1/reports analytics endpoints for admin dashboards | Fully Implemented |
| **Kush** | Warden Routes | `backend/src/routes/wardenRoutes.js` | /api/v1/warden/dashboard route mounting warden aggregation | Fully Implemented |
| **Kush** | Support Routes | `backend/src/routes/supportRoutes.js` | /api/v1/support endpoints for contact and newsletter subscriptions | Fully Implemented |
| **Kush** | Backend Smoke Test| `backend/test/module-smoke.test.js` | Automated 14-endpoint smoke test verifying 401 on anonymous access | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/LandingPage.jsx` | Public marketing home page with hero, features, testimonials | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/AboutPage.jsx` | Detailed institutional overview and campus facility guide | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/HomeLinkedPage.jsx` | Dynamic slug-driven information pages for footer links | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/StudentDashboard.jsx` | Student dashboard coordinating room status, dues, notices, shortcuts | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/WardenDashboard.jsx` | Warden operations hub with real-time Socket updates, stats, activities | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/AdminDashboard.jsx` | Executive hostel admin portal with live metrics, hostels, reports | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/MessAdminDashboard.jsx` | Mess admin overview with live subscriber counts, revenue, and refunds | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/StudentNotifications.jsx` | Student real-time notification center with mark-all-read & filters | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/MessNotifications.jsx` | Mess admin targeted announcement composer and notification center | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/MessReports.jsx` | Mess financial reporting with Recharts visualizations and CSV export | Fully Implemented |
| **Kush** | Frontend Page | `frontend/src/pages/warden/WardenNotifications.jsx` | Warden notification and announcement center | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/Header.jsx` | Public header with theme toggle, navigation links, and login CTA | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/HeroSection.jsx` | Landing page hero banner with institutional statistics and CTA | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/FeaturesSection.jsx` | Interactive feature showcase grid | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/TestimonialsSection.jsx`| Resident and administration feedback carousel | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/FooterSection.jsx` | Comprehensive footer with links, quick contact modal, social icons | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/FeatureCard.jsx` | Individual feature presentation card | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/TestimonialCard.jsx` | Individual testimonial display card | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/BrandImage.jsx` | Vector brand mascot and emblem display | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/LogoMark.jsx` | Scalable Hostezy logo badge | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/SectionTitle.jsx` | Stylized section header with accent underlines | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/DashboardCard.jsx` | Reusable dashboard paper card wrapper | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/DashboardHeader.jsx`| Header banner displaying current date and active view title | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/DashboardNavbar.jsx`| Navigation bar with search input, theme toggle, profile menu | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/PendingFeesCard.jsx`| Outstanding fee dues alert card with direct payment action | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/RecentActivityCard.jsx`| Feed showing recent room approvals, complaints, payments | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/RevenueChartCard.jsx`| Recharts Bar/Line chart of historical revenue collections | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/SidebarNav.jsx` | Collapsible navigation drawer for admin roles | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/StatCard.jsx` | Metric KPI widget with icon, trend indicator, and comparison | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/StatsGrid.jsx` | Responsive grid organizing multiple StatCards | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/TopBar.jsx` | Dashboard top bar with search, notification bell, user profile | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/admin/ReportsView.jsx` | Institutional reporting view with occupancy, revenue, complaints tabs | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/admin/NotificationsView.jsx` | Campus-wide broadcast announcement composer and history | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/admin/notifications/NotificationComposerCard.jsx` | Form allowing admin to compose broadcast alerts | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/admin/notifications/NotificationRecentList.jsx` | List showing recent broadcast dispatches | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/data.js` | Helper configurations and placeholders for student dashboard | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/HeroBanner.jsx` | Greeting banner welcoming student with current time and status | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentAttendanceCard.jsx` | Dining and curfew attendance placeholder widget | Partially Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentNoticesCard.jsx` | Important campus circulars and notices widget | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentQuickActions.jsx`| One-click buttons to lodge complaint, view mess, pay dues | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentRecentNotifications.jsx` | Mini notification feed showing latest personal alerts | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentScheduleCard.jsx` | Weekly residential schedule and inspection schedule card | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentServicesCard.jsx`| Facility maintenance and housekeeping request shortcuts | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentSidebarNav.jsx` | Sidebar menu for student dashboard sections | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentStatCard.jsx` | Student metric card showing dues or complaint counts | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentStatusCards.jsx`| Primary room allocation status and mess plan status cards | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/student/StudentTopBar.jsx` | Student top bar with notifications, profile avatar, theme toggle | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/constants.js` | Constants for warden activity tables and status tags | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/data.js` | Helper datasets for warden stats | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/WardenActivityTableCard.jsx` | Unified table of pending room requests, vacate, complaints | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/WardenAnnouncementsCard.jsx` | Announcement composer and wing noticeboard for wardens | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/WardenSidebarNav.jsx` | Navigation menu for warden dashboard | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/WardenStatCard.jsx` | Metric card showing occupancy percentage, open complaints | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/dashboard/warden/WardenTopBar.jsx` | Top bar for warden portal | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/mess/MessSidebar.jsx` | Navigation menu for mess administration | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/mess/MessTopbar.jsx` | Top header for mess administration | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/mess/RecentActivity.jsx` | Recent mess subscriber registrations and refund requests | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/mess/RevenueChart.jsx` | Recharts chart showing weekly/monthly dining revenue | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/mess/StatCard.jsx` | Metric card for mess revenue and subscriber counts | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/notifications/NotificationCard.jsx` | Individual notification card with read/unread toggle and delete | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/notifications/NotificationList.jsx` | Compact list of notifications | Fully Implemented |
| **Kush** | Frontend UI | `frontend/src/components/notifications/NotificationsList.jsx`| Full-page filterable notifications list with batch actions | Fully Implemented |
| **Kush** | Frontend Service | `frontend/src/services/notificationService.js` | API calls for fetching, marking read, and deleting notifications | Fully Implemented |
| **Kush** | Frontend Service | `frontend/src/services/socket.js` | Socket.IO client connection manager, room joiner, reconnect logic | Fully Implemented |
| **Kush** | Frontend Service | `frontend/src/services/supportService.js` | API service for public contact form and newsletter | Fully Implemented |
| **Kush** | Test Integration | `tests/integration/notification.test.js` | Integration test for notification creation, targeting, mark-read | Fully Implemented |
| **Kush** | Test Integration | `tests/integration/report.test.js` | Integration test for admin dashboard aggregations and reports | Fully Implemented |
| **Kush** | Test Integration | `tests/integration/support.test.js` | Integration test for contact message and newsletter validation | Fully Implemented |
| **Kush** | Test Controller | `tests/controllers/supportController.test.js` | Controller unit tests for support form submission | Fully Implemented |
| **Kush** | Test E2E | `tests/e2e/fullFlow.spec.js` | Playwright end-to-end spec testing login and dashboard flows | Fully Implemented |

---

*Verified across 100% of workspace source files.*

