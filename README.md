# HR, Payroll &amp; Expense Management System

Phase 1 scaffold: **Core HR + Payroll + Expense/Reimbursement + Finance &amp; Accounts**, built on
Next.js App Router + Supabase (Postgres + Auth), vanilla CSS, and Lucide icons — exactly the stack
in your architecture doc.

## What's included

| Module | Status |
|---|---|
| Auth + Role-Based Access (Super Admin, HR Manager, Finance, Manager, Employee) | ✅ working |
| Employee Master (add/list) | ✅ working |
| Attendance (check-in/out, biometric/Sheets import webhook) | ✅ working |
| Leave Management (apply, approve, balances) | ✅ working |
| Payroll engine (salary structure → PF/ESI/PT calc → payslips → run totals) | ✅ working |
| Expense claims (submit → manager approve → finance approve → paid) | ✅ working |
| **Finance & Accounts** (chart of accounts, general ledger, bank accounts, vendor payments, manual journal vouchers) | ✅ working — **new section added per your request** |
| Reports (headcount, dept-wise expense, payroll cost trend) | ✅ basic version |
| Email (Resend/Nodemailer), WhatsApp, biometric devices, GST filing, bank file export | 🔧 stubs/hooks left in code — see "What's stubbed" below |

Payroll and expense payments **automatically post journal vouchers into Finance & Accounts** —
that's the integration you asked for between the salary side and the accounts side.

## 1. Create your Supabase project

1. Go to https://supabase.com → New project. Pick a region close to your users (e.g. Mumbai/Singapore for India).
2. Wait for it to finish provisioning, then open **Project Settings → API**. Copy:
   - `Project URL` → `NEXT_PUBLIC_SUPABASE_URL`
   - `anon public` key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `service_role` key → `SUPABASE_SERVICE_ROLE_KEY` (keep this secret, server-only)
3. In the Supabase dashboard, open **SQL Editor → New query**, paste the entire contents of
   `supabase/schema.sql`, and run it. This creates every table, RLS policy, and seed data
   (leave types, salary components, statutory %, chart of accounts, expense categories).

## 2. Create your first users

Supabase Auth needs a real user before `profiles` has a row to attach a role to:

1. **Authentication → Users → Add user** — create yourself with an email + password.
2. Run this in SQL Editor to make yourself Super Admin (replace the email):
   ```sql
   insert into profiles (id, full_name, email, role)
   select id, 'Your Name', email, 'super_admin'
   from auth.users where email = 'you@yourcompany.com';
   ```
3. Repeat for HR Manager / Finance / Manager / Employee test accounts, swapping the `role` value.

## 3. Run locally

```bash
cp .env.example .env.local   # fill in the Supabase keys from step 1
npm install
npm run dev
```

Visit `http://localhost:3000` → you'll be redirected to `/login`.

## 4. Deploy to Hostinger Node.js Runtime

```bash
npm run build
npm run start   # or let Hostinger's Node runtime run `npm run start` for you
```

Set the same environment variables from `.env.example` in Hostinger's environment variable panel.
`next.config.js` is set to `output: "standalone"` for a lean deploy.

## What's stubbed (clearly marked in code, ready for you to wire up)

- **Email**: `lib/email.ts` has Resend + Nodemailer ready with templates for leave decisions,
  payslip-ready, expense decisions, and onboarding — just call `sendEmail()` from the relevant
  API route once you're ready (e.g. inside `/api/leave` PATCH after approval).
- **PDF payslips & bank transfer file export**: noted in `app/(app)/payroll/[id]/page.tsx` —
  add `pdf-lib` (or similar) to generate payslip PDFs and a CSV/Excel exporter for
  `bank_transfer_batches`.
- **TDS slab logic**: `app/api/payroll/process/route.ts` has `tds = 0` as a placeholder —
  swap in your regime's slab calculation.
- **Biometric devices / Google Sheets import**: `app/api/attendance/route.ts` (`PUT` method) and
  `google-apps-script/attendance-sync.gs` are a working webhook pair — point your device
  integration or Apps Script trigger at it.
- **WhatsApp notifications, GST/accounting software integration**: schema has `gst_records` and
  hooks are documented but not yet connected to a provider (Gupshup/Twilio for WhatsApp; Tally/Zoho
  Books API for GST) since that needs your specific vendor credentials.

## Project structure

```
app/
  login/                 — sign-in page
  (app)/                 — authenticated shell (sidebar + topbar)
    dashboard/  employees/  attendance/  leave/  payroll/  expenses/  finance/  reports/
  api/                    — Next.js route handlers (one per module)
lib/
  supabase/               — browser + server Supabase clients
  rbac.ts                 — role → module access map
  email.ts                — Resend/Nodemailer + templates
supabase/schema.sql        — full Postgres schema + RLS + seed data
google-apps-script/        — Sheets sync example
```

## Next phases (when you're ready)

- Document management (file upload to Supabase Storage) for `employee_documents`
- Offer/appointment letter generation + e-signature
- Salary revision workflow UI (table exists, no UI yet)
- Bonus/incentive entry UI (table exists, no UI yet)
- GST filing summary UI (table exists, no UI yet)
- Realtime notifications via Supabase Realtime Channels (approvals, payroll completion)
