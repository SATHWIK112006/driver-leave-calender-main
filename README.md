# 🚐 Driver Leave & Availability Calendar

An enterprise-grade, decoupled **3-Tier Web Application** designed to manage, validate, and track driver leave schedules and availability. Built with a React (Vite) frontend and a Node.js (Express) + SQLite backend, the application features role-based authentication, real-time dashboard metrics, automated validation logic, and comprehensive audit logs.

---

## 🏗️ System Architecture

The application is built on a decoupled 3-tier architecture:

1. **Frontend Layer (Vite + React)**: Client-side interface featuring interactive calendars, management forms, responsive sidebars, and a unified Glassmorphism UI.
2. **API Layer (Node.js + Express)**: A RESTful API that handles authentication, validation, and request routing.
3. **Database Layer (SQLite)**: Relational database storing driver profiles, leave records, user logins, and audit logs.

```mermaid
graph TD
    subgraph Frontend ["Frontend (Vite + React)"]
        LeaveForm["LeaveForm.jsx"]
        Dashboard["Dashboard.jsx"]
        App["App.jsx (State)"]
        CSS["index.css (Glassmorphism)"]
    end

    subgraph API ["Backend API (Node.js + Express)"]
        Server["server.js (Routing)"]
        Auth["JWT Middleware"]
        Validators["Input Validation"]
    end

    subgraph DB ["Database (SQLite)"]
        DBWrapper["db.js (Query Runner)"]
        SQLite[(database.sqlite)]
    end

    LeaveForm -->|1. GET /api/staff_members| Server
    LeaveForm -->|3. POST /api/driver_leave_availability| Server
    Dashboard -->|2. GET /api/driver_leave_availability| Server
    
    Server -->|Router| Validators
    Validators -->|Query Params| DBWrapper
    DBWrapper -->|SQL Execution| SQLite
```

---

## ✨ Key Features

* **📊 Interactive Dashboard Analytics**: Real-time counters showing total active drivers, pending leave requests, current month leave trends, and custom analytical graphs.
* **📅 Driver Leave Form**: Dynamic submission interface checking client-side validations (e.g., ensuring `Start Date < End Date`).
* **👥 Driver Management**: Ability to view and manage registered staff members, license details, preferred vehicles, and registration statuses.
* **🔒 Authentication & Role-Based Access (RBAC)**: Secure access routes separating `Admin` and `Driver` views. Admin users can review and edit status updates (Approve/Reject leaves), whereas drivers can request leaves for their profiles. Passwords are safe with PBKDF2/SHA-512 hashing.
* **📝 Audit Logs**: Comprehensive system audit logs logging database insertions, validation checks, warnings, and permission updates.
* **🎨 Modern Glassmorphism Styling**: Sleek design built from vanilla CSS utilizing HSL color mappings, backdrop-filters, and soft gradients.

---

## 🛠️ Technology Stack

* **Frontend**: React (v18), Vite, Vanilla CSS.
* **Backend**: Node.js, Express, SQLite (`sqlite3` driver).
* **Security & Auth**: JSON Web Tokens (JWT), Cryptographic Hashing (PBKDF2).
* **Automation**: `concurrently` (runs frontend and backend servers together).

---

## 💾 Relational Database Schema

The SQLite schema consists of four key tables:

### 1. `staff_members`
Stores driver profiles, metadata, and licensing info.
* `id` (INTEGER, PK, Auto-increment)
* `Drivers` (TEXT, Unique, Not Null) - Full name of the driver.
* `planned` (TEXT) - Driver license number or contact.
* `leaves` (TEXT) - Vehicle classification preference (e.g. Sedan, SUV).
* `status` (TEXT) - Defaulting to `Active`.

### 2. `driver_leave_availability`
Logs unavailability records and leave schedules.
* `id` (INTEGER, PK, Auto-increment)
* `Drivers` (TEXT, FK references `staff_members.Drivers` ON UPDATE CASCADE)
* `planned` (DATETIME, Not Null) - Leave start time.
* `leaves` (DATETIME, Not Null) - Leave end time.
* `status` (TEXT) - Leave approval state (`Pending`, `Approved`, `Rejected`).
* `unavailability` (TEXT) - Reason code (e.g., Medical, Personal, Maintenance).
* `admin` (TEXT) - Administrator review comments.

### 3. `audit_logs`
Tracks core activities and issues.
* `id` (INTEGER, PK, Auto-increment)
* `Drivers` (TEXT, Not Null) - User triggering the action.
* `planned` (TEXT, Not Null) - Action/Operation type.
* `leaves` (TEXT) - Event logs / messages details.
* `status` (TEXT) - Severity tags (`Info`, `Warning`, `Conflict`).

### 4. `users`
System credentials mapping credentials to roles.
* `id` (INTEGER, PK, Auto-increment)
* `username` (TEXT, Unique, Not Null)
* `password_hash` (TEXT, Not Null) - Salted & PBKDF2-hashed password.
* `role` (TEXT) - Role restriction (`Admin` or `Driver`).
* `driver_id` (INTEGER, FK references `staff_members.id` ON DELETE SET NULL)

---

## 📁 Repository Directory Structure

```
├── backend/                  # API server code
│   ├── db.js                 # SQLite database helper wrapper and database seeding script
│   ├── server.js             # Express application and endpoint routes
│   └── package.json          # Backend dependencies
├── frontend/                 # React UI code
│   ├── src/                  # React source files (App.jsx, components, CSS styles)
│   ├── index.html            # Main entry HTML document
│   ├── vite.config.js        # Vite configurations
│   └── package.json          # Frontend dependencies
├── docs/                     # Architectural, system review, and database documents
├── tests/                    # Postman testing collections for API validation
├── package.json              # Root package running concurrently frontend & backend
└── README.md                 # Project README documentation
```

---

## 🚀 Installation & Local Setup

Ensure you have **Node.js** (v18 or above) installed on your system.

### Step 1: Install Dependencies
Run the following commands in the project root to install the orchestrator and sub-module dependencies:
```bash
# Install root orchestrator (concurrently)
npm install

# Install backend dependencies
npm install --prefix backend

# Install frontend dependencies
npm install --prefix frontend
```

### Step 2: Initialize & Seed Database
Initialize the SQLite database and seed the driver profiles along with the default user logins:
```bash
npm run db:init
```

### Step 3: Run the Application
Start the frontend and backend servers concurrently:
```bash
npm run dev
```
* **Frontend UI**: Launches on [http://localhost:3000](http://localhost:3000)
* **Backend API**: Launches on [http://localhost:5000](http://localhost:5000)

---

## 🔑 Default Credentials

The database seeding scripts create the following accounts for local testing:

### Administrator Account
* **Username**: `admin`
* **Password**: `admin123`

### Driver Accounts
* **Password** (All drivers): `driver123`
* **Usernames**:
  - `bhanu` (Vaddireddy Bhanu Prakash Reddy)
  - `vaishanava` (Pabbathi Vaishanava Reddy)
  - `spoorthi` (Valluri Spoorthi)
  - `ravi` (Ravi Teja)
  - `kiran` (Kiran Kumar)

---

## 📡 REST API Reference

| Endpoint | Method | Role | Description |
| :--- | :--- | :--- | :--- |
| `/api/login` | `POST` | Public | Authenticate username & password, returns a signed JWT. |
| `/api/staff_members` | `GET` | Authenticated | Fetch active staff profiles and driver details. |
| `/api/staff_members` | `POST` | Admin | Register a new driver profile. |
| `/api/driver_leave_availability` | `GET` | Authenticated | Retrieve lists of logged leave and availability schedules. |
| `/api/driver_leave_availability` | `POST` | Authenticated | Log a new driver leave request (includes date & overlap checks). |
| `/api/driver_leave_availability/:id` | `PUT` | Admin | Review, approve, reject, or edit a specific leave record. |
| `/api/audit_logs` | `GET` | Admin | Retrieve logs of system activities and validation records. |
