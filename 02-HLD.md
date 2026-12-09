# AESA TECH — High-Level Design (HLD)

| Field | Value |
|---|---|
| Product | AESA TECH House Planning Lead-Generation Platform |
| Version | 0.2 (supersedes v0.1, archived in `docs/archive-v0.1/`) |
| Date | 2026-12-07 |
| Status | Draft for client review |
| Depends on | `00-ARCHITECTURE-BRIEF.md` v0.2 (canonical names and decisions), `01-PRD.md` v0.2 |
| Audience | Developer building the app (Antigravity), business owner (sections 1–3, 12) |

## Change log vs v0.1

| Area | v0.1 | v0.2 |
|---|---|---|
| Payments | Razorpay checkout, webhook, `payments/` collection, 8 Cloud Functions | Removed. "Review & submit" replaces "Review & pay". 4 small Cloud Functions remain. Razorpay is a documented v2 extension path (§13). |
| Pricing | Server-computed BHK × toilets × floors matrix | Client-side indicative flat price for 2 BHK / 3 BHK from `config/pricing.flat`; everything else "custom quote". Snapshot stored on the request. |
| Lead capture | Only paying customers were visible | `leads/{uid}` created on first sign-in by `onLeadCreated`; owner emailed within a minute. |
| Deliverables | Uploaded to Cloud Storage, downloaded by user | Delivered offline (email / WhatsApp / in person); admin logs the delivery in `requests.deliveryLog`; user sees it in the tracker. |
| Form | Structure in code, options in Firestore | Options, labels, add-ons and extra questions are fully admin-editable (`config/formOptions`), rendered dynamically. Step order remains in code. |
| Hosting | Firebase Blaze + paid `.com` | Firebase Hosting free default domain `aesatech.web.app`. Blaze still default (expected ₹0–₹100/month); Spark zero-card fallback documented. |
| Collections | `orders`, `payments` | `leads`, `requests`, `counters` |

---

## 1. Architecture overview

A single-page React application served from Firebase Hosting talks directly to Firebase
Authentication, Cloud Firestore and Cloud Storage using the client SDK, protected by
security rules and App Check. Four small Cloud Functions handle the things a browser must
not do: react to a new sign-in, react to a submitted request, grant the admin role and
export CSV. Owner notifications go out as email through the Firebase "Trigger Email"
extension; WhatsApp is a one-tap `wa.me` deep link opened by the owner, not an API.

```
                         ┌────────────────────────────────────────────────────────────┐
                         │  Browser (homeowner / owner)                               │
                         │  React 18 + Vite + TS + Tailwind, React Router             │
                         │  features: wizard · tracker · admin · pricing.ts (shared)  │
                         └───────┬───────────────┬────────────────┬───────────────────┘
                                 │ static assets  │ SDK (rules)    │ wa.me / tel: links
                                 ▼               ▼                ▼
┌──────────────────────┐  ┌───────────────┐ ┌───────────────────────────────┐   ┌──────────────┐
│ Firebase Hosting     │  │ Firebase Auth │ │ Cloud Firestore               │   │ Owner's phone│
│ aesatech.web.app     │  │ Phone OTP     │ │ users · leads · requests      │   │ WhatsApp /   │
│ CDN + free SSL       │  │ Google        │ │ config/* · servicePincodes    │   │ dialler      │
└──────────────────────┘  └──────┬────────┘ │ counters · auditLogs · mail   │   └──────────────┘
                                 │ onCreate  └──────┬───────────────┬────────┘
                                 ▼                  │ onCreate      │ mail/ docs
                    ┌────────────────────────────────▼──────┐       ▼
                    │ Cloud Functions (2nd gen, Node 20)     │  ┌───────────────────────┐
                    │ asia-south1                            │  │ Trigger Email ext.    │
                    │  onLeadCreated      (Auth trigger)     │  │ → Brevo / Resend SMTP │
                    │  onRequestSubmitted (Firestore trigger)│  │ owner + user emails   │
                    │  setUserRole        (callable, admin)  │  └───────────────────────┘
                    │  exportLeadsCsv     (callable, admin)  │
                    └────────────────────────────────────────┘
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────────────┐
│ Cloud Storage        │   │ GA4 / Firebase       │   │ Cloud Logging · Budget alert │
│ uploads/{uid}/…      │   │ Analytics (funnel)   │   │ ₹200/month                   │
└──────────────────────┘   └──────────────────────┘   └──────────────────────────────┘
```

Everything runs inside one Google Cloud project per environment (`aesatech-dev`,
`aesatech-prod`). There are no servers to patch, no containers, and nothing that bills
when idle.

## 2. Technology choices and rejected alternatives

| Option | What it would give | Why not chosen (or chosen) |
|---|---|---|
| **React + Firebase (chosen)** | Branded site, phone-OTP login, lead created on sign-in, status tracker for users, admin CRM with one-tap call/WhatsApp, admin-editable form, free hosting | Only option that satisfies all client requirements at ~₹0/month. Requires a developer, which the client has. |
| Google Forms + Google Sheets | Zero code, free, owner already knows Sheets | No login, so a visitor who abandons the form is never captured; no per-user status tracker; no branding beyond a header image; file uploads force Google sign-in; no pincode logic; no admin-editable pricing display. Good enough for a weekend test, not for a business that promises a tracker. |
| Typeform / Tally / Jotform | Beautiful one-question-per-screen forms, logic jumps, free tiers | Same gaps: no user accounts, no status tracker, no CRM, response limits on free plans (Typeform 10/month), branding removal is paid. Tally is the closest fit if a no-code fallback is ever needed. |
| Supabase (Postgres + Auth + Storage) | Relational data, SQL, generous free tier, no card | Phone OTP needs a paid SMS provider (Twilio/MessageBird); free projects pause after 7 days of inactivity, which is fatal for a low-traffic lead site; smaller India footprint. Viable alternative if the team prefers SQL. |
| WordPress + form/CRM plugins | Familiar CMS, plugins for everything | Needs paid hosting (₹200–₹500/month minimum), constant plugin updates and security patching, and still no clean per-user tracker without heavy plugins. |
| Next.js on Vercel | Great DX, free hobby tier, SSR for SEO | Hobby tier forbids commercial use; backend would still need Firebase or Supabase, so two vendors instead of one. Static React on Firebase Hosting is simpler for a form-driven app. |

Why a custom app beats Google Forms specifically for this client: the business value is in
the **lead**, not the form. Capturing the phone number the moment someone signs in, being
able to call them back even if they stop at step 2, and showing them a branded tracker that
makes AESA TECH look established are the three things a form tool cannot do.

## 3. Billing plan: Blaze default, Spark fallback

### 3.1 Default: Blaze (pay as you go) with a ₹200 budget alert

New Firebase projects need Blaze to enable Phone Authentication, Cloud Storage and Cloud
Functions. Blaze keeps the Spark free quotas and only bills above them. Expected monthly
cost at lead-generation volume is ₹0–₹100, almost all of it Phone-OTP SMS (≈ ₹1–₹2 per
verification after the free allowance). A card is required; the budget alert emails the
owner at 50 %, 90 % and 100 % of ₹200.

### 3.2 Fallback: Spark (no card) — only if the owner refuses to add a card

| Concern | Blaze architecture (default) | Spark fallback |
|---|---|---|
| Sign-in | Phone OTP + Google | Google + Email-link sign-in (no SMS). Phone is then collected as a form field, not verified. |
| Photos | Cloud Storage, ≤ 2 MB each after client compression | Compressed to ≤ 150 KB and stored as base64 strings inside the `requests` document (Firestore 1 MiB document limit; three photos fit). |
| Lead creation | `onLeadCreated` Auth trigger | Client writes `leads/{uid}` itself on first login; rules allow create only when `request.auth.uid == uid`. |
| Owner notification | Trigger Email extension (server-side) | EmailJS (200 emails/month free) called from the client after sign-in and after submit, plus the realtime admin board. Client-side email can be blocked by ad blockers or abused; acceptable for notifications only. |
| Request ID | Transaction in `onRequestSubmitted` | Client-side transaction on `counters/requests`; rules allow increment-by-one only. |
| Admin role | Custom claim via `setUserRole` | Custom claim set once with the Admin SDK from the developer's machine (`scripts/setAdmin.ts`); no callable needed. |
| CSV export | `exportLeadsCsv` callable | Generated in the browser from the admin's Firestore reads. |
| Cost | ₹0–₹100/month | ₹0, no card |
| Trade-off | Card on file | No phone verification, photos limited, weaker notification guarantees |

The data model and UI are identical in both; only `src/lib/firebase.ts`, the upload
helper and the notification helper differ. The decision can be changed later without
touching the rest of the code.

## 4. Logical modules

### 4.1 Web application (`apps/web`)

| Module | Responsibility |
|---|---|
| `app/` | Router, `AppShell`, guards `RequireAuth`, `RequireAdmin`, error boundary |
| `features/auth` | Phone OTP and Google sign-in, DPDP consent line, `useUser()` |
| `features/wizard` | Step machine (contact → location → land → requirements → review), zod validation per step, debounced autosave to `leads/{uid}.draft`, resume banner, dynamic rendering from `config/formOptions` |
| `features/tracker` | My requests list, request detail with status timeline, delivery log, notes from AESA TECH, call/WhatsApp buttons |
| `features/public` | Landing, Service Areas (pincode checker), Support (contact card, FAQs, message form), Terms, Privacy |
| `features/admin` | Dashboard KPIs, Leads board, Requests table and detail, Pricing editor, Form builder, Pincodes manager, Content editor, Users |
| `lib/firebase.ts` | SDK init, App Check, emulator wiring |
| `lib/pricing.ts` | Pure `computeIndicativeQuote()` used by wizard, review and admin preview |
| `lib/config.ts` | Cached read of `config/*` documents with `onSnapshot`; falls back to bundled defaults |
| `lib/contact.ts` | Builds `tel:` and `https://wa.me/91…?text=…` links with prefilled templates |

### 4.2 Cloud Functions (`functions`)

| Module | Responsibility |
|---|---|
| `leads.ts` | `onLeadCreated`: create `users/{uid}` + `leads/{uid}`, queue owner email |
| `requests.ts` | `onRequestSubmitted`: allocate `AESA-YYYYMM-XXXX`, update lead, queue owner and user emails |
| `admin.ts` | `setUserRole`, `exportLeadsCsv` |
| `email.ts` | Templates and `mail/` document writer for the Trigger Email extension |
| `schemas.ts` | zod schemas shared with the web app via a path alias |

## 5. Data architecture

### 5.1 Leads versus requests

`leads/{uid}` is the owner's CRM row: one document per human who has ever signed in, keyed
by the Auth uid so it can be created idempotently and read by the owner of that uid without
a query. It carries the contact details, the current status, the in-progress draft, call
notes and follow-up date. `requests/{requestId}` is an immutable record of what the user
submitted, keyed by a human-readable ID the owner can quote on the phone. One lead may have
several requests (a second plot, a resubmission); the lead's status mirrors the furthest
request status so the Leads board stays a single list to work from.

Drafts live inside the lead document (`leads/{uid}.draft`) rather than as `requests`
documents. This keeps `requests` clean (every document is a real submission), keeps the
security rules simple (a user can only write their own lead) and avoids orphaned drafts.

### 5.2 Configuration documents

`config/pricing`, `config/formOptions` and `config/content` are single documents read once
per session and cached. They are small (well under 100 KB), rarely change, and reading
three documents per visit costs nothing against the 50 000 free reads per day. Every
submitted request stores `formVersion` and `indicativeQuote.pricingVersion` so the owner can
later tell which form and which prices a lead saw.

### 5.3 Composite indexes

| Collection | Fields | Used by |
|---|---|---|
| `leads` | `status ASC, signedUpAt DESC` | Leads board filtered by status |
| `leads` | `nextFollowUpAt ASC, status ASC` | "Follow-ups due today" widget |
| `requests` | `status ASC, submittedAt DESC` | Requests table filtered by status |
| `requests` | `uid ASC, submittedAt DESC` | My requests |
| `requests` | `contact.pincode ASC, submittedAt DESC` | Requests by area |

Single-field indexes are automatic. Full-text search (by name or phone) is done client-side
over the admin's already-loaded lead list; at 10 000 leads this is still instant and avoids
a search service.

### 5.4 Denormalisation

Lead documents duplicate `name`, `phone`, `city` and `pincode` from the latest request so the
Leads board never needs a join. The `requests` document duplicates the contact block so it
remains a faithful snapshot even if the lead is edited later.

## 6. Key flows

### (a) First sign-in → lead created → owner emailed

```
Homeowner        React app          Firebase Auth       onLeadCreated         Firestore          Trigger Email
   │ enter phone     │                   │                    │                   │                  │
   │────────────────►│ signInWithPhone   │                    │                   │                  │
   │                 │──────────────────►│ sends OTP SMS      │                   │                  │
   │ enter OTP       │                   │                    │                   │                  │
   │────────────────►│ confirm(code)     │                    │                   │                  │
   │                 │──────────────────►│ user created       │                   │                  │
   │                 │                   │───(Auth onCreate)─►│                   │                  │
   │                 │                   │                    │ set users/{uid}   │                  │
   │                 │                   │                    │ set leads/{uid}   │                  │
   │                 │                   │                    │  status NEW_SIGNUP│                  │
   │                 │                   │                    │──────────────────►│                  │
   │                 │                   │                    │ add mail/{id}     │                  │
   │                 │                   │                    │  "New lead +91…"  │                  │
   │                 │                   │                    │──────────────────►│──── SMTP ───────►│ owner inbox
   │                 │ update leads/{uid}.lastSeenAt (merge)  │                   │                  │
   │                 │───────────────────────────────────────────────────────────►│                  │
   │ lands on /start │                   │                    │                   │                  │
```

Idempotency: the function uses `set(..., { merge: true })` with `signedUpAt` guarded by
`FieldValue` only when absent, so a retried trigger never overwrites a later status. The
client's `lastSeenAt` write is allowed by rules only on the user's own lead and only for a
whitelist of fields.

### (b) Wizard autosave and resume

```
Homeowner        Wizard store (zustand)       Firestore leads/{uid}
   │ types/picks     │                              │
   │────────────────►│ debounce 800 ms              │
   │                 │ update { draft: {...},       │
   │                 │   draftStep, status:         │
   │                 │   FORM_IN_PROGRESS (if NEW) }│
   │                 │─────────────────────────────►│
   │ closes tab      │                              │
   ...
   │ returns, signs in                              │
   │                 │ read leads/{uid}.draft       │
   │                 │◄─────────────────────────────│
   │ "Continue where you left off (step 3 of 5)"    │
```

The draft is a plain object; photos are referenced by Storage path, so a resumed draft shows
the thumbnails already uploaded.

### (c) Photo compression and upload

```
Homeowner       PhotoUploader            browser-image-compression      Cloud Storage
   │ picks 2–3 files  │                            │                        │
   │─────────────────►│ validate type/count        │                        │
   │                  │ compress (max 1600 px,     │                        │
   │                  │  quality 0.8, ≤ 300 KB)    │                        │
   │                  │───────────────────────────►│                        │
   │                  │◄──── Blob ─────────────────│                        │
   │                  │ uploadBytesResumable(      │                        │
   │                  │  uploads/{uid}/{draftId}/photos/{name})             │
   │                  │────────────────────────────────────────────────────►│ rules: owner uid,
   │  progress bar    │◄──── progress events ──────────────────────────────│ image/*, ≤ 2 MB
   │                  │ getDownloadURL → draft.land.photos[]               │
```

Compression happens before upload, so a 6 MB phone photo becomes ~250 KB; storage and
egress stay inside the free quota for thousands of requests.

### (d) Submit → request created → ID allocated → emails → lead updated

```
Homeowner    React app              Firestore            onRequestSubmitted           Trigger Email
   │ Submit     │                       │                        │                        │
   │───────────►│ addDoc(requests, {    │                        │                        │
   │            │  uid, contact, land,  │                        │                        │
   │            │  requirements, onsite,│                        │                        │
   │            │  indicativeQuote,     │                        │                        │
   │            │  status: SUBMITTED,   │                        │                        │
   │            │  requestId: null })   │                        │                        │
   │            │──────────────────────►│──── onCreate ─────────►│                        │
   │            │                       │                        │ txn counters/requests  │
   │            │                       │                        │  → AESA-202612-0013    │
   │            │                       │                        │ update request.requestId
   │            │                       │                        │ update leads/{uid}:    │
   │            │                       │                        │  status SUBMITTED,     │
   │            │                       │                        │  requestIds += id,     │
   │            │                       │                        │  draft = null          │
   │            │                       │◄───────────────────────│                        │
   │            │                       │                        │ mail → owner (summary, │
   │            │                       │                        │  tel: and wa.me links) │
   │            │                       │                        │ mail → user (thank you,│
   │            │                       │                        │  what happens next)    │
   │            │                       │                        │───────────────────────►│
   │            │ onSnapshot(request) sees requestId             │                        │
   │ /thank-you/AESA-202612-0013 ◄──────│                        │                        │
```

The document is created with the auto-generated Firestore ID; the function fills in the
human-readable `requestId` and the thank-you page listens for it. If the function is slow,
the page shows "Generating your reference…" for a second or two.

### (e) Admin status change and offline delivery → user tracker

```
Owner          Admin UI                 Firestore                        Homeowner tracker
  │ calls lead   │                          │                                  │
  │ marks        │ update requests/{id}:    │                                  │
  │ CONTACTED    │  status, timeline += {…} │                                  │
  │─────────────►│─────────────────────────►│                                  │
  │              │ update leads/{uid}.status│                                  │
  │              │ add auditLogs/{id}       │                                  │
  │              │─────────────────────────►│──── onSnapshot ─────────────────►│ "Contacted ✓"
  ...
  │ sends plan   │                          │                                  │
  │ on WhatsApp  │ deliveryLog += {channel: │                                  │
  │ (offline)    │  whatsapp, at, note}     │                                  │
  │ logs it      │ status DELIVERED         │                                  │
  │─────────────►│─────────────────────────►│──── onSnapshot ─────────────────►│ "Delivered via
  │              │                          │                                  │  WhatsApp, 7 Dec"
```

No file passes through the website. The owner may paste an optional link (Google Drive,
WeTransfer) into the delivery entry.

### (f) Pincode serviceability check

```
Homeowner      Wizard / Service Areas page       Firestore servicePincodes
   │ types 560034  │                                   │
   │──────────────►│ validate /^[1-9]\d{5}$/           │
   │               │ getDoc(servicePincodes/560034)    │
   │               │──────────────────────────────────►│
   │               │◄── { city, state, active } ───────│
   │ "Onsite visits available in Bengaluru" + tick box │
   │ (or) "Online-only for this pincode"               │
```

One document read per check; the collection is public-read, admin-write.

## 7. Security architecture

- **Deny by default.** Firestore and Storage rules start with `allow read, write: if false`.
- **Users touch only their own data.** `leads/{uid}` readable and updatable (whitelisted
  fields: `draft`, `draftStep`, `lastSeenAt`, `name`, `email`, `status` only to
  `FORM_IN_PROGRESS`) when `request.auth.uid == uid`. `requests` creatable by the owner
  with `status == 'SUBMITTED'` and `uid == request.auth.uid`; readable by the owner;
  never updatable by the user after submission.
- **Admin via custom claim.** `request.auth.token.role == 'admin'` grants read/write on
  `leads`, `requests`, `config/*`, `servicePincodes`, `auditLogs`. Claims are set by
  `setUserRole` (callable, admin-only) or the bootstrap script.
- **Config and pincodes are public-read**, admin-write. No PII in them.
- **App Check** with reCAPTCHA v3 (Enterprise optional) on Firestore, Storage and callables
  to stop scripted abuse from outside the site.
- **Phone-OTP abuse** is rate-limited by Firebase Auth itself (per IP and per number);
  reCAPTCHA is mandatory on the client for phone sign-in.
- **No secrets in the client.** SMTP credentials live in the extension's Secret Manager
  parameters; the web app only holds the public Firebase config and App Check site key.
- **PII handling.** Phone numbers and addresses are PII under the Indian Digital Personal
  Data Protection Act 2023. A consent checkbox on the login page records
  `users.consentAt`; the privacy page states purpose (preparing and discussing a house
  plan), retention (until the user asks for deletion) and the contact for deletion requests.
  Admin can delete a lead and its requests and photos from the UI (soft delete with purge).
- **Input validation** with zod on the client and inside functions; Storage rules enforce
  `contentType.matches('image/.*')` and `size < 2 * 1024 * 1024`.
- **Audit trail.** Every admin status change, config save and delete writes `auditLogs`.
- **OWASP items that matter here:** XSS (React escapes by default; markdown for Terms is
  rendered with a sanitising renderer), broken access control (rules tests in CI), security
  misconfiguration (rules deny by default; emulator tests), sensitive data exposure (HTTPS
  only; download URLs are unguessable tokens; admin-only reads).

## 8. Scalability and performance

- **Firestore** scales horizontally; the only hot document is `counters/requests`, written
  once per submission inside a transaction — far below the 1 write/second guidance.
- **Config caching.** `config/*` documents are read with `onSnapshot` once per session and
  kept in memory; a change in admin propagates to open tabs in seconds without a redeploy.
- **Realtime admin board.** The Leads board subscribes with `limit(200)` ordered by
  `signedUpAt DESC` and paginates with `startAfter`; filters run client-side on the loaded
  page. This bounds reads to a few hundred per admin session.
- **Photos** are compressed in the browser before upload (≈ 250 KB each), so 2 000 requests
  with three photos use ~1.5 GB of the 5 GB free Storage quota.
- **Hosting** serves a ~250 KB gzipped bundle from the CDN; code-splitting separates the
  admin bundle from the public bundle so homeowners never download admin code.
- **Cloud Functions** run with `minInstances: 0`; cold starts (1–2 s) are invisible because
  both triggers are asynchronous to the user.
- **Cost guardrails.** Budget alert at ₹200; Firestore usage dashboard checked monthly;
  Storage lifecycle rule deletes photos of leads marked `NOT_INTERESTED` after 180 days
  (optional).

## 9. Reliability

- **Idempotent functions.** `onLeadCreated` uses merge semantics; `onRequestSubmitted`
  skips allocation if `requestId` is already set (retry safe) and writes the two mail
  documents with deterministic IDs (`mail/lead-{uid}`, `mail/request-{id}-owner`) so a
  retry cannot double-email.
- **Retries.** Firestore- and Auth-triggered functions are deployed with retries enabled;
  the Trigger Email extension retries SMTP failures and records delivery state on the mail
  document, which the admin can inspect.
- **Fallback notification.** If email fails, the admin dashboard still shows the lead in
  realtime; the owner can enable browser notifications on the admin tab.
- **Backups.** Weekly `gcloud firestore export` to a Cloud Storage bucket via Cloud
  Scheduler (optional; ~₹0 at this size). Photos remain in Storage with object versioning
  off; a lifecycle rule guards against accidental bulk deletes by requiring soft-delete
  first.
- **Availability.** Firebase Hosting, Firestore and Auth carry Google SLAs (≥ 99.95 %).
  No single-instance component exists.

## 10. Environments and CI/CD

| Item | Dev | Prod |
|---|---|---|
| Firebase project | `aesatech-dev` | `aesatech-prod` |
| Hosting URL | `aesatech-dev.web.app` | `aesatech.web.app` (custom domain optional later) |
| Phone Auth | Test phone numbers configured in console (no SMS) | Real OTP |
| Email | Brevo sandbox sender → developer inbox | Brevo/Resend verified sender → owner inbox |
| Secrets | Extension params in dev project | Extension params in prod project |

GitHub Actions: on pull request → lint, type-check, unit tests, rules tests on the
emulator, deploy to a Hosting **preview channel**; on merge to `main` → deploy Hosting,
rules, indexes and functions to `aesatech-dev`; manual approval job → deploy to
`aesatech-prod`. Service account JSON stored as a GitHub secret.

## 11. Observability

- **GA4 events:** `sign_in`, `wizard_step_viewed{step}`, `wizard_step_completed{step}`,
  `photo_uploaded`, `pincode_checked{serviceable}`, `request_submitted`,
  `tracker_viewed`, `support_whatsapp_clicked`. These give the drop-off funnel the owner
  will ask for.
- **Cloud Logging:** structured logs from functions with `uid` and `requestId`; log-based
  alert on any function error rate > 0 in prod.
- **Admin KPIs** (computed client-side from loaded data): new leads today, sign-ups not yet
  submitted, submitted awaiting first contact, in progress, delivered this month.
- **Budget alert** at ₹200/month to the owner's email.

## 12. Compliance

- **DPDP Act 2023.** Consent recorded at sign-in; purpose-limited privacy notice; deletion
  on request through admin; data stored in Google Cloud (Firestore location
  `asia-south1`, Mumbai). No children's data expected.
- **SMS/TRAI DLT.** OTP SMS is sent by Firebase Authentication's own provider under its
  registered templates; the business does not need its own DLT registration for OTP. If the
  owner later wants promotional SMS, that requires DLT registration and a provider.
- **No payment compliance** is needed in v1 (no PCI scope, no Razorpay policy pages).
  Terms and Privacy pages remain and are admin-editable.
- **WhatsApp.** `wa.me` links open the owner's own WhatsApp; no Business API, no template
  approval. Messages are initiated manually by the owner, so no consent regime applies
  beyond the user having asked to be contacted.

## 13. Extensibility paths (v2 and beyond)

| Extension | What changes |
|---|---|
| **Razorpay payments** | Add `createRazorpayOrder` and `razorpayWebhook` functions, `payments/` collection and the `requests.payment` block already reserved. Insert a "Pay advance" step after review. Policy pages (refund, delivery) come back. |
| **File deliverables in the app** | Add `deliverables/{requestId}/…` Storage path, admin upload component and a download list in the tracker. `deliveryLog` entries gain a `path`. |
| **WhatsApp Business API** | Replace `wa.me` deep links in notifications with Interakt/Gupshup template messages triggered from `onRequestSubmitted` and status changes. |
| **Multiple admins / roles** | `role: 'staff'` claim with reduced rules (no config writes); `assignedTo` on leads already exists. |
| **Dynamic step builder** | Steps themselves become config (`config/formSteps`); current renderer already treats options and extra questions as data. |
| **Hindi / regional language** | i18n keys in the web app; `config/formOptions` labels gain `label_hi`. |
| **Custom domain** | Buy `aesatech.com`/`.in`, add to Firebase Hosting; no code change. |

## 14. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Owner never adds a card, so Phone OTP is unavailable | Weaker lead quality (unverified phone) | Spark fallback (§3.2) with Google/email-link sign-in and phone as a required, format-validated field. Explain the trade-off up front. |
| OTP SMS cost grows with spam sign-ins | Unexpected bill | App Check + reCAPTCHA; budget alert; Firebase per-IP quotas; cap new sign-ins per day in rules via a counter if abuse appears. |
| Owner misses email notifications | Slow follow-up, lost leads | Realtime admin board with browser notifications; daily digest email of leads awaiting contact; WhatsApp Business API later. |
| `aesatech.web.app` looks less trustworthy than a `.com` | Lower conversion | Clear branding, owner's phone number visible, Google-verified sign-in; add a custom domain (≈ ₹900/year) once the funnel is proven. |
| Admin edits the form in a way that breaks validation (e.g. no active BHK options) | Wizard cannot be completed | Form builder validates before save (at least one active option per field, unique IDs); seeded defaults restorable with one click. |
| Firestore rules mistake exposes leads | Privacy breach | Rules unit tests in CI; deny-by-default; quarterly manual review; App Check. |
| Users expect to receive the plan inside the site | Confusion | Thank-you page and tracker state plainly that deliverables are shared by email/WhatsApp; delivery log shows channel and date. |
| Single owner dependency | Leads unanswered on holidays | `nextFollowUpAt` and "awaiting contact > 48 h" widget; optional second admin. |
