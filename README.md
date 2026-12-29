# CoreSuite Business Management System

CoreSuite is a generic, multi-organization business management workspace. This repository is an independent build and does not contain production customer records.

## Current foundation

- Supabase Auth email/password sign-in and account creation
- Company/workspace creation
- Company-scoped data model with membership and role-based Row Level Security
- Employee directory
- Finance transaction ledger
- Investor profiles and investment records
- Payroll run and payroll entry schema
- Dividends
- Announcements
- Company settings
- Responsive dashboard shell

## Backend

This demo connects only to the dedicated CoreSuite Supabase project:

- Project ref: `jsyiafgzxiybczruqzcc`
- URL: `https://jsyiafgzxiybczruqzcc.supabase.co`

The browser contains only the Supabase publishable key. Never add a Supabase secret/service-role key to this repository. All exposed public tables have RLS enabled; policies scope rows by company membership and role.

## Run locally

Open `index.html` through a local static server (not by double-clicking it), or publish through GitHub Pages.

## GitHub Pages

In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` publishes the static site.

## Important

This is the first implementation foundation, not yet a complete payroll/equity/employee/investor portal product. Additional workflows, detailed permission rules, audit history, notifications, testing, and production hardening remain to be implemented before using it for real business records. Start with test accounts and synthetic data.


## Expanded management foundation (December 2026)

The isolated CoreSuite database now includes company-scoped records for HR, attendance, leave, payroll, finance controls, reconciliation, equity, short-term funding, projects, tasks, assets, inventory, communications, portal account links, and audit history. The public demo remains read-only and uses fictional sample data.
