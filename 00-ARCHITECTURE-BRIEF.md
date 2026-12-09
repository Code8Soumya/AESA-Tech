# AESA TECH — House Planning Lead-Generation Platform: Architecture Brief (Canonical Decisions)

> Single source of truth for naming, data models, pricing display and architecture.
> PRD / HLD / LLD / demo must stay consistent with it.
> Brand: **AESA TECH** (the "S" rendered in red `#E11D2E`). Tagline: *engineering innovation solution*.
> Version 0.2 — 2026-12-07. Supersedes v0.1 (archived in `docs/archive-v0.1/`).

---

## 0. What changed from v0.1 (client feedback)

| Area | v0.1 | v0.2 (this document) |
|---|---|---|
| Business model | Pay online, deliver through the website | **Lead generation**: user submits requirements, owner contacts them offline, deliverables sent by email/WhatsApp |
| Payments | Razorpay checkout + webhooks | **None in v1.** Payment step removed; "Review & submit" instead. Razorpay planned for v2 (design keeps the slot). |
| Pricing | Matrix BHK × toilets × floors | **Flat indicative price for 2 BHK and 3 BHK** (others = "custom quote"). Admin can switch price display on/off and set optional add-on prices. |
| Form | Structure in code, options in Firestore | **Options, labels, add-ons and extra questions fully admin-editable** (form builder). Step order still in code. |
| Lead capture | Only on paid order | **Lead record created the moment a user signs in**, owner notified, visible in admin even if the user never finishes the form. |
| Deliverables | Uploaded to the website | **Delivered offline** (email / WhatsApp / in person). Admin logs the delivery; user sees it in their status tracker. Optional file link field. |
| Hosting | Firebase Blaze + paid .com | **Free hosting** on Firebase Hosting default domain `aesatech.web.app`; custom domain optional later. |

## 1. Product in one paragraph

A "Google Form as a website": a homeowner signs in with their mobile number (or Google),
fills a short, friendly, one-question-group-per-screen wizard (contact → plot location →
land details + 2–3 photos → requirements) and submits. They immediately see an indicative
price for 2 BHK / 3 BHK, a confirmation that AESA TECH will call them, and a **status
tracker** (Submitted → Contacted → In discussion → Design in progress → Delivered → Closed).
The owner sees every sign-in as a **lead** the moment it happens, receives an email/WhatsApp
notification, and uses the admin dashboard to call/WhatsApp the lead in one click, change
status, add notes, log offline deliveries, and edit prices, form options, questions,
serviceable pincodes, support contact and legal text without a deploy.

## 2. Stack (decided)

| Layer | Choice | Why |
|---|---|---|
| Frontend | React 18 + Vite + TypeScript + Tailwind CSS + React Router | Fast, typed, minimal UI, easy to build in Antigravity |
| Hosting | **Firebase Hosting, free default domain `https://aesatech.web.app`** (also `aesatech.firebaseapp.com`) | Free SSL + CDN; custom domain can be attached later at no hosting cost (domain ≈ ₹900/yr) |
| Auth | Firebase Authentication — Phone OTP (primary) + Google Sign-In | Low-friction for Indian homeowners; phone is the key contact field |
| Database | Cloud Firestore | Serverless, realtime listeners for the admin lead board |
| File storage | Cloud Storage for Firebase (land photos, compressed client-side to ≤ 300 KB) | Same console; rules enforce size/type |
| Backend (Node.js) | Cloud Functions for Firebase 2nd gen (Node 20, TS), region `asia-south1` — **4 small functions only** | Lead-created notification, request-submitted notification, admin role, CSV export |
| Notifications to owner | Email via Firebase "Trigger Email" extension → Brevo/Resend free SMTP; WhatsApp via `wa.me` deep links (no API) | Free |
| Analytics / Monitoring | GA4, Cloud Logging, GCP budget alert (₹200/month) | Free |
| CI/CD | GitHub Actions → `firebase deploy` | Free |
| Environments | `aesatech-dev`, `aesatech-prod` Firebase projects | Isolation |

### 2.1 Billing plan decision (important for "free")

New Firebase projects require the **Blaze (pay-as-you-go)** plan for Phone Auth, Cloud
Storage and Cloud Functions. Blaze keeps the same free quotas; at lead-gen volume the
expected bill is **₹0–₹100/month** (only Phone-OTP SMS costs ≈ ₹1–₹2 each beyond the free
allowance). A credit/debit card is needed and a ₹200 budget alert is set.

**Zero-card fallback (Spark plan only)** if the owner refuses to add a card:
Google Sign-In + Email-link sign-in instead of Phone OTP; photos compressed to ≤ 150 KB
and stored as base64 inside the request document (Firestore 1 MiB doc limit, 3 photos fit);
no Cloud Functions, so lead creation is done client-side on first login and owner
notification uses the realtime admin dashboard plus EmailJS (200 emails/month free) from the
client. Documented in `04-HOSTING-AND-COST.md`; default remains Blaze.

## 3. Key decisions

| # | Decision | Rationale |
|---|---|---|
| D1 | **Lead created on first sign-in** (`leads/{uid}`), status `NEW_SIGNUP`; owner notified immediately. Updated to `FORM_IN_PROGRESS` on the first wizard autosave and `SUBMITTED` on submit. | Client requirement: every contact is a lead even if they drop off. |
| D2 | **Wizard step order in code; everything the user picks from is in Firestore `config/formOptions`** (BHK, toilets, floors, facing, style, add-ons, extra questions, labels, help text, active flags). Admin edits via a form builder. | "Google form as a website" that the owner can tune without a developer. |
| D3 | **Flat indicative pricing**: `config/pricing.flat[bhkValue]` (defaults 2 BHK, 3 BHK). Other BHK values show "Custom quote — our team will call you". `showPrices` toggle hides all prices. Optional add-on and onsite-visit prices default to blank (not shown). | Client wants flat 2/3 BHK prices but keeps the customization options as requirement capture. |
| D4 | **Indicative price snapshot stored on the request** (`indicativeQuote`) | The owner must see what the user was shown when calling them. |
| D5 | **No payments in v1.** Submit replaces Pay. Request IDs, status machine and data model leave room for `payment` later (v2 Razorpay). | Client decision. |
| D6 | **Deliverables are offline.** Admin logs `deliveryLog` entries (channel email/WhatsApp/in-person/other, date, note, optional link). Status tracker shows them to the user. No file hosting required in v1. | Client decision; keeps storage and rules minimal. |
| D7 | **Admin identified by custom claim `role: "admin"`**, set with `scripts/setAdmin.ts`. | Standard; enforced in rules and functions. |
| D8 | **Onsite service by pincode** in `servicePincodes`; public Service Areas page; wizard flags `onsite.serviceable` and lets the user tick "I would like an onsite visit". | Unchanged from v0.1. |
| D9 | **Status is a strict state machine** (§6), one machine shared by lead and request. | Clear tracker for user and owner. |
| D10 | **Legal pages** (Terms, Privacy) still required (DPDP consent on sign-in). Refund/delivery policies removed until payments return. | No payments → fewer mandatory pages. |
| D11 | Mobile-first, minimal UI, one group per screen, progress bar, autosave, resume later, one-tap call/WhatsApp buttons everywhere. | "One-click type website". |

## 4. Firestore data model (canonical names)

```
users/{uid}                          # auth mirror
  uid, phone?, email?, displayName?, role: "user"|"admin", consentAt, createdAt, lastLoginAt

leads/{uid}                          # one per signed-in person (D1) — the owner's CRM row
  uid, phone?, email?, name?, city?, pincode?,
  status: LeadStatus (see §6),
  draftStep?: number, draftRequestId?: string,
  requestIds: string[],              # submitted requests
  source: { utm_source?, utm_medium?, utm_campaign?, referrer? },
  notes: [ { by, at, text } ],       # owner's call notes (private)
  nextFollowUpAt?, lastContactedAt?,
  notifiedOwnerAt?,                  # set by onLeadCreated
  signedUpAt, lastSeenAt, updatedAt

requests/{requestId}                 # requestId = "AESA-YYYYMM-XXXX"
  requestId, uid, status: RequestStatus (see §6),
  contact: { name, phone, email?, altPhone?, address, city?, pincode },
  land: { length, width, unit: "ft"|"m", areaSqft, facing, roadWidthFt?, plotShape, notes?,
          photos: [ { path, url, name, sizeBytes, contentType, uploadedAt } ] (2–3) },
  requirements: { bhk, toilets, floors, style?, addons: string[], answers: { [questionId]: value } },
  onsite: { serviceable: boolean, requested: boolean },
  indicativeQuote: { shown: boolean, currency: "INR", lineItems: [ { code, label, amount|null } ],
                     total: number|null, isCustomQuote: boolean, pricingVersion, computedAt },  # D4
  deliveryLog: [ { id, channel: "email"|"whatsapp"|"in_person"|"other", at, note?, link?, by } ],  # D6
  notes: [ { by, at, text, visibleToUser: boolean } ],
  timeline: [ { status, at, by } ],
  formVersion, submittedAt, createdAt, updatedAt
  payment?: null                      # reserved for v2

config/pricing
  version, currency: "INR", showPrices: boolean,
  flat: { "2": 8999, "3": 12999 },     # key = bhk value as string; absent → custom quote
  addons: { [code]: number },          # optional; blank = not priced
  onsiteVisitFee?: number,
  disclaimer: "Indicative price. Final quote shared by our team after discussion.",
  updatedAt, updatedBy

config/formOptions                    # admin form builder (D2)
  version,
  bhkOptions:    [ { value: 2, label: "2 BHK", active: true, order } ... ],
  toiletOptions: [ { value: 1, label: "1", active } ... ],
  floorOptions:  [ { value: 1, label: "Ground only", active } ... ],
  facingOptions: [ { value: "E", label: "East", active } ... ],
  styleOptions:  [ { value: "modern", label: "Modern", active } ... ],
  addons:        [ { code, label, description, active, order } ... ],
  extraQuestions:[ { id, label, helpText?, type: "single"|"multi"|"text"|"number"|"yesno",
                     options?: [ { value, label } ], required, active, order, step: "land"|"requirements" } ],
  plotShapeOptions: [ { value, label, active } ... ],
  labels: { [fieldKey]: string },        # optional overrides for built-in field labels/help text
  photoMin: 2, photoMax: 3, allowDocumentUpload: false,
  updatedAt, updatedBy

config/content
  terms (markdown), privacy (markdown),
  support: { contactName, phone, whatsapp, email, hours },
  homepage: { heroTitle, heroSubtitle, highlights: [...] },
  thankYou: { title, message, responseTimeHours: 24 },
  ownerNotifyEmail: string,              # where new-lead / new-request emails go
  faqs: [ { q, a } ],
  updatedAt

servicePincodes/{pincode}
  pincode, city, state, area?, active, updatedAt

supportMessages/{id}                  # Help & Support form submissions
  uid?, name, phone, email?, requestId?, message, status: "open"|"closed", createdAt

auditLogs/{logId}
  actorUid, action, targetPath, before?, after?, at

counters/requests                     # { yyyymm: "202612", seq: 12 } for request IDs
```

## 5. Cloud Storage layout & limits

```
uploads/{uid}/{requestId}/photos/{fileName}   # owner uid write; jpg/png/webp ≤ 2 MB after client compression; max 3
```
Admin reads all. Nothing else is stored in v1.

## 6. Status state machine (shared)

```
LeadStatus    = NEW_SIGNUP | FORM_IN_PROGRESS | SUBMITTED | CONTACTED | IN_DISCUSSION
              | DESIGN_IN_PROGRESS | DELIVERED | CLOSED | NOT_INTERESTED
RequestStatus = SUBMITTED | CONTACTED | IN_DISCUSSION | DESIGN_IN_PROGRESS | DELIVERED | CLOSED | NOT_INTERESTED

System transitions (automatic):
  (sign-in) → NEW_SIGNUP  → (first autosave) FORM_IN_PROGRESS → (submit) SUBMITTED

Admin transitions:
  SUBMITTED ──► CONTACTED ──► IN_DISCUSSION ──► DESIGN_IN_PROGRESS ──► DELIVERED ──► CLOSED
  any ──► NOT_INTERESTED (requires a note)
  NEW_SIGNUP / FORM_IN_PROGRESS ──► CONTACTED  (owner called a lead who never submitted)
  DELIVERED ──► DESIGN_IN_PROGRESS (revision, logged in notes)

The lead's status always mirrors the furthest status among its requests.
User-visible tracker shows: Submitted → Contacted → In discussion → Design in progress → Delivered → Closed.
```

## 7. Cloud Functions (Node 20, TS, asia-south1)

| Function | Trigger | Purpose |
|---|---|---|
| `onLeadCreated` | Auth `onCreate` (beforeSignIn not needed) | Creates `users/{uid}` and `leads/{uid}` (status `NEW_SIGNUP`), writes a `mail/` doc → owner email "New lead: +91…", sets `notifiedOwnerAt`. |
| `onRequestSubmitted` | Firestore `requests/{id}` onCreate | Allocates `requestId` (transaction on `counters/requests`), updates `leads/{uid}` (`requestIds`; status moved to `SUBMITTED` unless already further along), emails owner (full summary + call/WhatsApp links) and user (confirmation + what happens next). |
| `setUserRole` | HTTPS callable (admin only) | Grants/revokes `role: admin`. |
| `exportLeadsCsv` | HTTPS callable (admin) | CSV of leads + requests with filters. |

Client-side (no function): wizard autosave to `requests/{draftId}` with `status: "DRAFT"` is **not** used; drafts live in `leads/{uid}.draft` (object) to keep rules simple and avoid draft documents in `requests`. On submit the client creates the `requests` document.

## 8. Frontend route map

```
/                      Landing: hero, how it works (3 steps), flat prices (if showPrices), pincode check, CTA
/login                 Phone OTP / Google (+ DPDP consent line)
/start                 Wizard: contact → location → land → requirements → review & submit
/thank-you/:requestId  Confirmation: request ID, what happens next, owner contact, tracker link
/requests              My requests (list with status pill)
/requests/:id          Status tracker, submitted details, delivery log, notes from AESA TECH, call/WhatsApp buttons
/service-areas         Pincode checker + list
/support               Help & Support: contact card, WhatsApp button, FAQs, message form
/terms  /privacy
/admin                 KPIs: new leads today, not-yet-submitted, awaiting first contact, in progress, delivered
/admin/leads           All signed-in users; filters; one-click Call / WhatsApp; status; next follow-up; notes
/admin/requests        Submitted requests table; filters; search
/admin/requests/:id    Full details + photos, status control, notes (public/private), log delivery
/admin/pricing         showPrices toggle, flat prices per active BHK option, optional add-on/onsite prices, disclaimer
/admin/form            Form builder: toggle/rename/add/remove options; add/edit/reorder extra questions; photo limits
/admin/pincodes        CRUD serviceable pincodes (+ CSV import)
/admin/content         Terms, privacy, support contact, homepage text, thank-you message, FAQs
/admin/users           Users list, grant admin
```

## 9. Indicative price logic (client-side, shared `pricing.ts`)

```
if (!pricing.showPrices) → shown=false, total=null
flat = pricing.flat[String(bhk)]
if (flat === undefined) → isCustomQuote=true, total=null, lineItems=[{code:"base", label:`${bhkLabel} plan`, amount:null}]
else
  lineItems = [ {base, flat} ]
           + addons where pricing.addons[code] defined
           + onsite fee if onsite.requested && pricing.onsiteVisitFee defined
  total = Σ amounts
Always show pricing.disclaimer under the price.
```

## 10. Non-functional targets

- Mobile-first; Lighthouse ≥ 85 on 4G; wizard completable in < 5 minutes.
- Owner notified within 1 minute of sign-in and of submission.
- Scale target without redesign: 10k leads, 2k requests, 5 GB photos.
- Security: deny-by-default rules; users read/write only their own lead/requests; admin via claim; App Check; DPDP consent recorded (`users.consentAt`).
- Cost guardrail: ₹200/month budget alert; expected ₹0–₹100.
- Backups: weekly scheduled Firestore export (optional, ~₹0).

## 11. Repository layout

```
aesa-tech/
  apps/web/            React + Vite (src/pages, src/features/wizard, src/features/admin, src/lib/firebase.ts, src/lib/pricing.ts)
  functions/           Cloud Functions (src/index.ts, src/leads.ts, src/requests.ts, src/email.ts, src/schemas.ts)
  firestore.rules  storage.rules  firestore.indexes.json  firebase.json  .firebaserc
  scripts/             setAdmin.ts, seedConfig.ts
  docs/                PRD, HLD, LLD, hosting & cost, open questions; archive-v0.1/
  demo/index.html      Single-file client demo
```
