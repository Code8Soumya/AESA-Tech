# AESA TECH — House Planning Lead-Generation Platform

**AESA TECH** (the "S" in red) · *engineering innovation solution*

Version 0.2 (2026-12-07). Scope after client review: **lead generation** — users sign in,
describe their plot and requirements in a guided form, and the owner contacts them offline.
No online payments in v1. Free hosting on `aesatech.web.app`. v0.1 (payments + hosted
deliverables) is archived in `docs/archive-v0.1/` for when payments are added.

| File | Purpose |
|---|---|
| `docs/00-ARCHITECTURE-BRIEF.md` | Canonical decisions: stack, data model (`leads`, `requests`, `config/*`), status machine, functions, indicative-price logic. All other documents follow it. |
| `docs/01-PRD.md` | Product requirements: personas, journeys, FR-xx with acceptance criteria, wizard question list, business rules, NFRs, 5-week release plan. |
| `docs/02-HLD.md` | High-level design: component diagram, sequence flows, security, Blaze vs Spark fallback, CI/CD, compliance, v2 extension paths. |
| `docs/03-LLD.md` | Low-level design: folder structure, TypeScript types, Firestore/Storage rules, the 4 Cloud Functions, form-builder-driven rendering, admin specifics, tests, runbook, Antigravity build order. |
| `docs/04-HOSTING-AND-COST.md` | Free hosting setup, Firebase billing explained, notification/OTP costs, monthly scenarios, go-live checklist. |
| `docs/05-OPEN-QUESTIONS.md` | Questions for the business owner, each with a default so work can proceed. |
| `demo/index.html` | Single-file clickable demo for client review. Open directly in a browser. |

## Running the demo

Open `demo/index.html` in any modern browser. Demo OTP is `123456`. Signing in creates a
lead instantly (visible under Admin → Leads). Data is stored in the browser's localStorage;
use "Reset demo data" in the top ribbon to start over. The admin dashboard is linked from
the footer and is not access-controlled in the demo (role-gated in production).

Suggested demo walkthrough for the client:
1. Home → Start your request → sign in with any mobile number + OTP `123456`.
2. Open Admin → Leads in another tab: the new lead is already there with status "Signed up".
3. Fill the form; watch the lead move to "Form in progress" with step progress.
4. Submit → thank-you page with request ID → "Track my request".
5. Admin → Requests → open the request → move status, add a note visible to the user, log a
   delivery via WhatsApp → return to the user's tracker to see it reflected.
6. Admin → Form builder: rename an option, switch one off, add a question → Start a new request to see it live.
7. Admin → Pricing: change the 3 BHK price or hide prices entirely.

## Building the real application

Follow `docs/03-LLD.md`, section "Antigravity build order". Stack: React + Vite + TypeScript
on Firebase Hosting (free `aesatech.web.app`), Firebase Auth (Phone OTP + Google), Firestore,
Cloud Storage for photos, 4 Cloud Functions (Node 20, `asia-south1`), Trigger Email extension.
