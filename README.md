# LeaveSync — Employee Leave & Attendance Management Portal

A full-stack web application built with **React, Node.js, Express, MySQL, and JSON Web Tokens (JWT)** that digitizes daily employee attendance tracking and role-based leave approval workflows.

---

## Key Features

### Employee Role (`EMPLOYEE`)
* **Daily Attendance Punch-In / Punch-Out:** Enforces a single attendance record per day using database-level composite unique constraints and server-side timestamps (`CURDATE()`, `CURTIME()`).
* **Automatic Half-Day Classification:** Calculates shift duration in MySQL (`TIMEDIFF`) upon punch-out and classifies shifts under 4 hours as `HALF_DAY`.
* **Leave Application & Balance Validation:** Validates date ranges and checks available leave balance before submitting `CASUAL`, `SICK`, or `EARNED` leave requests.
* **Live Status Tracking:** Displays real-time leave balance and historical request statuses (`PENDING`, `APPROVED`, `REJECTED`).

### Manager Role (`MANAGER`)
* **Team Leave Queue:** Fetches all employee leave requests joined with employee names and remaining balances via SQL `INNER JOIN`, prioritizing `PENDING` requests at the top.
* **Status Filtering:** Filter requests across `ALL`, `PENDING`, `APPROVED`, and `REJECTED` states.
* **Transactional Approvals:** Approving a request updates `leave_requests.status` and deducts `days_count` from `users.leave_balance` atomically inside an **ACID-compliant MySQL transaction** with row-level locking (`SELECT ... FOR UPDATE`).

---

## Tech Stack

* **Frontend:** HTML5, CSS3 (Grid & Flexbox), JavaScript (ES6+), React (Vite), React Router, Axios
* **Backend:** Node.js, Express.js, JSON (`express.json()`), `bcryptjs`, `jsonwebtoken`
* **Database:** MySQL 8.0 (`mysql2/promise` connection pool)

---

## Project Architecture

```text
leave-attendance-portal/
├── backend/
│   ├── config/
│   │   └── db.js               # MySQL connection pool & startup health check
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT verification & manager RBAC guard
│   ├── routes/
│   │   ├── authRoutes.js       # Register, login, and profile endpoints
│   │   ├── leaveRoutes.js      # Leave submission, JOIN queries, and ACID approvals
│   │   └── attendanceRoutes.js # Check-in, check-out, and daily logs
│   ├── .env                    # Environment configuration (ignored in Git)
│   └── server.js               # Express entry point & error handling
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── AttendanceCard.jsx
│       │   └── LeaveForm.jsx
│       ├── pages/
│       │   ├── Login.jsx
│       │   ├── EmployeeDashboard.jsx
│       │   └── ManagerDashboard.jsx
│       ├── App.jsx             # Protected routes & auth state hydration
│       └── App.css             # Responsive styling
└── schema.sql                  # Normalized 3-table MySQL schema


Database Schema Overview
users: Stores id (PK), name, email (UNIQUE), password_hash, role (EMPLOYEE | MANAGER), and leave_balance (default 20).

attendance: Stores id (PK), user_id (FK → users.id), work_date, check_in, check_out, and status (PRESENT | HALF_DAY), constrained by UNIQUE (user_id, work_date).

leave_requests: Stores id (PK), user_id (FK → users.id), leave_type, start_date, end_date, days_count, reason, status, and reviewed_by (FK → users.id).



REST API EndpointsMethodEndpointAccessDescriptionPOST/api/auth/registerPublicRegisters a new user with a bcrypt-hashed passwordPOST/api/auth/loginPublicAuthenticates credentials and returns a signed JWTGET/api/auth/meAuthenticatedReturns current user profile and live leave balanceGET/api/attendance/todayAuthenticatedRetrieves today's check-in/check-out recordPOST/api/attendance/check-inAuthenticatedRecords daily check-in timestampPATCH/api/attendance/check-outAuthenticatedRecords check-out timestamp and computes shift statusPOST/api/leavesAuthenticatedSubmits a new leave request after balance verificationGET/api/leaves/myAuthenticatedLists the logged-in employee's leave historyGET/api/leaves/allManager OnlyLists all team requests using a SQL INNER JOINPATCH/api/leaves/:id/statusManager OnlyApproves/rejects a request and updates balance via SQL transaction




Backend Setup--
Bash
cd backend
npm install


PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=leave_portal
JWT_SECRET=your_jwt_secret_key


backend server:--------

Bash
node server.js



Frontend Setup
Bash
cd frontend
npm install
npm run dev


Open http://localhost:5173
