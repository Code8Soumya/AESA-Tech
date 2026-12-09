# AESA TECH — House Planning Lead-Generation Platform: Product Requirements Document (PRD)

| Field | Value |
|---|---|
| Document | 01-PRD.md |
| Version | 0.2 (supersedes 0.1, archived in `docs/archive-v0.1/`) |
| Date | 2026-12-07 |
| Status | Draft for client review |
| Owner | AESA TECH (business owner) |
| Author | Development team |
| Depends on | `00-ARCHITECTURE-BRIEF.md` v0.2 (canonical names and decisions) |

## 0. Change log vs v0.1

| Area | v0.1 | v0.2 |
|---|---|---|
| Business model | Online payment and in-app delivery | Lead generation: user submits requirements, owner contacts them offline |
| Payments | Razorpay checkout, webhooks, refund policy | Removed from v1. Reserved for v2 |
| Pricing | BHK × toilets × floors matrix with GST | Flat indicative price for 2 BHK and 3 BHK, optional add-on prices, global show/hide toggle |
| Form | Options in Firestore, structure in code | Admin form builder: options, labels, add-ons, extra questions all editable |
| Lead capture | Only when an order was paid | Lead created at first sign-in; owner notified immediately |
| Deliverables | Uploaded through the website | Delivered offline by email/WhatsApp/in person; admin logs the delivery |
| Hosting | Blaze plan plus purchased .com | Free Firebase Hosting default domain `aesatech.web.app`; custom domain optional later |
| Legal pages | Terms, Privacy, Refund, Delivery | Terms and Privacy only |

## 1. Vision and goals

AESA TECH ("engineering innovation solution") wants a simple website that behaves like a well-designed Google Form. A homeowner should be able to sign in with a mobile number, describe their plot and the house they want in under five minutes, and immediately know that AESA TECH will call them. The owner should see every person who signs in as a lead, with their phone number, the moment it happens, and should be able to run the whole follow-up from one admin screen with one-click call and WhatsApp buttons.

Goals for v1:

1. Capture every sign-in as a lead with a reachable phone number, even if the person never completes the form.
2. Collect complete, structured house-planning requirements (contact, plot location, land details with photos, configuration and preferences).
3. Show an indicative flat price for 2 BHK and 3 BHK so users self-qualify, while keeping other configurations open as "custom quote".
4. Give users a clear status tracker so they know where their request stands without calling.
5. Let the owner change prices, form options, questions, service pincodes and website text without a developer.
6. Run at effectively zero infrastructure cost on free hosting.

## 2. Target users and personas

**Homeowner (primary user).** Typically 28–55, in a Tier 1–3 Indian city or town, owns or is about to buy a plot, uses a mobile phone for most browsing, is comfortable with WhatsApp and UPI, and is not comfortable with long forms or technical jargon. Wants a quick idea of cost and a human to talk to.

**Business owner / admin (AESA TECH).** One person (occasionally two) who runs the business, calls leads, prepares plans with an engineer, and sends files by WhatsApp or email. Needs a single list of people to call, their details and photos, and the ability to tune the website without asking a developer.

**Developer (build persona).** Solo developer building the application with Antigravity from these documents; needs unambiguous names and behaviours.

## 3. Problem statement

Today leads arrive through phone calls and WhatsApp messages with incomplete information. The owner spends time collecting plot sizes, orientation and photos by chat, cannot see how many people showed interest but dropped off, and cannot give an instant indication of price. The website must turn interest into a structured, trackable lead with minimal friction for the user and zero manual data entry for the owner.

## 4. Scope

### 4.1 v1 (this release) — lead generation

- Sign-in with Phone OTP (primary) or Google; lead record created at first sign-in; owner notified.
- Five-step wizard: Contact → Location (pincode and onsite availability) → Land (dimensions, facing, photos) → Requirements (rendered from admin configuration) → Review and submit.
- Indicative pricing: flat 2 BHK and 3 BHK prices, optional add-on and onsite prices, global show/hide toggle, custom-quote message for other configurations.
- Thank-you page and confirmation email to the user.
- User status tracker and request detail page, including offline delivery log and notes from AESA TECH.
- Service Areas page with pincode checker.
- Help and Support page with contact card, WhatsApp button, FAQs and message form.
- Terms and Conditions and Privacy Policy pages (admin-editable).
- Admin dashboard: KPIs, leads board, requests, status management, notes, delivery log, pricing, form builder, pincodes, content, users, CSV export.
- Owner notifications by email on new lead and on submission; WhatsApp deep links for one-click messaging.

### 4.2 v1.1 (fast follow)

- Follow-up reminders (next follow-up date surfaced on the admin overview and in a daily digest email).
- Optional document upload (survey sketch, approval drawings) controlled by `allowDocumentUpload`.
- Post-delivery rating from the user.
- Hindi labels for the wizard (admin-editable translations).

### 4.3 v2 (future)

- Razorpay payments (advance or full) using the reserved `payment` field and request ID scheme.
- File deliverables hosted in the website with download tracking.
- Multiple admins with restricted roles; assignment of leads to team members.
- WhatsApp Business API notifications; SMS reminders.
- Custom domain and branded email.

## 5. User journeys

### 5.1 Homeowner, end to end

1. Lands on the homepage from a WhatsApp forward, Google search or Instagram ad. Reads the three-step explanation and sees "2 BHK from ₹X, 3 BHK from ₹Y" (if prices are shown).
2. Taps "Start your plan". Enters mobile number, receives OTP, signs in. The consent line under the button references Terms and Privacy. A lead is created silently; the owner is notified.
3. Step 1 asks for name, phone (pre-filled), email and plot address. Step 2 asks for the pincode and immediately tells them whether an onsite visit is available, with a tick box to request one.
4. Step 3 asks length, width, unit, facing, plot shape, road width and notes, and requires two or three photos. Photos are compressed on the phone before upload; a progress indicator is shown.
5. Step 4 shows the configuration options the admin has enabled (BHK, toilets, floors, style, add-ons) and any extra questions. The indicative price panel updates as they choose.
6. Step 5 shows a summary and the indicative price with the disclaimer. They tick the confirmation box and tap "Submit request".
7. The thank-you page shows the request ID, "We will call you within 24 hours", the owner's phone and WhatsApp buttons, and a link to the tracker. A confirmation email arrives.
8. Later, they open "My requests" and see the status move from Submitted to Contacted to In discussion to Design in progress to Delivered, with a line such as "Plan sent on WhatsApp on 14 Dec".

### 5.2 Business owner, end to end

1. Receives an email "New lead: +91 98xxx xxxxx signed in" within a minute. Opens the admin dashboard on their phone.
2. The Leads board shows the new person at the top with status New sign-up, a Call button and a WhatsApp button. If the person has not submitted after a while, the owner can call anyway and mark Contacted.
3. When the user submits, a second email arrives with the full summary and links. The request appears under Requests with photos, measurements and the indicative price the user saw.
4. The owner calls, discusses, marks the request Contacted then In discussion, and adds notes (private or visible to the user). After the engineer prepares the plan, the owner sends it on WhatsApp and logs the delivery (channel WhatsApp, date, optional note or link). The status becomes Delivered and the user sees it.
5. Over time the owner adjusts the flat prices, hides prices for a campaign, adds an extra question ("Do you have an approved layout?"), adds new pincodes and updates the FAQ, all from the admin screens.

## 6. Functional requirements

Priority: **M** must have for v1, **S** should have, **C** could have. Each requirement has acceptance criteria (AC).

### 6.1 Authentication and lead capture

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-01 | Users can sign in with Indian mobile number and OTP. | M | Valid 10-digit number starting 6–9 accepted; OTP verified; invalid attempts show a clear message; resend available after 30 s. |
| FR-02 | Users can sign in with Google. | M | Google account creates or reuses the same user record; email captured. |
| FR-03 | A lead record `leads/{uid}` is created on first sign-in with status `NEW_SIGNUP`, phone/email, sign-up time and source (UTM, referrer). | M | Record exists within 5 s of first sign-in, before any form interaction. Visible on the admin Leads board. |
| FR-04 | The owner is notified of every new lead. | M | Email sent within 1 minute containing phone, email (if any), time, source and a link to the lead in admin. `notifiedOwnerAt` set. |
| FR-05 | `lastSeenAt` on the lead updates on every sign-in and on each wizard autosave. | S | Admin Leads board shows "last seen" relative time. |
| FR-06 | Consent is recorded at sign-in. | M | The sign-in screen shows "By continuing you agree to our Terms and Privacy Policy"; `users.consentAt` is stored. |
| FR-07 | Users can sign out and sign back in to resume. | M | Draft and requests are visible after re-login on any device. |

### 6.2 Wizard: Step 1 — Contact

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-10 | Collect full name, mobile (pre-filled from auth), alternate phone (optional), email and plot address. | M | Validation per Business Rules §7.5; errors shown inline; Continue disabled until valid. |
| FR-11 | Autosave the draft to `leads/{uid}.draft` after each change (debounced). | M | Refreshing the page restores the draft and the current step. Lead status becomes `FORM_IN_PROGRESS` on first autosave; `draftStep` updated. |

### 6.3 Wizard: Step 2 — Location and onsite availability

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-12 | Collect 6-digit pincode and check `servicePincodes`. | M | Serviceable pincode shows a green message with city; non-serviceable shows a neutral message that online service is still available. |
| FR-13 | If serviceable, offer "I would like an onsite visit" tick box, showing the onsite fee only if configured and prices are shown. | M | `onsite.serviceable` and `onsite.requested` stored on the request. |
| FR-14 | City auto-filled from the pincode record when available. | C | City shown read-only next to the pincode. |

### 6.4 Wizard: Step 3 — Land details and photos

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-15 | Collect length, width, unit (ft or m), computed area in sq ft, facing (from config), plot shape, road width (optional), notes (optional). | M | Area recomputes live; facing options come from `config/formOptions.facingOptions` (active only). |
| FR-16 | Require between `photoMin` and `photoMax` land photos (defaults 2–3). | M | Upload blocked beyond max; Continue blocked below min; client compresses to ≤ 300 KB; progress and thumbnails shown; remove possible. |
| FR-17 | Extra questions configured with `step: "land"` are rendered here after the standard fields. | M | Questions appear in `order`; required ones block Continue. |
| FR-18 | Optional document upload when `allowDocumentUpload` is true. | C | Up to 3 PDF/JPG/PNG files ≤ 5 MB each. |

### 6.5 Wizard: Step 4 — Requirements (rendered from configuration)

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-19 | Render BHK, toilets, floors and style choices from `config/formOptions` (active options, in order, with labels). | M | Disabling an option in admin removes it from the wizard within one page load; labels change accordingly. |
| FR-20 | Render add-ons as multi-select cards with label and description; show price only if `pricing.addons[code]` is set and prices are shown. | M | Selected add-ons stored as codes in `requirements.addons`. |
| FR-21 | Render extra questions with `step: "requirements"` supporting types single, multi, text, number, yesno. | M | Answers stored in `requirements.answers[questionId]`; required enforced; help text shown. |
| FR-22 | Indicative price panel updates live with the rules in §7.1. | M | Shows flat price, listed add-ons, onsite fee and total; or "Custom quote" message; or nothing if prices hidden. Disclaimer always visible when a price is shown. |

### 6.6 Wizard: Step 5 — Review and submit

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-23 | Show a complete summary with edit links back to each step. | M | Every field entered is visible; photos shown as thumbnails. |
| FR-24 | Require confirmation "I confirm these details are accurate and I agree to be contacted by AESA TECH". | M | Submit disabled until ticked. |
| FR-25 | On submit, create `requests/{id}`, store the indicative price snapshot, set lead status `SUBMITTED`, clear the draft. | M | Request has human-readable ID `AESA-YYYYMM-XXXX`; `indicativeQuote` matches what the user saw; `formVersion` recorded. |
| FR-26 | Submission is idempotent against double taps. | M | Two rapid taps produce one request. |
| FR-27 | Owner receives a submission email with full summary, photo links and one-click call/WhatsApp links. User receives a confirmation email. | M | Both emails sent within 1 minute. |

### 6.7 Thank-you page

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-28 | Show request ID, configurable thank-you title and message, response-time promise (`thankYou.responseTimeHours`), owner phone and WhatsApp buttons, link to tracker. | M | Content editable in admin; WhatsApp link pre-fills "Hi, I just submitted request AESA-…". |

### 6.8 Status tracker (user)

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-29 | "My requests" lists the user's requests with status pill and date. | M | Sorted newest first; empty state links to Start. |
| FR-30 | Request detail shows a six-stage tracker: Submitted → Contacted → In discussion → Design in progress → Delivered → Closed, with dates. | M | Current stage highlighted; `NOT_INTERESTED` shown as "Closed" to the user. |
| FR-31 | Delivery log entries are shown to the user with channel, date and note; link shown if provided. | M | "Plan sent via WhatsApp on 14 Dec 2026". |
| FR-32 | Notes marked `visibleToUser` are shown; private notes are not. | M | Verified by rules test. |
| FR-33 | Call and WhatsApp buttons to the support number appear on the detail page. | M | WhatsApp pre-fills the request ID. |

### 6.9 Service Areas page

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-34 | Public pincode checker and list of active pincodes grouped by city. | M | Reads `servicePincodes`; updates when admin edits. |

### 6.10 Help and Support

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-35 | Contact card with name, phone (tap to call), WhatsApp button, email, hours from `config/content.support`. | M | All values editable in admin. |
| FR-36 | FAQ accordion from `config/content.faqs`. | M | Editable in admin. |
| FR-37 | Message form (name, phone, request ID optional, message) stored to `supportMessages` and emailed to the owner. | S | Confirmation toast shown. |

### 6.11 Legal pages

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-38 | Terms and Conditions and Privacy Policy rendered from markdown in `config/content`. | M | Linked from footer and sign-in screen; "last updated" shown. |

### 6.12 Admin: access and overview

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-40 | Admin area visible only to users with custom claim `role: "admin"`. | M | Non-admins get a 403 page; Firestore rules enforce the same. |
| FR-41 | Overview KPIs: new leads today, leads not yet submitted, requests awaiting first contact, in progress, delivered this month. | M | Numbers reflect live data; each tile links to the filtered list. |

### 6.13 Admin: leads board

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-42 | Table of all leads (every signed-in user) with name, phone, email, status, signed up, last seen, draft step, number of requests, next follow-up. | M | Realtime updates; default sort newest first. |
| FR-43 | One-click Call (`tel:`) and WhatsApp (`https://wa.me/91…`) buttons on every row and detail view. | M | WhatsApp pre-fills a greeting with the AESA TECH name. |
| FR-44 | Filters by status, date range, pincode/city, "not submitted only"; search by phone, name, request ID. | M | Combined filters work; result count shown. |
| FR-45 | Admin can change lead status per the state machine, set `nextFollowUpAt`, add private notes. | M | Transition rules enforced; `NOT_INTERESTED` requires a note; audit log written. |
| FR-46 | Lead detail shows the draft (if any) so the owner can see partial answers. | S | Draft fields rendered read-only. |

### 6.14 Admin: requests

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-47 | Requests table with ID, customer, configuration, pincode, onsite, indicative price, status, submitted date. Filters and search as in FR-44. | M | Row opens detail. |
| FR-48 | Request detail shows all submitted data, photos (full size on tap), answers to extra questions, indicative quote snapshot, timeline. | M | Photos load from Storage with admin access. |
| FR-49 | Status control follows the state machine; each change appends to `timeline` and updates the lead's mirrored status. | M | Invalid transitions not offered. |
| FR-50 | Notes with `visibleToUser` toggle. | M | User sees only public notes. |
| FR-51 | Log delivery: channel (email, WhatsApp, in person, other), date, note, optional link; logging a delivery offers to set status Delivered. | M | Entry appears in user tracker. |
| FR-52 | CSV export of leads and requests with current filters. | S | Columns listed in LLD; file downloads. |

### 6.15 Admin: pricing

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-53 | Toggle `showPrices`. | M | Off hides every price on the public site and wizard, and sets `indicativeQuote.shown=false` on new requests. |
| FR-54 | Edit flat price per active BHK option; blank means custom quote. | M | Defaults 2 BHK and 3 BHK; saving increments `pricing.version`. |
| FR-55 | Optional add-on prices and onsite visit fee; blank means not shown. | M | Blank values are not rendered anywhere. |
| FR-56 | Edit disclaimer and custom-quote message text. | M | Rendered under price panel and on review. |

### 6.16 Admin: form builder

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-57 | Toggle active, rename label, reorder, add and remove options for BHK, toilets, floors, facing, style. | M | Changes reflected in wizard; existing requests unaffected (they store values, not labels). |
| FR-58 | Manage add-ons: code (immutable once created), label, description, active, order. | M | Removing an add-on hides it; existing requests still show the stored code with last known label. |
| FR-59 | Manage extra questions: label, help text, type (single, multi, text, number, yesno), options for single/multi, required, active, order, step (land or requirements). | M | Preview panel renders the question as the user will see it. |
| FR-60 | Set `photoMin`, `photoMax` (1–5) and `allowDocumentUpload`. | M | Wizard enforces new limits. |
| FR-61 | Saving increments `formOptions.version`; requests record `formVersion`. | M | Visible in request detail. |

### 6.17 Admin: pincodes, content, users

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-62 | CRUD serviceable pincodes with city, state, area, active; CSV import. | M | Duplicate pincode rejected; import reports rows added/skipped. |
| FR-63 | Edit Terms, Privacy (markdown), support contact, homepage hero text and highlights, thank-you message and response time, FAQs. | M | Changes live without deploy. |
| FR-64 | Users list; grant or revoke admin via `setUserRole`. | M | Cannot revoke own admin role. |
| FR-65 | Every admin write is recorded in `auditLogs`. | S | Actor, action, target, before/after. |

### 6.18 Notifications

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| FR-66 | Owner email on new lead (FR-04) and on submission (FR-27). | M | Templates listed in LLD; from address uses the support email. |
| FR-67 | User confirmation email on submission with request ID, summary and tracker link. | M | Sent only if email present. |
| FR-68 | WhatsApp deep links everywhere a phone number is shown in admin; no WhatsApp API in v1. | M | Links open WhatsApp with pre-filled text. |

## 7. Wizard question list

Source: **Code** = fixed field in the wizard; **Config** = options/labels from `config/formOptions`.

| Step | Field | Type | Required | Source |
|---|---|---|---|---|
| 1 Contact | Full name | text | Yes | Code |
| 1 | Mobile number | phone (pre-filled) | Yes | Code |
| 1 | Alternate phone | phone | No | Code |
| 1 | Email | email | Yes | Code |
| 1 | Plot address | textarea | Yes | Code |
| 2 Location | Pincode | 6 digits | Yes | Code; checked against `servicePincodes` |
| 2 | Request onsite visit | yes/no | No (only if serviceable) | Code; fee from `config/pricing` |
| 3 Land | Length, Width | number | Yes | Code |
| 3 | Unit | ft / m | Yes | Code |
| 3 | Plot area (sq ft) | computed | — | Code |
| 3 | Facing | single | Yes | Config `facingOptions` |
| 3 | Plot shape | single (Rectangular, Square, L-shaped, Irregular) | Yes | Code |
| 3 | Road width (ft) | number | No | Code |
| 3 | Notes about the land | textarea | No | Code |
| 3 | Land photos | 2–3 images | Yes | Code; limits from Config |
| 3 | Extra questions (step land) | per config | per config | Config `extraQuestions` |
| 4 Requirements | BHK | single | Yes | Config `bhkOptions` |
| 4 | Toilets | single | Yes | Config `toiletOptions` |
| 4 | Floors | single | Yes | Config `floorOptions` |
| 4 | Style | single | No | Config `styleOptions` |
| 4 | Add-ons | multi | No | Config `addons` |
| 4 | Extra questions (step requirements), e.g. budget range, construction start, vastu importance, family size, existing drawings | per config | per config | Config `extraQuestions` |
| 5 Review | Confirmation and consent to be contacted | checkbox | Yes | Code |

Recommended seed for extra questions (all optional, step requirements): approximate construction budget (single: under ₹20 L, ₹20–40 L, ₹40–75 L, above ₹75 L), planned construction start (single: within 3 months, 3–6 months, 6–12 months, not decided), importance of vastu (single: must follow, prefer, not important), family size (number), existing drawings or approvals available (yesno).

## 8. Business rules

### 8.1 Indicative price (from Brief §9)

- If `showPrices` is false, no price is displayed anywhere and `indicativeQuote.shown` is false.
- Flat price is `pricing.flat[bhk]`. If absent, the request is a custom quote: show "Custom quote — our team will call you with a price".
- Add-on and onsite amounts are included only when configured.
- The disclaimer "Indicative price. Final quote shared by our team after discussion." is always shown with a price.
- The quote shown at submission is stored on the request and never recomputed.

### 8.2 Lead and status rules

- One lead per authenticated user, keyed by `uid`. A user may have several requests; the lead status mirrors the furthest request status.
- Automatic: sign-in → `NEW_SIGNUP`; first autosave → `FORM_IN_PROGRESS`; submit → `SUBMITTED`.
- Admin: `SUBMITTED → CONTACTED → IN_DISCUSSION → DESIGN_IN_PROGRESS → DELIVERED → CLOSED`; any → `NOT_INTERESTED` with a mandatory note; `NEW_SIGNUP`/`FORM_IN_PROGRESS → CONTACTED`; `DELIVERED → DESIGN_IN_PROGRESS` for a revision.
- Response-time promise shown to users defaults to 24 hours (configurable).

### 8.3 Pincode rules

- Pincode must be 6 digits, first digit 1–9. Only active pincodes count as serviceable. Non-serviceable users may still submit.

### 8.4 Upload limits

- Photos: `photoMin`–`photoMax` (default 2–3), JPG/PNG/WebP/HEIC accepted, compressed client-side to ≤ 300 KB and max 1600 px; server rule rejects files over 2 MB. Documents (if enabled): up to 3, PDF/JPG/PNG, ≤ 5 MB.

### 8.5 Validation

- Phone: Indian mobile, `+91` optional, 10 digits starting 6–9. Email: standard format. Name: 2–80 characters. Address: 8–300 characters. Length/width: 1–2000 in chosen unit. Road width: 0–200 ft.

### 8.6 Delivery

- Deliverables are shared offline. The website stores only the delivery log (channel, date, note, optional link). Logging a delivery prompts the admin to set status Delivered.

## 9. Non-functional requirements

| Area | Requirement |
|---|---|
| Performance | Lighthouse performance ≥ 85 on mobile 4G; first step interactive within 2.5 s; wizard completable in under 5 minutes. |
| Availability | Firebase managed services; no self-hosted servers. |
| Scalability | 10k leads, 2k requests, 5 GB photos without redesign. |
| Security | Deny-by-default Firestore and Storage rules; users access only their own lead and requests; admin via custom claim; App Check on callables; no secrets in the client. |
| Privacy | DPDP Act 2023 basics: consent at sign-in, privacy policy, data deletion on request via admin, data stored in `asia-south1`. |
| Accessibility | WCAG 2.1 AA basics: labels on all inputs, 4.5:1 contrast, keyboard navigation, focus states, 44 px touch targets. |
| Cost | Expected ₹0–₹100 per month; ₹200 budget alert. |
| Observability | GA4 events per wizard step; Cloud Logging for functions; email failures logged. |
| Maintainability | All business-editable content in Firestore config; TypeScript throughout; shared types between web and functions. |

## 10. Analytics and success metrics

Funnel events (GA4): `sign_in`, `wizard_step_view` (step 1–5), `photo_uploaded`, `request_submitted`, `thank_you_view`, `tracker_view`.

| Metric | Definition | Target (first 3 months) |
|---|---|---|
| Sign-in to submit conversion | Submitted requests ÷ new leads | ≥ 50 % |
| Drop-off per step | Leads leaving at each step | No step > 20 % |
| Time to first contact | `lastContactedAt − submittedAt` | ≤ 24 h median |
| Contact rate | Leads reaching `CONTACTED` ÷ all leads | ≥ 80 % |
| Conversion to delivered | `DELIVERED` ÷ `SUBMITTED` | ≥ 30 % |
| Median wizard time | Submit − first autosave | ≤ 5 min |

## 11. Branding and UX principles

- Wordmark "AESA TECH" with the "S" in red `#E11D2E`; tagline "engineering innovation solution" in lowercase under the wordmark. Inter typeface, near-black text, white cards, light grey background.
- One-click: every phone number is tappable; every lead row has Call and WhatsApp; the primary action on each screen is a single full-width button on mobile.
- One question group per screen, progress bar, "saved automatically" reassurance, back always available.
- Plain language, no jargon ("Which way does the road face?" rather than "orientation").
- Mobile-first; desktop shows the price panel beside the form.
- Minimal colour: red only for primary actions and the brand S; green/amber/blue pills for status.

## 12. Assumptions

- The owner will respond to leads within the promised window; the website only records status.
- One admin at launch; the owner's phone and email are the notification targets.
- The owner accepts the Blaze plan with a card and a ₹200 budget alert (fallback documented in `04-HOSTING-AND-COST.md`).
- The free `aesatech.web.app` domain is acceptable for launch.
- Placeholder prices (2 BHK ₹8,999; 3 BHK ₹12,999) will be replaced before go-live.

## 13. Out of scope (v1)

Online payments, invoices, refunds; file deliverables hosted on the site; chat; multiple admins and assignment; WhatsApp Business API; regional languages; custom domain; SEO content beyond basic metadata.

## 14. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Phone OTP SMS cost or delivery issues | Users cannot sign in | Google sign-in alternative; monitor Auth quota; fallback to Spark path if card refused |
| Owner slow to follow up | Leads go cold | Overview KPI "awaiting first contact", email notifications, v1.1 reminders |
| Spam sign-ins | Noise in leads board | App Check, OTP rate limits, filter "submitted only" |
| Free subdomain reduces trust | Lower conversion | Clear branding, real phone number on every page; buy domain later (≈ ₹900/yr) |
| Admin misconfigures form (no active BHK option) | Wizard breaks | Builder validation: at least one active option per group; preview panel |
| Photos too large on poor networks | Drop-off at step 3 | Client compression, resumable upload, allow continue after min photos |

## 15. Release plan (solo developer with Antigravity)

| Week | Deliverables |
|---|---|
| 1 | Firebase projects (dev, prod), Blaze and budget alert, Auth (phone, Google), app shell, branding, routing, `onLeadCreated`, leads board (read-only), seed config. |
| 2 | Wizard steps 1–3 with autosave, pincode check, photo compression and upload, Storage rules. |
| 3 | Step 4 rendered from `formOptions`, pricing panel, review and submit, `onRequestSubmitted`, thank-you page, emails. |
| 4 | User tracker pages, admin requests detail, status machine, notes, delivery log, pricing and form builder screens, pincodes, content editor, users. |
| 5 | Rules tests, Playwright smoke, accessibility pass, GA4 events, UAT with owner, go-live on `aesatech.web.app`. |

## 16. Glossary

| Term | Meaning |
|---|---|
| Lead | A person who signed in; one record per user in `leads/{uid}` |
| Request | A submitted requirements form, ID `AESA-YYYYMM-XXXX` |
| Indicative price | Flat price shown before discussion; not a quote |
| Custom quote | Configuration without a flat price; owner calls with a price |
| Delivery log | Record of an offline handover of the plan |
| Form builder | Admin screens that edit `config/formOptions` |
| Onsite visit | Engineer visit to the plot, available only in listed pincodes |
| DPDP | India's Digital Personal Data Protection Act, 2023 |
