# CA Assists — Full Stack Practice Management Platform

A complete practice management platform for Chartered Accountants built with **FastAPI + PostgreSQL + React**.

---

## Tech Stack

| Layer      | Technology                                                    |
|------------|---------------------------------------------------------------|
| Backend    | FastAPI 0.111, Python 3.12, SQLAlchemy 2.0 (async), Alembic  |
| Database   | PostgreSQL 16                                                 |
| Frontend   | React 18, Vite, TypeScript, Tailwind CSS                      |
| State      | Zustand + TanStack Query                                      |
| Payments   | Stripe (Checkout + Customer Portal + Webhooks)                |
| Auth       | JWT (access + refresh tokens), bcrypt, TOTP 2FA               |

---

## Project Structure

```
ca-assists/
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/
│   │   │   ├── auth.py            # Login, register, 2FA, password reset
│   │   │   ├── users.py           # Users, roles, branches CRUD
│   │   │   ├── customers.py       # Customer CRUD + KYC
│   │   │   ├── enquiries.py       # Enquiry CRUD + convert to customer
│   │   │   ├── tasks.py           # Tasks, steps, reminders
│   │   │   ├── billing.py         # Invoices, time logs, expenses, payments
│   │   │   └── subscription.py    # Plans, Stripe checkout, portal, webhook
│   │   ├── core/
│   │   │   ├── config.py          # Pydantic settings (.env)
│   │   │   ├── security.py        # JWT, bcrypt, TOTP
│   │   │   └── deps.py            # Auth dependencies, RBAC
│   │   ├── db/session.py          # Async SQLAlchemy engine
│   │   ├── models/
│   │   │   ├── auth.py            # Subscription, Tenant, User, Role, Branch, UserLog
│   │   │   ├── customer.py        # Customer, CustomerDetails, Enquiry
│   │   │   ├── task.py            # Task, TaskDetail, TaskReminder
│   │   │   └── billing.py         # Invoice, LineItem, TimeLog, Expense, Payment
│   │   ├── schemas/               # Pydantic request/response schemas
│   │   └── services/
│   │       ├── auth.py            # Auth business logic
│   │       ├── user.py            # User/role/branch logic
│   │       ├── customer.py        # Customer business logic
│   │       ├── enquiry.py         # Enquiry + convert logic
│   │       ├── task.py            # Task + auto-checklist templates
│   │       ├── billing.py         # GST tax engine, Tally XML export
│   │       ├── subscription.py    # Stripe integration
│   │       └── email.py           # Email sending
│   ├── alembic/
│   │   └── versions/
│   │       ├── 001_initial_auth.py       # Auth tables + seed plans
│   │       ├── 002_customer_crm.py       # Customer, CustomerDetails, Enquiry
│   │       ├── 003_task_workflow.py      # Task, TaskDetail, TaskReminder
│   │       └── 004_billing.py            # Invoice, TimeLog, Expense, Payment
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── .env.example
│   └── Dockerfile
│
├── frontend/
│   └── src/
│       ├── api/                   # Axios API modules (auth, users, customers, tasks, billing, subscription)
│       ├── components/
│       │   ├── auth/              # ProtectedRoute, PublicRoute
│       │   ├── layout/            # AppLayout — sidebar + topbar + TrialBanner
│       │   ├── subscription/      # SubscriptionWidget, TrialBanner
│       │   └── ui/                # StatusBadge, StatCard, Drawer, Modal, Tabs, FormField
│       ├── pages/
│       │   ├── auth/              # Login, Register, ForgotPassword, ResetPassword, AcceptInvite
│       │   ├── customers/         # CustomersPage, CustomerFormModal, CustomerDrawer
│       │   ├── enquiries/         # EnquiriesPage with CRM pipeline
│       │   ├── tasks/             # TasksPage (list + kanban), CreateTaskModal, TaskDrawer
│       │   ├── billing/           # BillingPage, InvoiceFormModal, InvoiceDrawer
│       │   └── subscription/      # SubscriptionPage, PlansPage, StripeCallbacks
│       ├── store/authStore.ts     # Zustand auth state with persistence
│       ├── types/                 # TypeScript interfaces for all modules
│       └── routes.tsx             # All app routes
│
└── docker-compose.yml
```

---

## Quick Start — Windows (No Docker)

### Prerequisites
- Python 3.12+ — https://python.org/downloads
- Node.js 20+ — https://nodejs.org
- PostgreSQL 16 — https://postgresql.org/download/windows

### Step 1 — Create the database

Open Command Prompt or PowerShell:

```bash
psql -U postgres
CREATE DATABASE ca_assists;
\q
```

### Step 2 — Backend setup

```bash
cd ca-assists/backend

# Copy and edit environment file
copy .env.example .env
# Open .env and set DATABASE_URL, SECRET_KEY, and Stripe keys

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run all 4 migrations (creates all tables + seeds subscription plans)
alembic upgrade head

# Start API server
uvicorn app.main:app --reload --port 8000
```

API docs available at: **http://localhost:8000/docs**

### Step 3 — Frontend setup

Open a new terminal:

```bash
cd ca-assists/frontend
npm install
npm run dev
```

App available at: **http://localhost:3000**

---

## Quick Start — Docker Compose

```bash
# Start all services (PostgreSQL, Redis, FastAPI, React)
docker-compose up --build

# Run in background
docker-compose up -d --build

# View backend logs
docker-compose logs -f backend

# Stop all services
docker-compose down
```

| Service    | URL                         |
|------------|-----------------------------|
| Frontend   | http://localhost:3000       |
| Backend    | http://localhost:8000       |
| API Docs   | http://localhost:8000/docs  |
| PostgreSQL | localhost:5432              |
| Redis      | localhost:6379              |

---

## Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in the values:

```env
# App
APP_NAME=CA Assists
SECRET_KEY=your-super-secret-32-char-minimum-key
DEBUG=true

# Database
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/ca_assists
DATABASE_URL_SYNC=postgresql://postgres:password@localhost:5432/ca_assists

# Redis (optional — for background tasks)
REDIS_URL=redis://localhost:6379/0

# CORS
ALLOWED_ORIGINS=http://localhost:3000

# Email (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASSWORD=your-app-password
SMTP_FROM_NAME=CA Assists
SMTP_FROM_EMAIL=noreply@caassists.com

# Frontend URL (used in email links)
FRONTEND_URL=http://localhost:3000

# Stripe
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Stripe Price IDs (create these in Stripe Dashboard → Products)
STRIPE_PRICE_BASIC_MONTHLY=price_xxx
STRIPE_PRICE_BASIC_YEARLY=price_xxx
STRIPE_PRICE_PRO_MONTHLY=price_xxx
STRIPE_PRICE_PRO_YEARLY=price_xxx
STRIPE_PRICE_ENT_MONTHLY=price_xxx
STRIPE_PRICE_ENT_YEARLY=price_xxx

# Security
MAX_LOGIN_ATTEMPTS=5
LOCKOUT_MINUTES=30
```

---

## Modules

### 1. Auth & User Management
- JWT access tokens (60 min) + refresh tokens (7 days) with auto-refresh
- Invite-based user onboarding — team members join via email invite link
- Role-Based Access Control (RBAC) with module-level permissions stored in JSONB
- Two-factor authentication (TOTP) compatible with Google Authenticator
- Account lockout after 5 failed login attempts (30 min lockout)
- Password reset via email token (2 hour expiry)
- Immutable audit log — every user action recorded in `user_log`

**API:** `/api/v1/auth/*`, `/api/v1/users`, `/api/v1/roles`, `/api/v1/branches`

---

### 2. Customer & CRM
- Client registry supporting: Individual, Company, HUF, LLP, Trust, Partnership, AOP, BOI
- PAN and GSTIN format validation with per-tenant uniqueness enforcement
- Extended details: registered address, bank account, GST registration type, director/partner JSON
- KYC workflow: Pending → Verified / Rejected / Expired
- Enquiry pipeline with status tracking: New → In Progress → Proposal Sent → Won / Lost
- One-click enquiry to customer conversion
- Full search by name, PAN, GSTIN, phone, client code

**API:** `/api/v1/customers`, `/api/v1/enquiries`

---

### 3. Task & Workflow
- 24 built-in task types: GSTR-1, GSTR-3B, GSTR-9, ITR-1 through ITR-7, TDS 24Q/26Q/27Q, ROC filings, Tax/Statutory/Internal Audit, PT/PF/ESIC returns, Advance Tax, Form 15CA
- Auto-generated checklists per task type (e.g. GSTR-1 gets 5 pre-defined steps automatically)
- Step completion auto-recalculates task progress percentage using DB aggregation
- Dual views: list table and Kanban board with 6 status columns
- Priority levels: Low / Medium / High / Critical (with critical pulse animation)
- Dual-mode reminders for both staff users and clients (email, SMS, WhatsApp, in-app)
- Billing integration: estimated hours, actual hours, billed amount, billing status

**API:** `/api/v1/tasks`, `/api/v1/tasks/{id}/steps`, `/api/v1/tasks/{id}/reminders`

---

### 4. Billing & Time Tracking
- GST-compliant invoices with automatic CGST+SGST (intrastate) or IGST (interstate) calculation
- Multi-line invoice builder with SAC codes, quantity, unit, unit price, per-line GST rates
- Invoice lifecycle: Draft → Sent → Partially Paid → Paid → Cancelled
- Payment recording with mode (NEFT/UPI/Cheque/Card), UTR reference, TDS deduction
- **Tally ERP 9 XML export** — single or bulk invoice export in Tally-compatible XML format
- AccountHead model includes sync codes for Tally, Zoho Books, and QuickBooks
- Time log tracking: billable/non-billable hours, hourly rate, linked to task and client
- Expense management with approval workflow: Pending → Approved / Rejected / Reimbursed
- Billing stats: total invoiced, collected, outstanding, overdue, unbilled hours, monthly revenue

**API:** `/api/v1/billing/invoices`, `/api/v1/billing/time-logs`, `/api/v1/billing/expenses`

---

### 5. Subscription Management (Stripe)
- 4 plans seeded automatically on first migration: Trial (free 14 days), Basic, Pro, Enterprise
- **One active subscription per tenant** enforced — webhook deactivates old record on every new payment
- Stripe Checkout Session for plan purchase (redirects to Stripe-hosted page)
- Stripe Customer Portal for self-service billing management, invoice download, card update
- Webhook handler for 4 events: checkout completed, subscription updated, subscription deleted, payment failed
- Trial countdown banner in app header — orange at 7 days, red at 3 days
- Dashboard subscription widget with live usage bars for users, clients, and branches
- Upgrade/downgrade confirmation modal showing price difference and proration note
- Owner-only restriction on all plan change actions

**API:** `/api/v1/subscription/plans`, `/api/v1/subscription/current`, `/api/v1/subscription/checkout`, `/api/v1/subscription/portal`, `/api/v1/subscription/webhook`

---

## API Summary

| Module       | Base Path                | Endpoints |
|--------------|--------------------------|-----------|
| Auth         | `/api/v1/auth`           | 11        |
| Users        | `/api/v1/users`          | 5         |
| Roles        | `/api/v1/roles`          | 4         |
| Branches     | `/api/v1/branches`       | 3         |
| Customers    | `/api/v1/customers`      | 7         |
| Enquiries    | `/api/v1/enquiries`      | 6         |
| Tasks        | `/api/v1/tasks`          | 12        |
| Billing      | `/api/v1/billing`        | 18        |
| Subscription | `/api/v1/subscription`   | 6         |
| **Total**    |                          | **72**    |

Full interactive docs at **http://localhost:8000/docs**

---

## Database Migrations

```bash
# Apply all pending migrations
alembic upgrade head

# Create a new migration after model changes
alembic revision --autogenerate -m "add xyz table"

# Rollback one migration
alembic downgrade -1

# View full migration history
alembic history

# Check current applied revision
alembic current
```

### Migration chain

```
001_initial_auth    → Subscription, Tenant, User, UserRole, Branch, UserLog, SubscriptionHistory
                      + Seeds: Trial / Basic / Pro / Enterprise plans
002_customer_crm    → Customer, CustomerDetails, Enquiry
003_task_workflow   → Task, TaskDetail, TaskReminder
004_billing         → Invoice, InvoiceLineItem, TimeLog, Expense, PaymentReceived
```

---

## Stripe Setup

1. Create a free account at **https://stripe.com**
2. In Stripe Dashboard → **Products** → create 3 products with monthly and yearly prices:

| Product    | Monthly  | Yearly   |
|------------|----------|----------|
| Basic      | ₹999     | ₹9,990   |
| Pro        | ₹2,499   | ₹24,990  |
| Enterprise | ₹4,999   | ₹49,990  |

3. Copy each **Price ID** (starts with `price_`) into your `.env`
4. In Stripe Dashboard → **Developers → Webhooks** → Add endpoint:
   - URL: `https://yourdomain.com/api/v1/subscription/webhook`
   - Events to listen for:
     - `checkout.session.completed`
     - `customer.subscription.updated`
     - `customer.subscription.deleted`
     - `invoice.payment_failed`
5. Copy the **Webhook Signing Secret** to `STRIPE_WEBHOOK_SECRET` in `.env`

**Local webhook testing with Stripe CLI:**
```bash
# Install Stripe CLI: https://stripe.com/docs/stripe-cli
stripe login
stripe listen --forward-to localhost:8000/api/v1/subscription/webhook
```

---

## Security

| Feature                   | Implementation                                  |
|---------------------------|-------------------------------------------------|
| Password hashing          | bcrypt with salt rounds                         |
| JWT tokens                | Short-lived access (60 min) + refresh (7 days)  |
| Auto token refresh        | Axios interceptor refreshes silently on 401     |
| Two-factor authentication | TOTP RFC 6238 — Google Authenticator compatible |
| Account lockout           | 5 failed attempts → 30 min lockout              |
| Role-based access control | Per-module permissions stored in JSONB          |
| Soft deletes              | `is_deleted` flag — data never hard-deleted     |
| Immutable audit log       | `user_log` table append-only                    |
| Invite-only team access   | Members join via email invite token (48h expiry)|
| Stripe webhook security   | Signature verification on every incoming event  |

---

## Database GUI — pgAdmin

Install pgAdmin from **https://pgadmin.org** and connect with:

| Field    | Value      |
|----------|------------|
| Host     | localhost  |
| Port     | 5432       |
| Username | postgres   |
| Password | password   |
| Database | ca_assists |

Useful queries:

```sql
-- List all tables
SELECT tablename FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename;

-- Check active subscriptions per tenant
SELECT t.firm_name, s.plan_name, h.billing_cycle, h.start_date, h.end_date
FROM subscription_history h
JOIN tenant t ON t.tenant_id = h.tenant_id
JOIN subscription s ON s.subscription_id = h.subscription_id
WHERE h.is_active = true;

-- Check current migration version
SELECT * FROM alembic_version;

-- Task summary by status
SELECT status, COUNT(*) as count FROM task
WHERE is_deleted = false GROUP BY status ORDER BY count DESC;

-- Outstanding invoice summary
SELECT c.display_name, COUNT(i.invoice_id) as invoices,
       SUM(i.balance_due) as total_outstanding
FROM invoice i JOIN customer c ON c.customer_id = i.customer_id
WHERE i.status NOT IN ('PAID','CANCELLED') AND i.is_deleted = false
GROUP BY c.display_name ORDER BY total_outstanding DESC;
```

---

## Planned Modules

| Module                 | Tables                                    |
|------------------------|-------------------------------------------|
| GST Management         | GSTReturn, GSTLineItem, Reconciliation    |
| Income Tax & TDS       | ITRReturn, TDSEntry, Form26AS             |
| Investment & Portfolio | Portfolio, Security, Transaction          |
| Compliance Calendar    | ComplianceEvent, DeadlineAlert            |
| Document Vault         | Document, DocumentCategory, DocumentShare |
