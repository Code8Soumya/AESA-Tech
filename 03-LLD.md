# AESA TECH — Low-Level Design (LLD) v0.2 — Lead-Generation Platform

> Implementation-ready detail for the stack and decisions fixed in `00-ARCHITECTURE-BRIEF.md` v0.2.
> A developer using Antigravity should be able to build the application module by module from this document.
> Where this LLD and the Brief disagree, the Brief wins and this document must be corrected.

---

## 1. Document control and conventions

| Item | Value |
|---|---|
| Version | 0.2 (supersedes 0.1, archived in `docs/archive-v0.1/03-LLD.md`) |
| Date | 2026-12-07 |
| Status | Draft for build start |
| Brand constants | Wordmark `AESA TECH`, "S" in `#E11D2E`; tagline *engineering innovation solution* |

### 1.1 Change log vs v0.1

| Area | v0.1 | v0.2 |
|---|---|---|
| Payments | Razorpay callable + webhook, `payments` collection, `PENDING_PAYMENT`/`PAID` states | **Removed.** `Request.payment?: null` reserved. See §18 for the v2 extension note. |
| Core entity | `orders` | `leads` (one per signed-in user, created at sign-in) + `requests` (submitted forms) |
| Pricing | Server-side `computeQuote`, BHK × toilets matrix, floor multiplier, GST | Client-side `indicativeQuote()` with flat 2 BHK / 3 BHK prices, `showPrices` toggle, custom-quote path |
| Deliverables | Admin uploads to Storage, user downloads | **Offline.** Admin logs `deliveryLog` entries (channel, date, note, optional link) |
| Form | Options list in Firestore, structure in code | Full form builder: options, labels, add-ons and extra questions are data (`config/formOptions`) rendered by `QuestionRenderer` |
| Functions | 8 | 4: `onLeadCreated`, `onRequestSubmitted`, `setUserRole`, `exportLeadsCsv` |
| Storage | photos, documents, deliverables | photos only, ≤ 2 MB, max 3 |
| Hosting | Blaze + paid `.com` | Blaze (₹0 expected, ₹200 alert) on free `aesatech.web.app`; Spark-only fallback documented in §16 |

### 1.2 Conventions

- TypeScript strict everywhere. Shared code (types, schemas, pricing, status) lives in `packages/shared` and has **no Firebase imports**.
- Timestamps: Firestore `Timestamp` in the database, ISO strings in the UI layer. Types below use `Timestamp` for stored fields.
- IDs: `leads/{uid}` keyed by Firebase Auth uid; `requests/{autoId}` with a human-readable `requestId` field `AESA-YYYYMM-XXXX` allocated by `onRequestSubmitted`.
- Status enums are UPPER_SNAKE in data; labels are mapped in `shared/status.ts`.
- Region for all Functions and Firestore: `asia-south1`.

---

## 2. Repository and file structure

```
aesa-tech/
├─ .firebaserc
├─ firebase.json
├─ firestore.rules
├─ firestore.indexes.json
├─ storage.rules
├─ package.json                        # npm workspaces: apps/web, functions, packages/shared
├─ packages/shared/
│  ├─ package.json
│  └─ src/
│     ├─ types.ts                      # §3
│     ├─ schemas.ts                    # §12 zod schemas incl. runtime schema builder from formOptions
│     ├─ pricing.ts                    # §7 indicativeQuote()
│     ├─ status.ts                     # §9.2 LeadStatus/RequestStatus machine, labels, order
│     ├─ links.ts                      # tel:/wa.me link builders (§8.9)
│     └─ constants.ts                  # regexes, limits
├─ apps/web/
│  ├─ index.html  vite.config.ts  tailwind.config.ts  postcss.config.js  tsconfig.json  .env.example
│  └─ src/
│     ├─ main.tsx  App.tsx             # router (§8.1)
│     ├─ lib/firebase.ts               # initializeApp, auth, db, storage, functions, appCheck, emulator switch
│     ├─ lib/callables.ts              # typed httpsCallable wrappers (setUserRole, exportLeadsCsv)
│     ├─ lib/upload.ts                 # compress + uploadBytesResumable (§8.7)
│     ├─ lib/analytics.ts              # GA4 logEvent helpers
│     ├─ lib/format.ts                 # INR, dates, phone masking
│     ├─ hooks/useAuth.ts useLead.ts useMyRequests.ts useRequest.ts useConfig.ts usePincode.ts
│     ├─ store/wizardStore.ts          # zustand draft store with autosave (§8.3)
│     ├─ components/
│     │  ├─ layout/AppShell.tsx Header.tsx Footer.tsx Logo.tsx
│     │  ├─ ui/Button.tsx Input.tsx Select.tsx Textarea.tsx ChoiceChips.tsx CheckboxCards.tsx Badge.tsx Toast.tsx Skeleton.tsx EmptyState.tsx ErrorState.tsx Modal.tsx
│     │  ├─ wizard/Stepper.tsx StepContact.tsx StepLocation.tsx StepLand.tsx StepRequirements.tsx StepReview.tsx QuestionRenderer.tsx
│     │  ├─ PincodeChecker.tsx PhotoUploader.tsx IndicativePriceCard.tsx ReviewSummary.tsx SubmitButton.tsx CallWhatsAppButtons.tsx
│     │  ├─ requests/StatusTracker.tsx DeliveryLogList.tsx NotesFromTeam.tsx
│     │  └─ admin/KpiCard.tsx DataTable.tsx LeadsBoard.tsx RequestsTable.tsx StatusControl.tsx NotesPanel.tsx DeliveryLogForm.tsx FollowUpPicker.tsx PricingEditor.tsx FormBuilder.tsx OptionListEditor.tsx QuestionEditor.tsx PincodeManager.tsx ContentEditor.tsx MarkdownEditor.tsx
│     ├─ pages/
│     │  ├─ Landing.tsx Login.tsx Wizard.tsx ThankYou.tsx MyRequests.tsx RequestDetail.tsx ServiceAreas.tsx Support.tsx LegalPage.tsx NotFound.tsx
│     │  └─ admin/Dashboard.tsx AdminLeads.tsx AdminRequests.tsx AdminRequestDetail.tsx AdminPricing.tsx AdminForm.tsx AdminPincodes.tsx AdminContent.tsx AdminUsers.tsx
│     ├─ guards/RequireAuth.tsx RequireAdmin.tsx
│     └─ styles/index.css
├─ functions/
│  ├─ package.json  tsconfig.json
│  └─ src/
│     ├─ index.ts                      # setGlobalOptions + exports
│     ├─ admin.ts                      # firebase-admin init
│     ├─ util.ts                       # assertAuth, assertAdmin, maskPhone
│     ├─ leads.ts                      # onLeadCreated
│     ├─ requests.ts                   # onRequestSubmitted, requestId allocation
│     ├─ adminFns.ts                   # setUserRole, exportLeadsCsv
│     └─ email.ts                      # mail doc writers + templates
├─ scripts/seedConfig.ts  scripts/setAdmin.ts
├─ .github/workflows/deploy.yml
├─ docs/
└─ demo/index.html
```

### 2.1 `firebase.json`

```json
{
  "hosting": {
    "public": "apps/web/dist",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }],
    "headers": [
      { "source": "**/*.@(js|css|woff2)", "headers": [{ "key": "Cache-Control", "value": "max-age=31536000,immutable" }] }
    ]
  },
  "firestore": { "rules": "firestore.rules", "indexes": "firestore.indexes.json" },
  "storage": { "rules": "storage.rules" },
  "functions": [{ "source": "functions", "codebase": "default", "runtime": "nodejs20",
                  "predeploy": ["npm --prefix functions run build"] }],
  "emulators": {
    "auth": { "port": 9099 }, "firestore": { "port": 8080 }, "storage": { "port": 9199 },
    "functions": { "port": 5001 }, "hosting": { "port": 5000 }, "ui": { "enabled": true }
  }
}
```

### 2.2 `.firebaserc`

```json
{ "projects": { "default": "aesatech-dev", "dev": "aesatech-dev", "prod": "aesatech-prod" } }
```

### 2.3 `apps/web/vite.config.ts`

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";
export default defineConfig({
  plugins: [react()],
  resolve: { alias: { "@": path.resolve(__dirname, "src"), "@shared": path.resolve(__dirname, "../../packages/shared/src") } },
  build: { sourcemap: false, target: "es2020" },
});
```

### 2.4 `apps/web/tailwind.config.ts`

```ts
import type { Config } from "tailwindcss";
export default {
  content: ["./index.html", "./src/**/*.{ts,tsx}"],
  theme: { extend: {
    colors: { brand: { DEFAULT: "#E11D2E", dark: "#B91424", soft: "#FDECEE" }, ink: "#111827", muted: "#6B7280" },
    fontFamily: { sans: ["Inter", "system-ui", "sans-serif"] },
    borderRadius: { xl: "14px", "2xl": "20px" },
  } },
  plugins: [],
} satisfies Config;
```

### 2.5 `apps/web/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020", "lib": ["ES2020", "DOM", "DOM.Iterable"], "module": "ESNext",
    "moduleResolution": "Bundler", "jsx": "react-jsx", "strict": true, "noUnusedLocals": true,
    "skipLibCheck": true, "baseUrl": ".",
    "paths": { "@/*": ["src/*"], "@shared/*": ["../../packages/shared/src/*"] }
  },
  "include": ["src", "../../packages/shared/src"]
}
```

### 2.6 `apps/web/.env.example`

```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=aesatech-dev.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=aesatech-dev
VITE_FIREBASE_STORAGE_BUCKET=aesatech-dev.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
VITE_RECAPTCHA_SITE_KEY=            # App Check (reCAPTCHA v3)
VITE_FUNCTIONS_REGION=asia-south1
VITE_USE_EMULATORS=false
# Spark-only fallback (§16) — leave blank on Blaze
VITE_EMAILJS_PUBLIC_KEY=
VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_TEMPLATE_NEW_LEAD=
VITE_EMAILJS_TEMPLATE_NEW_REQUEST=
```

No secrets are exposed to the browser. The only server secret is the SMTP connection for the Trigger Email extension (§6.0).

### 2.7 `functions/tsconfig.json`

```json
{
  "compilerOptions": { "module": "NodeNext", "moduleResolution": "NodeNext", "target": "ES2022", "outDir": "lib",
    "strict": true, "esModuleInterop": true, "sourceMap": true, "rootDir": "..",
    "paths": { "@shared/*": ["../packages/shared/src/*"] } },
  "include": ["src", "../packages/shared/src"]
}
```

---

## 3. Shared TypeScript types (`packages/shared/src/types.ts`)

```ts
// Timestamp is the Firestore Timestamp type on both client and admin SDKs; the shared package
// declares a structural alias so it stays free of Firebase imports.
export type Timestamp = { seconds: number; nanoseconds: number; toDate(): Date };

export type Role = "user" | "admin";

export interface User {
  uid: string;
  phone?: string;              // E.164, e.g. "+919876543210"
  email?: string;
  displayName?: string;
  role: Role;
  consentAt?: Timestamp;       // DPDP consent recorded at first sign-in
  createdAt: Timestamp;
  lastLoginAt: Timestamp;
}

export type LeadStatus =
  | "NEW_SIGNUP" | "FORM_IN_PROGRESS" | "SUBMITTED" | "CONTACTED" | "IN_DISCUSSION"
  | "DESIGN_IN_PROGRESS" | "DELIVERED" | "CLOSED" | "NOT_INTERESTED";

export type RequestStatus = Exclude<LeadStatus, "NEW_SIGNUP" | "FORM_IN_PROGRESS">;

export interface Note { by: string; at: Timestamp; text: string; visibleToUser?: boolean }

export interface LeadSource { utm_source?: string; utm_medium?: string; utm_campaign?: string; referrer?: string }

export interface WizardDraft {
  step: 1 | 2 | 3 | 4 | 5;
  contact?: Partial<Contact>;
  onsite?: Partial<Onsite> & { checked?: boolean };
  land?: Partial<Land>;
  requirements?: Partial<Requirements>;
  agree?: boolean;
  updatedAt: Timestamp;
}

export interface Lead {
  uid: string;
  phone?: string;
  email?: string;
  name?: string;
  city?: string;
  pincode?: string;
  status: LeadStatus;
  draft?: WizardDraft | null;    // autosaved wizard state (client-owned)
  draftStep?: number;
  requestIds: string[];          // human-readable requestIds of submitted requests
  source: LeadSource;
  notes: Note[];                 // owner's private call notes
  nextFollowUpAt?: Timestamp | null;
  lastContactedAt?: Timestamp | null;
  notifiedOwnerAt?: Timestamp;   // set by onLeadCreated
  signedUpAt: Timestamp;
  lastSeenAt: Timestamp;
  updatedAt: Timestamp;
}

export interface Contact {
  name: string;
  phone: string;                 // E.164
  email?: string;
  altPhone?: string;
  address: string;               // free text, 8–200 chars
  city?: string;
  pincode: string;               // 6 digits
}

export type LengthUnit = "ft" | "m";

export interface LandPhoto {
  path: string;                  // Storage object path
  url: string;                   // download URL
  name: string;
  sizeBytes: number;
  contentType: string;
  uploadedAt: Timestamp | string;
}

export interface Land {
  length: number;
  width: number;
  unit: LengthUnit;
  areaSqft: number;              // derived client-side
  facing: string;                // value from formOptions.facingOptions
  roadWidthFt?: number;
  plotShape: string;             // value from formOptions.plotShapeOptions
  notes?: string;
  photos: LandPhoto[];           // photoMin..photoMax
}

export type AnswerValue = string | number | boolean | string[];

export interface Requirements {
  bhk: number;                   // value from formOptions.bhkOptions
  toilets: number;
  floors: number;
  style?: string;
  addons: string[];              // addon codes
  answers: Record<string, AnswerValue>;   // extraQuestions by id
}

export interface Onsite { serviceable: boolean; requested: boolean }

export interface QuoteLineItem { code: string; label: string; amount: number | null }

export interface IndicativeQuote {
  shown: boolean;                // false when pricing.showPrices === false
  currency: "INR";
  lineItems: QuoteLineItem[];
  total: number | null;          // null when !shown or isCustomQuote
  isCustomQuote: boolean;
  disclaimer: string;
  pricingVersion: number;
  computedAt: Timestamp | string;
}

export type DeliveryChannel = "email" | "whatsapp" | "in_person" | "other";

export interface DeliveryLogEntry {
  id: string;
  channel: DeliveryChannel;
  at: Timestamp;                 // when it was sent (admin-entered date)
  note?: string;                 // e.g. "Ground floor plan v1 + elevation"
  link?: string;                 // optional Drive/WeTransfer link
  by: string;                    // admin uid
  createdAt: Timestamp;
}

export interface TimelineEntry { status: RequestStatus; at: Timestamp; by: "system" | string }

export interface Request {
  id?: string;                   // Firestore doc id (not stored)
  requestId: string | null;      // "AESA-YYYYMM-XXXX"; null until onRequestSubmitted allocates it
  uid: string;
  status: RequestStatus;
  contact: Contact;
  land: Land;
  requirements: Requirements;
  onsite: Onsite;
  indicativeQuote: IndicativeQuote;
  deliveryLog: DeliveryLogEntry[];
  notes: Note[];                 // admin notes; visibleToUser controls user visibility
  timeline: TimelineEntry[];
  formVersion: number;           // formOptions.version used
  submittedAt: Timestamp;
  createdAt: Timestamp;
  updatedAt: Timestamp;
  payment?: null;                // reserved for v2 (Razorpay)
}

// ---------- config ----------
export interface PricingConfig {
  version: number;
  currency: "INR";
  showPrices: boolean;
  flat: Record<string, number>;          // key = String(bhk value); absent → custom quote
  addons: Record<string, number>;        // optional per addon code; absent → not priced
  onsiteVisitFee?: number;
  disclaimer: string;
  updatedAt: Timestamp;
  updatedBy: string;
}

export interface Option<V = string | number> { value: V; label: string; active: boolean; order: number; helpText?: string }

export interface AddonOption { code: string; label: string; description?: string; active: boolean; order: number }

export type QuestionType = "single" | "multi" | "text" | "number" | "yesno";

export interface ExtraQuestion {
  id: string;                    // slug, e.g. "q_budget"
  label: string;
  helpText?: string;
  type: QuestionType;
  options?: { value: string; label: string }[];   // single/multi
  required: boolean;
  active: boolean;
  order: number;
  step: "land" | "requirements";
  min?: number; max?: number;    // number type
  maxLength?: number;            // text type
}

export interface FormOptionsConfig {
  version: number;
  bhkOptions: Option<number>[];
  toiletOptions: Option<number>[];
  floorOptions: Option<number>[];
  facingOptions: Option<string>[];
  plotShapeOptions: Option<string>[];
  styleOptions: Option<string>[];
  addons: AddonOption[];
  extraQuestions: ExtraQuestion[];
  photoMin: number;              // 2
  photoMax: number;              // 3
  allowDocumentUpload: boolean;  // false in v1
  labels?: Partial<Record<"bhk" | "toilets" | "floors" | "facing" | "plotShape" | "style" | "addons", string>>;
  updatedAt: Timestamp;
  updatedBy: string;
}

export interface ContentConfig {
  terms: string;                 // markdown
  privacy: string;               // markdown
  support: { contactName: string; phone: string; whatsapp: string; email: string; hours: string };
  homepage: { heroTitle: string; heroSubtitle: string; highlights: string[] };
  thankYou: { title: string; message: string; responseTimeHours: number };
  faqs: { q: string; a: string }[];
  ownerNotifyEmail: string;      // where lead/request emails go
  updatedAt: Timestamp;
}

export interface ServicePincode { pincode: string; city: string; state: string; area?: string; active: boolean; updatedAt: Timestamp }

export interface AuditLog { actorUid: string; action: string; targetPath: string; before?: unknown; after?: unknown; at: Timestamp }

export interface Counter { yyyymm: string; seq: number }
```

---

## 4. Firestore schema detail

### 4.1 Collections

| Collection / doc | Field | Type | Required | Validation / notes | Written by |
|---|---|---|---|---|---|
| `users/{uid}` | `uid, role, phone?, email?, displayName?, consentAt?, createdAt, lastLoginAt` | see §3 | uid, role | `role` only writable by admin/function | `onLeadCreated` (create), client (`lastLoginAt`, `displayName`, `consentAt`), admin |
| `leads/{uid}` | all `Lead` fields | §3 | uid, status, requestIds, source, notes, signedUpAt, lastSeenAt | owner may update only `draft, draftStep, lastSeenAt, name, email, city, pincode, updatedAt`; status changes by function/admin only, **except** the system transition NEW_SIGNUP→FORM_IN_PROGRESS which the owner may make once | `onLeadCreated` (create), client (allowed fields), admin |
| `requests/{autoId}` | all `Request` fields | §3 | all except `requestId` (null at create) | create by owner with `status == 'SUBMITTED'`, `photos.size()` within `photoMin..photoMax`, `deliveryLog == []`, `notes == []`, `timeline.size() == 1`; users cannot update; admin updates `status, notes, deliveryLog, timeline, updatedAt` | client (create), `onRequestSubmitted` (requestId, lead sync), admin |
| `config/pricing` | `PricingConfig` | §3 | all | `version` strictly increases on write | admin |
| `config/formOptions` | `FormOptionsConfig` | §3 | all | `version` strictly increases; option `value`s unique per list; question `id`s unique | admin |
| `config/content` | `ContentConfig` | §3 | all | — | admin |
| `servicePincodes/{pincode}` | `ServicePincode` | §3 | all | doc id == `pincode`, `^[1-9][0-9]{5}$` | admin |
| `counters/requests` | `Counter` | §3 | yyyymm, seq | transaction only | `onRequestSubmitted` |
| `auditLogs/{autoId}` | `AuditLog` | §3 | all | append-only | admin client, functions |
| `mail/{autoId}` | Trigger Email shape (§10) | — | — | functions only | functions |

Denormalisation choices: `leads.requestIds` and `leads.status` mirror requests so the Leads board needs no joins. `contact` is copied into each request (a user may submit for different plots). `indicativeQuote` and `formVersion` are snapshots.

### 4.2 Composite indexes (`firestore.indexes.json`)

```json
{
  "indexes": [
    { "collectionGroup": "leads", "queryScope": "COLLECTION",
      "fields": [ { "fieldPath": "status", "order": "ASCENDING" }, { "fieldPath": "signedUpAt", "order": "DESCENDING" } ] },
    { "collectionGroup": "leads", "queryScope": "COLLECTION",
      "fields": [ { "fieldPath": "nextFollowUpAt", "order": "ASCENDING" }, { "fieldPath": "status", "order": "ASCENDING" } ] },
    { "collectionGroup": "requests", "queryScope": "COLLECTION",
      "fields": [ { "fieldPath": "status", "order": "ASCENDING" }, { "fieldPath": "submittedAt", "order": "DESCENDING" } ] },
    { "collectionGroup": "requests", "queryScope": "COLLECTION",
      "fields": [ { "fieldPath": "uid", "order": "ASCENDING" }, { "fieldPath": "submittedAt", "order": "DESCENDING" } ] },
    { "collectionGroup": "requests", "queryScope": "COLLECTION",
      "fields": [ { "fieldPath": "contact.pincode", "order": "ASCENDING" }, { "fieldPath": "submittedAt", "order": "DESCENDING" } ] }
  ],
  "fieldOverrides": []
}
```

Single-field queries (`leads` by `signedUpAt desc`, `requests` by `requestId ==`) use automatic indexes.

### 4.3 Request ID allocation

The client creates `requests/{autoId}` with `requestId: null`. `onRequestSubmitted` allocates the human-readable ID in a transaction on `counters/requests` so IDs are gap-free per month and never duplicated:

```ts
// functions/src/requests.ts (excerpt)
export async function allocateRequestId(tx: Transaction): Promise<string> {
  const ref = db.doc("counters/requests");
  const snap = await tx.get(ref);
  const yyyymm = new Date().toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" }).slice(0, 7).replace("-", ""); // "202612"
  const cur = snap.exists ? (snap.data() as Counter) : { yyyymm, seq: 0 };
  const seq = cur.yyyymm === yyyymm ? cur.seq + 1 : 1;
  tx.set(ref, { yyyymm, seq });
  return `AESA-${yyyymm}-${String(seq).padStart(4, "0")}`;
}
```

The UI shows the Firestore auto-id-based URL `/requests/{autoId}` immediately and the `requestId` appears within ~1–3 s via the realtime listener; the Thank-You page shows a skeleton until then.

---

## 5. Security rules

### 5.1 `firestore.rules`

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // ---------- helpers ----------
    function signedIn() { return request.auth != null; }
    function isAdmin() { return signedIn() && request.auth.token.role == 'admin'; }
    function isOwner(uid) { return signedIn() && request.auth.uid == uid; }
    function incoming() { return request.resource.data; }
    function existing() { return resource.data; }
    function changedKeys() { return incoming().diff(existing()).affectedKeys(); }
    function validPincode(p) { return p is string && p.matches('^[1-9][0-9]{5}$'); }
    function validPhone(p) { return p is string && p.matches('^\\+91[6-9][0-9]{9}$'); }
    function formOptions() { return get(/databases/$(database)/documents/config/formOptions).data; }

    // ---------- users ----------
    match /users/{uid} {
      allow read: if isOwner(uid) || isAdmin();
      // create normally done by onLeadCreated; owner create allowed for the Spark fallback (§16)
      allow create: if isOwner(uid) && incoming().uid == uid && incoming().role == 'user';
      allow update: if isAdmin()
        || (isOwner(uid) && changedKeys().hasOnly(['displayName', 'email', 'consentAt', 'lastLoginAt']));
      allow delete: if false;
    }

    // ---------- leads (one per user) ----------
    match /leads/{uid} {
      allow read: if isOwner(uid) || isAdmin();

      // create by function (admin SDK bypasses rules). Owner create allowed for Spark fallback only with a safe initial state.
      allow create: if isOwner(uid)
        && incoming().uid == uid
        && incoming().status == 'NEW_SIGNUP'
        && incoming().requestIds.size() == 0
        && incoming().notes.size() == 0;

      allow update: if isAdmin() || ownerLeadUpdate();

      function ownerLeadUpdate() {
        return isOwner(uid)
          && changedKeys().hasOnly(['draft', 'draftStep', 'lastSeenAt', 'name', 'email', 'city', 'pincode', 'status', 'updatedAt'])
          // the only status change a user may make: NEW_SIGNUP -> FORM_IN_PROGRESS
          && (incoming().status == existing().status
              || (existing().status == 'NEW_SIGNUP' && incoming().status == 'FORM_IN_PROGRESS'))
          && (!('pincode' in incoming()) || incoming().pincode == null || validPincode(incoming().pincode))
          && (!('name' in incoming()) || incoming().name == null || (incoming().name is string && incoming().name.size() <= 80));
      }
      allow delete: if false;
    }

    // ---------- requests ----------
    match /requests/{id} {
      allow read: if isAdmin() || isOwner(existing().uid);

      allow create: if isOwner(incoming().uid)
        && incoming().status == 'SUBMITTED'
        && incoming().requestId == null
        && validPhone(incoming().contact.phone)
        && validPincode(incoming().contact.pincode)
        && incoming().contact.name is string && incoming().contact.name.size() >= 2 && incoming().contact.name.size() <= 80
        && incoming().land.photos.size() >= formOptions().photoMin
        && incoming().land.photos.size() <= formOptions().photoMax
        && incoming().land.length is number && incoming().land.width is number
        && incoming().requirements.addons.size() <= 20
        && incoming().deliveryLog.size() == 0
        && incoming().notes.size() == 0
        && incoming().timeline.size() == 1
        && incoming().timeline[0].status == 'SUBMITTED'
        && incoming().indicativeQuote.pricingVersion is number
        && (!('payment' in incoming()) || incoming().payment == null);

      // users never update a submitted request (changes go through the owner offline)
      allow update: if isAdmin()
        && changedKeys().hasOnly(['status', 'notes', 'deliveryLog', 'timeline', 'updatedAt', 'requestId']);
      allow delete: if false;
    }

    // ---------- config ----------
    match /config/{doc} {
      allow read: if true;
      allow write: if isAdmin()
        && ((doc != 'pricing' && doc != 'formOptions') || !exists(/databases/$(database)/documents/config/$(doc))
            || incoming().version > existing().version);
    }

    // ---------- service pincodes ----------
    match /servicePincodes/{pincode} {
      allow read: if true;
      allow write: if isAdmin() && validPincode(pincode) && incoming().pincode == pincode;
    }

    // ---------- audit logs ----------
    match /auditLogs/{id} {
      allow create: if isAdmin() && incoming().actorUid == request.auth.uid;
      allow read: if isAdmin();
      allow update, delete: if false;
    }

    // ---------- counters, mail, everything else ----------
    match /{document=**} { allow read, write: if false; }
  }
}
```

Notes:
- List queries on `requests` by non-admins must include `where("uid", "==", auth.uid)`; the per-document read rule makes any other query fail.
- `leads` has no list access for users; the client always reads `leads/{own uid}` directly.

### 5.2 `storage.rules`

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    function signedIn() { return request.auth != null; }
    function isAdmin() { return signedIn() && request.auth.token.role == 'admin'; }
    function isImage() { return request.resource.contentType.matches('image/(jpeg|png|webp)'); }

    // land photos; {requestKey} is the client-generated draft key (uuid) used before the request exists
    match /uploads/{uid}/{requestKey}/photos/{file} {
      allow read: if isAdmin() || (signedIn() && request.auth.uid == uid);
      allow write: if signedIn() && request.auth.uid == uid
        && isImage() && request.resource.size <= 2 * 1024 * 1024;
      allow delete: if signedIn() && request.auth.uid == uid;
    }

    match /{allPaths=**} { allow read, write: if false; }
  }
}
```

Storage rules cannot count objects; the 2–3 photo count is enforced in Firestore rules (`land.photos.size()`), in the wizard, and the client compresses to ≤ 300 KB (hard cap 2 MB in rules). HEIC from iPhones is converted to JPEG client-side by `browser-image-compression` (set `fileType: "image/jpeg"`).

---

## 6. Cloud Functions

### 6.0 Common setup

| Secret / param | Used by | Set with |
|---|---|---|
| `SMTP_CONNECTION_URI` | Trigger Email extension (configured in the extension, not in code) | extension install prompt |
| `OWNER_NOTIFY_EMAIL` | `onLeadCreated`, `onRequestSubmitted` (fallback if `config/content.ownerNotifyEmail` is empty) | `firebase functions:secrets:set OWNER_NOTIFY_EMAIL` |
| `APP_BASE_URL` | email links | `defineString` param, e.g. `https://aesatech.web.app` |

```ts
// functions/src/admin.ts
import { initializeApp, getApps } from "firebase-admin/app";
import { getFirestore, FieldValue, Timestamp } from "firebase-admin/firestore";
if (!getApps().length) initializeApp();
export const db = getFirestore();
export { FieldValue, Timestamp };

// functions/src/util.ts
import { HttpsError, CallableRequest } from "firebase-functions/v2/https";
export function assertAuth(req: CallableRequest): string {
  if (!req.auth) throw new HttpsError("unauthenticated", "Sign in required.");
  return req.auth.uid;
}
export function assertAdmin(req: CallableRequest): string {
  const uid = assertAuth(req);
  if (req.auth?.token.role !== "admin") throw new HttpsError("permission-denied", "Admin only.");
  return uid;
}
export const maskPhone = (p?: string) => (p ? p.replace(/^(\+91)\d{6}(\d{4})$/, "$1XXXXXX$2") : "-");

// functions/src/index.ts
import { setGlobalOptions } from "firebase-functions/v2";
setGlobalOptions({ region: "asia-south1", maxInstances: 10, memory: "256MiB", timeoutSeconds: 60 });
export { onLeadCreated } from "./leads.js";
export { onRequestSubmitted } from "./requests.js";
export { setUserRole, exportLeadsCsv } from "./adminFns.js";
```

### 6.1 `onLeadCreated` (Auth onCreate)

Purpose: every new Firebase Auth user becomes a lead immediately and the owner is notified.

```ts
// functions/src/leads.ts
import * as functions from "firebase-functions/v1";          // auth triggers are v1 API
import { db, FieldValue } from "./admin.js";
import { sendNewLeadEmail } from "./email.js";
import { maskPhone } from "./util.js";
import { logger } from "firebase-functions";

export const onLeadCreated = functions.region("asia-south1").auth.user().onCreate(async (user) => {
  const uid = user.uid;
  const leadRef = db.doc(`leads/${uid}`);
  const userRef = db.doc(`users/${uid}`);
  const now = FieldValue.serverTimestamp();

  // idempotent: Auth onCreate can be retried; never overwrite an existing lead
  const created = await db.runTransaction(async (tx) => {
    const existing = await tx.get(leadRef);
    if (existing.exists) return false;
    tx.set(userRef, {
      uid, role: "user", phone: user.phoneNumber ?? null, email: user.email ?? null,
      displayName: user.displayName ?? null, createdAt: now, lastLoginAt: now,
    }, { merge: true });
    tx.set(leadRef, {
      uid, phone: user.phoneNumber ?? null, email: user.email ?? null, name: user.displayName ?? null,
      status: "NEW_SIGNUP", draft: null, draftStep: 0, requestIds: [], source: {}, notes: [],
      nextFollowUpAt: null, lastContactedAt: null, signedUpAt: now, lastSeenAt: now, updatedAt: now,
    });
    return true;
  });
  if (!created) { logger.info("lead exists, skip", { uid }); return; }

  try {
    await sendNewLeadEmail({ uid, phone: user.phoneNumber ?? undefined, email: user.email ?? undefined, name: user.displayName ?? undefined });
    await leadRef.update({ notifiedOwnerAt: FieldValue.serverTimestamp() });
  } catch (e) {
    logger.error("owner notify failed", { uid, err: String(e) }); // lead still exists; admin board shows it
  }
  logger.info("lead created", { uid, phone: maskPhone(user.phoneNumber ?? undefined) });
});
```

Client responsibility after sign-in: `useAuth` writes `users/{uid}.lastLoginAt`, `consentAt` (first time only) and `leads/{uid}.lastSeenAt`. UTM attribution (`leads.source`) is not captured in v1; if needed later, add `source` to the owner-updatable keys in §5.1 and write it once from the landing page.

### 6.2 `onRequestSubmitted` (Firestore onCreate `requests/{id}`)

```ts
// functions/src/requests.ts
import { onDocumentCreated } from "firebase-functions/v2/firestore";
import { db, FieldValue, Timestamp } from "./admin.js";
import { sendNewRequestOwnerEmail, sendRequestConfirmationEmail } from "./email.js";
import { logger } from "firebase-functions";
import type { Request, Lead, Counter } from "@shared/types";
import type { Transaction } from "firebase-admin/firestore";

export async function allocateRequestId(tx: Transaction): Promise<string> { /* §4.3 */ }

export const onRequestSubmitted = onDocumentCreated("requests/{id}", async (event) => {
  const snap = event.data; if (!snap) return;
  const ref = snap.ref;
  const data = snap.data() as Request;

  // idempotent: if requestId already allocated (retry), skip allocation
  const requestId = await db.runTransaction(async (tx) => {
    const fresh = (await tx.get(ref)).data() as Request;
    if (fresh.requestId) return fresh.requestId;
    const id = await allocateRequestId(tx);
    tx.update(ref, { requestId: id, updatedAt: FieldValue.serverTimestamp() });

    const leadRef = db.doc(`leads/${data.uid}`);
    const leadSnap = await tx.get(leadRef);
    const lead = leadSnap.data() as Lead | undefined;
    tx.set(leadRef, {
      uid: data.uid,
      status: "SUBMITTED",
      requestIds: FieldValue.arrayUnion(id),
      name: data.contact.name, phone: data.contact.phone, email: data.contact.email ?? null,
      city: data.contact.city ?? null, pincode: data.contact.pincode,
      draft: null, draftStep: 0,
      lastSeenAt: FieldValue.serverTimestamp(), updatedAt: FieldValue.serverTimestamp(),
      ...(lead ? {} : { signedUpAt: FieldValue.serverTimestamp(), requestIds: [id], notes: [], source: {} }),
    }, { merge: true });
    return id;
  });

  try {
    const full = { ...data, requestId, id: ref.id };
    await Promise.all([
      sendNewRequestOwnerEmail(full),
      data.contact.email ? sendRequestConfirmationEmail(full) : Promise.resolve(),
    ]);
  } catch (e) { logger.error("request emails failed", { requestId, err: String(e) }); }
  logger.info("request submitted", { requestId, uid: data.uid, bhk: data.requirements.bhk });
});
```

Lead status rule: the transaction sets `SUBMITTED` only if the lead is currently `NEW_SIGNUP`/`FORM_IN_PROGRESS`/`SUBMITTED`/`NOT_INTERESTED`; if the owner already moved the lead further (e.g. `CONTACTED`) for a previous request, keep the furthest status (see §9.3). Implement with `rankOf(status)` from `shared/status.ts` inside the transaction.

### 6.3 `setUserRole` (callable, admin)

```ts
// functions/src/adminFns.ts
import { onCall, HttpsError } from "firebase-functions/v2/https";
import { getAuth } from "firebase-admin/auth";
import { z } from "zod";
import { db, FieldValue } from "./admin.js";
import { assertAdmin } from "./util.js";

const RoleInput = z.object({ uid: z.string().min(10), role: z.enum(["user", "admin"]) });

export const setUserRole = onCall({ enforceAppCheck: true }, async (req) => {
  const actor = assertAdmin(req);
  const p = RoleInput.safeParse(req.data);
  if (!p.success) throw new HttpsError("invalid-argument", p.error.message);
  if (p.data.uid === actor && p.data.role !== "admin") throw new HttpsError("failed-precondition", "You cannot remove your own admin role.");
  await getAuth().setCustomUserClaims(p.data.uid, { role: p.data.role });
  await db.doc(`users/${p.data.uid}`).set({ role: p.data.role }, { merge: true });
  await db.collection("auditLogs").add({ actorUid: actor, action: "setUserRole", targetPath: `users/${p.data.uid}`, after: { role: p.data.role }, at: FieldValue.serverTimestamp() });
  return { ok: true };
});
```

### 6.4 `exportLeadsCsv` (callable, admin)

```ts
const ExportInput = z.object({
  from: z.string().datetime().optional(), to: z.string().datetime().optional(),
  status: z.string().optional(), includeRequests: z.boolean().default(true),
});

export const exportLeadsCsv = onCall({ enforceAppCheck: true, timeoutSeconds: 120, memory: "512MiB" }, async (req) => {
  assertAdmin(req);
  const p = ExportInput.parse(req.data ?? {});
  let q = db.collection("leads").orderBy("signedUpAt", "desc") as FirebaseFirestore.Query;
  if (p.status) q = q.where("status", "==", p.status);
  if (p.from) q = q.where("signedUpAt", ">=", Timestamp.fromDate(new Date(p.from)));
  if (p.to) q = q.where("signedUpAt", "<=", Timestamp.fromDate(new Date(p.to)));
  const leads = (await q.limit(5000).get()).docs.map(d => d.data() as Lead);

  const reqMap = new Map<string, Request>();
  if (p.includeRequests) {
    const rs = await db.collection("requests").orderBy("submittedAt", "desc").limit(5000).get();
    rs.docs.forEach(d => { const r = d.data() as Request; if (r.requestId) reqMap.set(r.requestId, r); });
  }
  const cols = ["uid","name","phone","email","city","pincode","leadStatus","signedUpAt","lastSeenAt","nextFollowUpAt","requestId","requestStatus","submittedAt","bhk","toilets","floors","addons","onsiteRequested","areaSqft","facing","indicativeTotal","customQuote"];
  const rows: string[][] = [];
  for (const l of leads) {
    const ids = l.requestIds.length ? l.requestIds : [""];
    for (const id of ids) {
      const r = reqMap.get(id);
      rows.push([l.uid, l.name ?? "", l.phone ?? "", l.email ?? "", l.city ?? "", l.pincode ?? "", l.status,
        iso(l.signedUpAt), iso(l.lastSeenAt), iso(l.nextFollowUpAt), id, r?.status ?? "", iso(r?.submittedAt),
        s(r?.requirements.bhk), s(r?.requirements.toilets), s(r?.requirements.floors), r?.requirements.addons.join("|") ?? "",
        s(r?.onsite.requested), s(r?.land.areaSqft), r?.land.facing ?? "", s(r?.indicativeQuote.total), s(r?.indicativeQuote.isCustomQuote)]);
    }
  }
  const csv = [cols, ...rows].map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(",")).join("\n");
  return { csv, count: rows.length };   // < 10 MB callable limit at this scale; switch to Storage signed URL beyond ~20k rows
});
const iso = (t?: any) => (t?.toDate ? t.toDate().toISOString() : "");
const s = (v: unknown) => (v == null ? "" : String(v));
```

### 6.5 Error code table (callables)

| Code | When |
|---|---|
| `unauthenticated` | no auth token |
| `permission-denied` | not admin |
| `invalid-argument` | zod parse failure |
| `failed-precondition` | self-demotion, invalid state |
| `internal` | unexpected; logged with `logger.error` |

---

## 7. Pricing module (`packages/shared/src/pricing.ts`)

Pure, used by the client (live card + snapshot at submit) and by tests. There is no server-side quote in v1 because nothing is charged; the snapshot exists so the owner sees what the user saw.

```ts
import type { PricingConfig, FormOptionsConfig, Requirements, Onsite, IndicativeQuote } from "./types";

export function indicativeQuote(
  pricing: PricingConfig,
  form: FormOptionsConfig,
  req: Pick<Requirements, "bhk" | "addons">,
  onsite: Onsite,
  now: () => string = () => new Date().toISOString(),
): IndicativeQuote {
  const base = { currency: "INR" as const, disclaimer: pricing.disclaimer, pricingVersion: pricing.version, computedAt: now() };
  const bhkLabel = form.bhkOptions.find(o => o.value === req.bhk)?.label ?? `${req.bhk} BHK`;

  if (!pricing.showPrices) {
    return { ...base, shown: false, isCustomQuote: false, total: null, lineItems: [] };
  }

  const flat = pricing.flat[String(req.bhk)];
  if (flat === undefined) {
    return { ...base, shown: true, isCustomQuote: true, total: null,
      lineItems: [{ code: "base", label: `${bhkLabel} plan`, amount: null }] };
  }

  const lineItems = [{ code: "base", label: `${bhkLabel} plan`, amount: flat }];
  for (const code of req.addons) {
    const price = pricing.addons[code];
    if (price === undefined) continue;                       // unpriced add-on: captured as requirement only
    const label = form.addons.find(a => a.code === code)?.label ?? code;
    lineItems.push({ code, label, amount: price });
  }
  if (onsite.serviceable && onsite.requested && pricing.onsiteVisitFee !== undefined) {
    lineItems.push({ code: "onsite", label: "Onsite visit", amount: pricing.onsiteVisitFee });
  }
  const total = lineItems.reduce((sum, li) => sum + (li.amount ?? 0), 0);
  return { ...base, shown: true, isCustomQuote: false, total, lineItems };
}

export const formatInr = (n: number) => "₹" + Math.round(n).toLocaleString("en-IN");
```

UI behaviour (`IndicativePriceCard`):
- `shown === false` → card hidden; review step says "Our team will share pricing on the call."
- `isCustomQuote` → "Custom quote — our team will call you with a price for {bhkLabel}."
- otherwise list items, total, and `disclaimer` in small text.

---

## 8. Frontend design

### 8.1 Routes and guards

| Path | Page | Guard |
|---|---|---|
| `/` | `Landing` | — |
| `/login` | `Login` (Phone OTP + Google; DPDP consent line) | redirect to `?returnTo` if already signed in |
| `/start` | `Wizard` | `RequireAuth` |
| `/thank-you/:id` | `ThankYou` | `RequireAuth` (owner) |
| `/requests` | `MyRequests` | `RequireAuth` |
| `/requests/:id` | `RequestDetail` | `RequireAuth` (owner) |
| `/service-areas`, `/support`, `/terms`, `/privacy` | public | — |
| `/admin/*` | admin pages | `RequireAdmin` (reads `role` from ID token claims via `getIdTokenResult(true)` after login) |

```tsx
// guards/RequireAdmin.tsx
export function RequireAdmin({ children }: { children: ReactNode }) {
  const { user, claims, loading } = useAuth();
  if (loading) return <Skeleton page />;
  if (!user) return <Navigate to={`/login?returnTo=${encodeURIComponent(location.pathname)}`} replace />;
  if (claims?.role !== "admin") return <ErrorState title="Admin only" description="This area is for the AESA TECH team." />;
  return <>{children}</>;
}
```

### 8.2 State management

- **TanStack Query** for one-shot reads (`config/*`, `servicePincodes`, lists). Realtime views (admin Leads board, request detail, own lead) use `onSnapshot` wrapped in small hooks that push into component state.
- **zustand** `wizardStore` holds the draft; persisted to `leads/{uid}.draft` with an 800 ms debounce and to `localStorage` as an offline buffer.
- `useConfig()` returns `{ pricing, formOptions, content }` from a single query that reads the three docs in parallel; cached for the session; `staleTime: 5 min`. Admin pages subscribe live.

### 8.3 Wizard step machine and autosave

Steps (fixed in code): `1 contact → 2 location → 3 land → 4 requirements → 5 review`. The user can move back freely; forward requires the step's zod schema to pass.

```ts
// store/wizardStore.ts
import { create } from "zustand";
import { doc, updateDoc, serverTimestamp } from "firebase/firestore";
import { db } from "@/lib/firebase";
import type { WizardDraft } from "@shared/types";

type State = { draft: WizardDraft; dirty: boolean; set: (patch: Partial<WizardDraft>) => void; load: (d: WizardDraft | null) => void; reset: () => void };
const empty = (): WizardDraft => ({ step: 1, updatedAt: null as any });

export const useWizard = create<State>((set) => ({
  draft: empty(), dirty: false,
  set: (patch) => set(s => ({ draft: { ...s.draft, ...patch }, dirty: true })),
  load: (d) => set({ draft: d ?? empty(), dirty: false }),
  reset: () => set({ draft: empty(), dirty: false }),
}));

let timer: ReturnType<typeof setTimeout> | undefined;
let markedInProgress = false;
export function scheduleAutosave(uid: string, leadStatus: string) {
  clearTimeout(timer);
  timer = setTimeout(async () => {
    const { draft, dirty } = useWizard.getState();
    if (!dirty) return;
    const patch: Record<string, unknown> = { draft: { ...draft, updatedAt: serverTimestamp() }, draftStep: draft.step,
      lastSeenAt: serverTimestamp(), updatedAt: serverTimestamp() };
    if (draft.contact?.name) patch.name = draft.contact.name;
    if (draft.contact?.email) patch.email = draft.contact.email;
    if (draft.contact?.pincode && /^[1-9]\d{5}$/.test(draft.contact.pincode)) patch.pincode = draft.contact.pincode;
    if (leadStatus === "NEW_SIGNUP" && !markedInProgress) { patch.status = "FORM_IN_PROGRESS"; markedInProgress = true; }
    try { await updateDoc(doc(db, "leads", uid), patch); useWizard.setState({ dirty: false }); }
    catch (e) { localStorage.setItem(`aesa_draft_${uid}`, JSON.stringify(draft)); }  // offline buffer
  }, 800);
}
```

Resume: on `/start`, `useLead(uid)` loads `leads/{uid}.draft`; if present, show "Continue where you left off (step N)" / "Start over". Photos already uploaded are referenced by `path`/`url` in the draft so no re-upload is needed.

Submit (`StepReview`): build the `Request` document client-side (status `SUBMITTED`, `requestId: null`, `timeline: [{status:"SUBMITTED", at: serverTimestamp(), by:"system"}]`, `indicativeQuote` snapshot, `formVersion`), `addDoc(collection(db,"requests"))`, then `navigate(/thank-you/${docRef.id})`, `wizard.reset()`, and clear the local buffer. The lead update is done by `onRequestSubmitted`.

### 8.4 Dynamic question rendering

Everything the user picks from comes from `config/formOptions`. Fixed fields (BHK, toilets, floors, facing, plot shape, style, add-ons) are rendered as `ChoiceChips`/`CheckboxCards` from the option lists (active only, sorted by `order`). Extra questions render through `QuestionRenderer`.

```tsx
// components/wizard/QuestionRenderer.tsx
import type { ExtraQuestion, AnswerValue } from "@shared/types";

export function QuestionRenderer({ q, value, onChange, error }: { q: ExtraQuestion; value: AnswerValue | undefined; onChange: (v: AnswerValue) => void; error?: string }) {
  const id = `q-${q.id}`;
  const label = <label htmlFor={id} className="lbl">{q.label}{q.required && <span className="text-brand"> *</span>}</label>;
  const help = q.helpText && <p className="hint" id={`${id}-help`}>{q.helpText}</p>;
  const err = error && <p className="err" id={`${id}-err`} role="alert">{error}</p>;
  switch (q.type) {
    case "single":
      return <Field>{label}<ChoiceChips options={q.options!} value={value as string} onChange={onChange} ariaLabelledBy={id} />{help}{err}</Field>;
    case "multi":
      return <Field>{label}<CheckboxCards options={q.options!} value={(value as string[]) ?? []} onChange={onChange} />{help}{err}</Field>;
    case "yesno":
      return <Field>{label}<ChoiceChips options={[{ value: "yes", label: "Yes" }, { value: "no", label: "No" }]} value={value === true ? "yes" : value === false ? "no" : undefined} onChange={v => onChange(v === "yes")} />{help}{err}</Field>;
    case "number":
      return <Field>{label}<Input id={id} type="number" inputMode="numeric" min={q.min} max={q.max} value={(value as number) ?? ""} onChange={e => onChange(e.target.value === "" ? "" : Number(e.target.value))} aria-describedby={`${id}-help ${id}-err`} />{help}{err}</Field>;
    case "text":
    default:
      return <Field>{label}<Textarea id={id} rows={2} maxLength={q.maxLength ?? 500} value={(value as string) ?? ""} onChange={e => onChange(e.target.value)} />{help}{err}</Field>;
  }
}
```

Runtime zod schema from config (`packages/shared/src/schemas.ts`):

```ts
export function buildAnswersSchema(questions: ExtraQuestion[], step: "land" | "requirements") {
  const shape: Record<string, z.ZodTypeAny> = {};
  for (const q of questions.filter(q => q.active && q.step === step)) {
    let s: z.ZodTypeAny;
    switch (q.type) {
      case "single": s = z.enum(q.options!.map(o => o.value) as [string, ...string[]]); break;
      case "multi":  s = z.array(z.enum(q.options!.map(o => o.value) as [string, ...string[]])).min(q.required ? 1 : 0); break;
      case "yesno":  s = z.boolean(); break;
      case "number": s = z.number().min(q.min ?? -1e9).max(q.max ?? 1e9); break;
      default:       s = z.string().trim().max(q.maxLength ?? 500).min(q.required ? 1 : 0);
    }
    shape[q.id] = q.required ? s : s.optional().or(z.literal("")).or(z.undefined());
  }
  return z.object(shape).passthrough();
}

export function buildRequirementsSchema(form: FormOptionsConfig) {
  const vals = <T,>(opts: Option<T>[]) => opts.filter(o => o.active).map(o => o.value);
  return z.object({
    bhk: z.number().refine(v => vals(form.bhkOptions).includes(v), "Choose a BHK option"),
    toilets: z.number().refine(v => vals(form.toiletOptions).includes(v)),
    floors: z.number().refine(v => vals(form.floorOptions).includes(v)),
    style: z.string().optional(),
    addons: z.array(z.string()).refine(a => a.every(c => form.addons.some(x => x.code === c && x.active)) && new Set(a).size === a.length),
    answers: buildAnswersSchema(form.extraQuestions, "requirements"),
  });
}
```

### 8.5 Component inventory

| Component | Responsibility |
|---|---|
| `AppShell`, `Header`, `Footer`, `Logo` | Layout; `Logo` renders `AE<span class="text-brand">S</span>A TECH` + tagline |
| `Stepper` | Progress bar + step chips; shows "saved" indicator from `wizardStore.dirty` |
| `StepContact` | name, phone (prefilled from auth), email, address |
| `StepLocation` | pincode + `PincodeChecker`; onsite toggle when serviceable |
| `StepLand` | dimensions with unit toggle, derived area, facing/plot shape chips from config, notes, `PhotoUploader`, land-step extra questions |
| `StepRequirements` | BHK/toilets/floors/style chips, add-on `CheckboxCards`, requirements-step extra questions; `IndicativePriceCard` in a sticky aside |
| `StepReview` | `ReviewSummary`, consent checkbox, `SubmitButton` |
| `PincodeChecker` | reads `servicePincodes/{pincode}`; result banner; used on Landing, Service Areas and wizard |
| `PhotoUploader` | drag/tap, compression, progress per file, remove, min/max from config |
| `IndicativePriceCard` | renders `indicativeQuote()` output (§7) |
| `ThankYou` | request ID (skeleton until allocated), "what happens next" (from `content.thankYou`), `CallWhatsAppButtons` to the owner, link to tracker |
| `StatusTracker` | vertical timeline of the 6 user-visible statuses with dates from `timeline` |
| `DeliveryLogList` | "Sent via WhatsApp on 5 Dec — Ground floor plan v1" + optional link |
| `NotesFromTeam` | `notes` where `visibleToUser` |
| `CallWhatsAppButtons` | `tel:` and `wa.me` links (§8.9) |
| Admin `LeadsBoard` | realtime `onSnapshot(query(leads, orderBy signedUpAt desc, limit 200))`, filter chips by status, search by phone/name, columns: lead, signed up, last seen, step, status, follow-up, actions (Call, WhatsApp, Open) |
| Admin `RequestsTable` | paginated table with status/date/pincode filters; search by requestId/phone |
| Admin `RequestDetail` | all data + photos (lightbox), `StatusControl`, `NotesPanel`, `DeliveryLogForm`, `FollowUpPicker`, `CallWhatsAppButtons` |
| Admin `StatusControl` | select of allowed next statuses (§9.2); `NOT_INTERESTED` requires a note |
| Admin `PricingEditor` | `showPrices` toggle; one price input per **active** BHK option (blank = custom quote); optional add-on prices; onsite fee; disclaimer; "Publish v{n+1}" |
| Admin `FormBuilder` | tabs per option list using `OptionListEditor` (add/rename/toggle/reorder/delete, value immutable once used) + `QuestionEditor` list (add/edit type/options/required/step/reorder/toggle) + photo min/max; "Publish v{n+1}" |
| Admin `PincodeManager` | CRUD + CSV import (`pincode,city,state,area`) |
| Admin `ContentEditor` | `MarkdownEditor` for terms/privacy; support contact; homepage; thank-you; FAQs; owner notify email |
| Admin `AdminUsers` | list users, grant/revoke admin via `setUserRole` |

### 8.6 Autosave hook usage

```tsx
// pages/Wizard.tsx (excerpt)
const { user } = useAuth();
const lead = useLead(user!.uid);                 // onSnapshot leads/{uid}
const { draft, set } = useWizard();
useEffect(() => { if (lead.data && !loaded.current) { useWizard.getState().load(lead.data.draft ?? null); loaded.current = true; } }, [lead.data]);
useEffect(() => { if (loaded.current) scheduleAutosave(user!.uid, lead.data?.status ?? "NEW_SIGNUP"); }, [draft]);
```

### 8.7 Photo upload

```ts
// lib/upload.ts
import { ref, uploadBytesResumable, getDownloadURL, deleteObject } from "firebase/storage";
import imageCompression from "browser-image-compression";
import { storage } from "./firebase";

export async function uploadLandPhoto(uid: string, draftKey: string, file: File, onProgress: (pct: number) => void) {
  const compressed = await imageCompression(file, { maxSizeMB: 0.3, maxWidthOrHeight: 1600, fileType: "image/jpeg", initialQuality: 0.8, useWebWorker: true });
  const safeName = `${Date.now()}-${file.name.replace(/[^a-zA-Z0-9._-]/g, "_").replace(/\.(heic|heif|png|webp)$/i, ".jpg")}`;
  const path = `uploads/${uid}/${draftKey}/photos/${safeName}`;
  const task = uploadBytesResumable(ref(storage, path), compressed, { contentType: "image/jpeg" });
  await new Promise<void>((res, rej) => task.on("state_changed",
    s => onProgress(Math.round((s.bytesTransferred / s.totalBytes) * 100)), rej, () => res()));
  const url = await getDownloadURL(task.snapshot.ref);
  return { path, url, name: file.name, sizeBytes: compressed.size, contentType: "image/jpeg", uploadedAt: new Date().toISOString() };
}
export const removeLandPhoto = (path: string) => deleteObject(ref(storage, path)).catch(() => undefined);
```

`draftKey` is a uuid stored in `draft.draftKey` so photos uploaded before submit and the final request share one folder; `onRequestSubmitted` does not move files.

### 8.8 UI states and accessibility

- Every data view has loading (`Skeleton`), empty (`EmptyState` with CTA) and error (`ErrorState` with retry) variants.
- Labels bound with `htmlFor`; `aria-invalid`, `aria-describedby`; visible focus ring; chips are `role="radio"`/`"checkbox"` with keyboard toggling.
- Status badges always carry text; contrast ≥ 4.5:1 (use `brand-dark` for small red text).
- Mobile: single column, sticky bottom bar with Back / Continue; Submit button full width.
- Toasts `role="status"`; modals trap focus.

### 8.9 Call and WhatsApp link builders (`packages/shared/src/links.ts`)

```ts
export const telLink = (e164: string) => `tel:${e164}`;
export function waLink(e164: string, text?: string) {
  const digits = e164.replace(/\D/g, "");                        // "+919876543210" -> "919876543210"
  return `https://wa.me/${digits}${text ? `?text=${encodeURIComponent(text)}` : ""}`;
}
export const waToOwner = (ownerWhatsapp: string, requestId?: string) =>
  waLink(ownerWhatsapp, requestId ? `Hi AESA TECH, I have a question about my request ${requestId}.` : "Hi AESA TECH, I would like to know more about house planning.");
export const waToLead = (lead: { phone?: string; name?: string }, requestId?: string) =>
  lead.phone ? waLink(lead.phone, `Hi ${lead.name ?? ""}, this is AESA TECH about your house plan request${requestId ? ` ${requestId}` : ""}.`) : "#";
```

---

## 9. Admin dashboard specifics

### 9.1 KPI queries (`Dashboard`)

| KPI | Query |
|---|---|
| New leads today | `leads where signedUpAt >= startOfTodayIST` (count aggregation `getCountFromServer`) |
| Signed up, not submitted | `leads where status in ["NEW_SIGNUP","FORM_IN_PROGRESS"]` |
| Awaiting first contact | `requests where status == "SUBMITTED"` |
| In progress | `requests where status in ["CONTACTED","IN_DISCUSSION","DESIGN_IN_PROGRESS"]` |
| Delivered (30 days) | `requests where status == "DELIVERED" and updatedAt >= now-30d` (client filter on timeline) |
| Follow-ups due | `leads where nextFollowUpAt <= now` ordered asc (uses composite index) |

### 9.2 Status transitions (`packages/shared/src/status.ts`)

```ts
export const STATUS_ORDER: LeadStatus[] = ["NEW_SIGNUP","FORM_IN_PROGRESS","SUBMITTED","CONTACTED","IN_DISCUSSION","DESIGN_IN_PROGRESS","DELIVERED","CLOSED","NOT_INTERESTED"];
export const rankOf = (s: LeadStatus) => s === "NOT_INTERESTED" ? -1 : STATUS_ORDER.indexOf(s);
export const USER_TRACKER: RequestStatus[] = ["SUBMITTED","CONTACTED","IN_DISCUSSION","DESIGN_IN_PROGRESS","DELIVERED","CLOSED"];
export const LABEL: Record<LeadStatus, string> = { NEW_SIGNUP: "Signed up", FORM_IN_PROGRESS: "Filling form", SUBMITTED: "Submitted", CONTACTED: "Contacted", IN_DISCUSSION: "In discussion", DESIGN_IN_PROGRESS: "Design in progress", DELIVERED: "Delivered", CLOSED: "Closed", NOT_INTERESTED: "Not interested" };

export const ADMIN_TRANSITIONS: Record<LeadStatus, LeadStatus[]> = {
  NEW_SIGNUP:         ["CONTACTED", "NOT_INTERESTED"],
  FORM_IN_PROGRESS:   ["CONTACTED", "NOT_INTERESTED"],
  SUBMITTED:          ["CONTACTED", "NOT_INTERESTED"],
  CONTACTED:          ["IN_DISCUSSION", "NOT_INTERESTED"],
  IN_DISCUSSION:      ["DESIGN_IN_PROGRESS", "NOT_INTERESTED"],
  DESIGN_IN_PROGRESS: ["DELIVERED", "NOT_INTERESTED"],
  DELIVERED:          ["CLOSED", "DESIGN_IN_PROGRESS"],        // revision
  CLOSED:             [],
  NOT_INTERESTED:     ["CONTACTED"],                           // re-engaged
};
export const REQUIRES_NOTE: LeadStatus[] = ["NOT_INTERESTED"];
```

| From | To | Who | Side effects |
|---|---|---|---|
| (none) | NEW_SIGNUP | system (`onLeadCreated`) | owner email |
| NEW_SIGNUP | FORM_IN_PROGRESS | system (first autosave, client write allowed by rules) | — |
| any pre-submit | SUBMITTED | system (`onRequestSubmitted`) | owner + user email |
| per `ADMIN_TRANSITIONS` | — | admin | `timeline` append on request, `leads.status` mirror, `auditLogs` entry, `lastContactedAt` when → CONTACTED |
| DESIGN_IN_PROGRESS | DELIVERED | admin | requires ≥ 1 `deliveryLog` entry or a confirm dialog |

### 9.3 Lead ↔ request status mirroring

`leads.status = max(rankOf(request.status) for all requests of the lead)`, with `NOT_INTERESTED` only when **all** requests (or the lead with no requests) are `NOT_INTERESTED`. The admin client computes this in `StatusControl.onChange` and writes both documents in a `writeBatch`. For leads with no request (never submitted) the admin changes `leads.status` directly.

### 9.4 Delivery log flow

`DeliveryLogForm`: channel select (Email / WhatsApp / In person / Other), date (default today), note, optional link. On save: `updateDoc(request, { deliveryLog: arrayUnion(entry), updatedAt })`; if status is `DESIGN_IN_PROGRESS`, offer "Also mark as Delivered". The user's tracker shows each entry; no files are hosted.

### 9.5 Notes

`NotesPanel`: textarea + "Visible to user" checkbox (default off on requests; lead notes are always private). Writes `arrayUnion(note)`; user-visible notes also trigger no email in v1 (kept simple; owner is already in contact offline).

### 9.6 Audit log

Every admin write to `requests`, `leads.status`, `config/*`, `servicePincodes` and `setUserRole` adds an `auditLogs` document `{ actorUid, action, targetPath, before, after, at }` via a `withAudit()` helper in `lib/admin.ts`.

### 9.7 CSV export columns

As in §6.4: one row per lead × request (leads without a request produce one row with empty request columns).

---

## 10. Notifications

Trigger Email extension (`firebase/firestore-send-email`) watches `mail`. Writer:

```ts
// functions/src/email.ts
import { db } from "./admin.js";
import { defineString, defineSecret } from "firebase-functions/params";
import { waToLead, telLink } from "@shared/links";
const APP_BASE_URL = defineString("APP_BASE_URL", { default: "https://aesatech.web.app" });
export const OWNER_NOTIFY_EMAIL = defineSecret("OWNER_NOTIFY_EMAIL");

async function ownerEmail(): Promise<string> {
  const c = (await db.doc("config/content").get()).data();
  return c?.ownerNotifyEmail || OWNER_NOTIFY_EMAIL.value();
}
const send = (to: string[], subject: string, html: string, meta: Record<string, string>) =>
  db.collection("mail").add({ to, message: { subject, html, text: html.replace(/<[^>]+>/g, " ") }, meta });

export async function sendNewLeadEmail(l: { uid: string; phone?: string; email?: string; name?: string }) {
  const html = `<h2>New lead signed in</h2>
    <p><b>${l.name ?? "Unknown name"}</b> · ${l.phone ?? "no phone"} · ${l.email ?? "no email"}</p>
    <p>They have not submitted the form yet. You can reach out now:</p>
    <p>${l.phone ? `<a href="${telLink(l.phone)}">Call</a> · <a href="${waToLead(l)}">WhatsApp</a> · ` : ""}<a href="${APP_BASE_URL.value()}/admin/leads">Open leads board</a></p>`;
  return send([await ownerEmail()], `New lead: ${l.name ?? l.phone ?? l.email ?? l.uid}`, html, { template: "new_lead_owner", uid: l.uid });
}

export async function sendNewRequestOwnerEmail(r: Request & { id: string }) {
  const q = r.indicativeQuote;
  const html = `<h2>New house plan request ${r.requestId}</h2>
    <p><b>${r.contact.name}</b> · ${r.contact.phone} · ${r.contact.email ?? ""}<br/>${r.contact.address} — ${r.contact.pincode}</p>
    <p>${r.requirements.bhk} BHK · ${r.requirements.toilets} toilets · ${r.requirements.floors} floor(s) · ${r.requirements.addons.join(", ") || "no add-ons"}<br/>
       Plot ${r.land.length}×${r.land.width} ${r.land.unit} (${r.land.areaSqft} sq ft), ${r.land.facing} facing · Onsite visit: ${r.onsite.requested ? "requested" : "no"}</p>
    <p>Price shown to user: ${q.shown ? (q.isCustomQuote ? "Custom quote" : `₹${q.total}`) : "hidden"}</p>
    <p><a href="${telLink(r.contact.phone)}">Call</a> · <a href="${waToLead({ phone: r.contact.phone, name: r.contact.name }, r.requestId!)}">WhatsApp</a> · <a href="${APP_BASE_URL.value()}/admin/requests/${r.id}">Open request</a></p>`;
  return send([await ownerEmail()], `New request ${r.requestId} — ${r.contact.name}, ${r.requirements.bhk} BHK`, html, { template: "new_request_owner", requestId: r.requestId! });
}

export async function sendRequestConfirmationEmail(r: Request & { id: string }) {
  const c = (await db.doc("config/content").get()).data();
  const hours = c?.thankYou?.responseTimeHours ?? 24;
  const html = `<h2>Thank you, ${r.contact.name}</h2>
    <p>We received your house plan request <b>${r.requestId}</b>. Our team will call you on ${r.contact.phone} within ${hours} hours.</p>
    <p>Track status: <a href="${APP_BASE_URL.value()}/requests/${r.id}">${APP_BASE_URL.value()}/requests/${r.id}</a></p>
    <p>Questions? Call ${c?.support?.phone} or WhatsApp ${c?.support?.whatsapp}.</p>`;
  return send([r.contact.email!], `AESA TECH · Request ${r.requestId} received`, html, { template: "request_confirmation_user", requestId: r.requestId! });
}
```

| Template | To | Trigger |
|---|---|---|
| `new_lead_owner` | owner | `onLeadCreated` |
| `new_request_owner` | owner | `onRequestSubmitted` |
| `request_confirmation_user` | user (if email given) | `onRequestSubmitted` |

WhatsApp: deep links only (`wa.me`), no API cost. Spark-only EmailJS fallback: see §16.

---

## 11. Seed and ops scripts

```ts
// scripts/seedConfig.ts  (run: npx tsx scripts/seedConfig.ts   with GOOGLE_APPLICATION_CREDENTIALS or FIRESTORE_EMULATOR_HOST)
import { initializeApp, applicationDefault } from "firebase-admin/app";
import { getFirestore, FieldValue } from "firebase-admin/firestore";
initializeApp({ credential: applicationDefault() });
const db = getFirestore();
const now = FieldValue.serverTimestamp();
const opt = <T>(value: T, label: string, order: number, active = true) => ({ value, label, order, active });

await db.doc("config/pricing").set({
  version: 1, currency: "INR", showPrices: true,
  flat: { "2": 8999, "3": 12999 },                       // PLACEHOLDERS — client to confirm (Open Questions)
  addons: {},                                            // blank = not priced; owner may fill later
  onsiteVisitFee: undefined,
  disclaimer: "Indicative price. Final quote shared by our team after discussion.",
  updatedAt: now, updatedBy: "seed",
});

await db.doc("config/formOptions").set({
  version: 1,
  bhkOptions: [opt(1, "1 BHK", 1), opt(2, "2 BHK", 2), opt(3, "3 BHK", 3), opt(4, "4 BHK", 4), opt(5, "5 BHK", 5, false)],
  toiletOptions: [1, 2, 3, 4, 5].map((n, i) => opt(n, String(n), i + 1)),
  floorOptions: [opt(1, "Ground only", 1), opt(2, "G+1", 2), opt(3, "G+2", 3), opt(4, "G+3", 4)],
  facingOptions: [["N","North"],["S","South"],["E","East"],["W","West"],["NE","North-East"],["NW","North-West"],["SE","South-East"],["SW","South-West"]].map(([v, l], i) => opt(v, l, i + 1)),
  plotShapeOptions: [opt("rectangular", "Rectangular", 1), opt("square", "Square", 2), opt("l_shaped", "L-shaped", 3), opt("irregular", "Irregular", 4)],
  styleOptions: [opt("modern", "Modern", 1), opt("contemporary", "Contemporary", 2), opt("traditional", "Traditional", 3), opt("none", "No preference", 4)],
  addons: [
    { code: "pooja_room", label: "Pooja room", description: "Dedicated prayer space", active: true, order: 1 },
    { code: "car_parking", label: "Car parking", description: "Covered parking for 1 car", active: true, order: 2 },
    { code: "two_wheeler_parking", label: "Two-wheeler parking", active: true, order: 3 },
    { code: "balcony", label: "Balcony", active: true, order: 4 },
    { code: "terrace_garden", label: "Terrace garden", active: true, order: 5 },
    { code: "staircase_external", label: "External staircase", active: true, order: 6 },
    { code: "servant_room", label: "Servant / utility room", active: true, order: 7 },
    { code: "study_room", label: "Study / home office", active: true, order: 8 },
    { code: "vastu_compliance", label: "Vastu compliance review", active: true, order: 9 },
  ],
  extraQuestions: [
    { id: "q_budget", label: "Approximate construction budget", type: "single", step: "requirements", required: false, active: true, order: 1,
      options: [{ value: "lt20", label: "Under ₹20 lakh" }, { value: "20_40", label: "₹20–40 lakh" }, { value: "40_75", label: "₹40–75 lakh" }, { value: "75_150", label: "₹75 lakh – 1.5 crore" }, { value: "gt150", label: "Above ₹1.5 crore" }] },
    { id: "q_start", label: "When do you plan to start construction?", type: "single", step: "requirements", required: false, active: true, order: 2,
      options: [{ value: "lt3m", label: "Within 3 months" }, { value: "3_6m", label: "3–6 months" }, { value: "6_12m", label: "6–12 months" }, { value: "unsure", label: "Not sure yet" }] },
    { id: "q_vastu", label: "Is vastu compliance important to you?", type: "yesno", step: "requirements", required: false, active: true, order: 3 },
    { id: "q_family", label: "How many family members will live here?", type: "number", step: "requirements", required: false, active: true, order: 4, min: 1, max: 20 },
    { id: "q_existing", label: "Is there any existing structure on the plot?", type: "yesno", step: "land", required: false, active: true, order: 1 },
  ],
  photoMin: 2, photoMax: 3, allowDocumentUpload: false,
  updatedAt: now, updatedBy: "seed",
});

await db.doc("config/content").set({
  terms: "# Terms & Conditions\n\n_Placeholder — to be supplied by AESA TECH._",
  privacy: "# Privacy Policy\n\n_Placeholder. We collect your name, phone, email, address, land details and photos solely to prepare your house plan proposal._",
  support: { contactName: "AESA TECH Support", phone: "+91XXXXXXXXXX", whatsapp: "91XXXXXXXXXX", email: "support@aesatech.com", hours: "Mon–Sat, 10:00–19:00 IST" },
  homepage: { heroTitle: "Your plot. Your plan. Designed by engineers.", heroSubtitle: "Share your land details and requirements in five minutes. Our team calls you with a plan and a price.", highlights: ["Engineer-reviewed plans", "Vastu-aware designs", "Onsite visits in selected areas"] },
  thankYou: { title: "Thank you! We have your details.", message: "Our team will call you to discuss your plan. Plans and drawings are shared by email or WhatsApp.", responseTimeHours: 24 },
  faqs: [{ q: "What happens after I submit?", a: "An AESA TECH engineer calls you within 24 hours to discuss your plot and requirements." },
         { q: "How do I receive my plan?", a: "By email or WhatsApp, after discussion and confirmation with our team." }],
  ownerNotifyEmail: "owner@aesatech.com",
  updatedAt: now,
});

const pins: [string, string, string][] = [["560001", "Bengaluru", "Karnataka"], ["560034", "Bengaluru", "Karnataka"], ["500081", "Hyderabad", "Telangana"]];
const batch = db.batch();
for (const [pincode, city, state] of pins) batch.set(db.doc(`servicePincodes/${pincode}`), { pincode, city, state, active: true, updatedAt: now });
await batch.commit();
console.log("Seeded.");
```

```ts
// scripts/setAdmin.ts  (run: npx tsx scripts/setAdmin.ts <uid>)
import { initializeApp, applicationDefault } from "firebase-admin/app";
import { getAuth } from "firebase-admin/auth";
import { getFirestore } from "firebase-admin/firestore";
initializeApp({ credential: applicationDefault() });
const uid = process.argv[2]; if (!uid) throw new Error("usage: setAdmin <uid>");
await getAuth().setCustomUserClaims(uid, { role: "admin" });
await getFirestore().doc(`users/${uid}`).set({ role: "admin" }, { merge: true });
console.log(`${uid} is now admin. Sign out/in to refresh the token.`);
```

Weekly Firestore backup (optional, run once per project):

```bash
gsutil mb -l asia-south1 gs://aesatech-prod-backups
gcloud scheduler jobs create http firestore-weekly-export --location=asia-south1 --schedule="0 2 * * 0" \
  --uri="https://firestore.googleapis.com/v1/projects/aesatech-prod/databases/(default):exportDocuments" \
  --message-body='{"outputUriPrefix":"gs://aesatech-prod-backups"}' \
  --oauth-service-account-email=<project-number>-compute@developer.gserviceaccount.com
```

---

## 12. Validation rules (`packages/shared/src/schemas.ts`)

| Field | Rule |
|---|---|
| `contact.name` | 2–80 chars |
| `contact.phone`, `altPhone` | `^\+91[6-9]\d{9}$` (normalise "98765 43210" → "+919876543210" before validation) |
| `contact.email` | optional; RFC email, lowercased |
| `contact.address` | 8–200 chars |
| `contact.pincode` | `^[1-9]\d{5}$` |
| `land.length`, `land.width` | ft: 10–500; m: 3–150 |
| `land.areaSqft` | derived = length×width×(unit==="m"?10.7639:1); 100–75,000 |
| `land.facing`, `land.plotShape` | ∈ active option values |
| `land.roadWidthFt` | optional 5–200 |
| `land.notes` | ≤ 1000 chars |
| `land.photos` | `photoMin`–`photoMax` items; `contentType` image/jpeg|png|webp; `sizeBytes` ≤ 2 MB |
| `requirements.bhk/toilets/floors` | ∈ active option values |
| `requirements.addons` | unique, ∈ active addon codes |
| `requirements.answers` | per `buildAnswersSchema` (§8.4) |
| `agree` | must be `true` on submit |
| Admin: option `label` | 1–40 chars; `value` unique within list; question `id` `^[a-z0-9_]{2,40}$` unique |
| Admin: prices | integers 0–10,00,000 |

```ts
export const PHONE_RE = /^\+91[6-9]\d{9}$/;
export const PINCODE_RE = /^[1-9]\d{5}$/;
export const normalizePhone = (s: string) => { const d = s.replace(/\D/g, ""); return d.length === 10 ? `+91${d}` : d.length === 12 && d.startsWith("91") ? `+${d}` : s; };

export const ContactSchema = z.object({
  name: z.string().trim().min(2).max(80),
  phone: z.string().transform(normalizePhone).pipe(z.string().regex(PHONE_RE, "Enter a valid Indian mobile number")),
  email: z.string().email().transform(s => s.toLowerCase()).optional().or(z.literal("")),
  altPhone: z.string().transform(normalizePhone).pipe(z.string().regex(PHONE_RE)).optional().or(z.literal("")),
  address: z.string().trim().min(8).max(200),
  city: z.string().max(60).optional(),
  pincode: z.string().regex(PINCODE_RE, "Enter a valid 6-digit pincode"),
});

export const PhotoSchema = z.object({ path: z.string(), url: z.string().url(), name: z.string(), sizeBytes: z.number().max(2 * 1024 * 1024), contentType: z.string().regex(/^image\/(jpeg|png|webp)$/), uploadedAt: z.string() });

export const buildLandSchema = (form: FormOptionsConfig) => z.object({
  length: z.number().positive(), width: z.number().positive(), unit: z.enum(["ft", "m"]),
  areaSqft: z.number().min(100).max(75000),
  facing: z.string().refine(v => form.facingOptions.some(o => o.active && o.value === v), "Select the plot facing"),
  plotShape: z.string().refine(v => form.plotShapeOptions.some(o => o.active && o.value === v)),
  roadWidthFt: z.number().min(5).max(200).optional(),
  notes: z.string().max(1000).optional(),
  photos: z.array(PhotoSchema).min(form.photoMin, `Upload at least ${form.photoMin} photos`).max(form.photoMax),
  answers: buildAnswersSchema(form.extraQuestions, "land").optional(),
}).refine(l => l.unit === "ft" ? (l.length >= 10 && l.length <= 500 && l.width >= 10 && l.width <= 500)
                               : (l.length >= 3 && l.length <= 150 && l.width >= 3 && l.width <= 150), { message: "Dimensions out of range" });
```

---

## 13. Error handling and logging conventions

- **Web**: `toastError(e)` maps `FirebaseError.code` → friendly text; unknown → "Something went wrong. Please try again." and GA4 `exception`. Error boundary per route. Autosave failures are silent (buffered to localStorage) but the Stepper shows "Not saved — retrying".
- **Functions**: `logger.info/warn/error` with `{ fn, uid, requestId }`; phone numbers masked with `maskPhone`; never log full request bodies.
- **Email failures** never fail the trigger: the lead/request still exists and the admin board is the system of record.

| Code | Friendly message |
|---|---|
| `auth/invalid-phone-number` | Enter a valid 10-digit mobile number. |
| `auth/too-many-requests` | Too many OTP attempts. Try again in a few minutes. |
| `auth/invalid-verification-code` | That OTP is incorrect. |
| `permission-denied` (Firestore) | You don't have access to this. Please sign in again. |
| `storage/unauthorized` | Only JPG/PNG/WebP images up to 2 MB are allowed. |
| `functions/permission-denied` | Admin only. |
| `functions/invalid-argument` | Some details look incorrect: {message} |

---

## 14. Testing plan

| Layer | Tool | Cases |
|---|---|---|
| Pricing | Vitest | showPrices false → hidden; bhk without flat → custom quote; flat + priced add-on; unpriced add-on ignored; onsite fee only when serviceable && requested && fee defined; disclaimer carried |
| Schema builder | Vitest | single/multi/yesno/number/text, required vs optional, inactive question ignored, step filtering |
| Status machine | Vitest | `ADMIN_TRANSITIONS` table; `rankOf` ordering; lead mirroring (max of requests; NOT_INTERESTED only if all) |
| Firestore rules | `@firebase/rules-unit-testing` + emulator | user reads own lead, not others; user updates `draft` ok, `status` to FORM_IN_PROGRESS ok once, to CONTACTED denied; request create with 1 photo denied, 2 ok; request create with status CONTACTED denied; user update request denied; admin updates allowed keys only; config version must increase; counters/mail client access denied |
| Storage rules | emulator | 3 MB image denied; pdf denied; other user's path denied; admin read ok |
| Functions | emulator + Vitest | `onLeadCreated` creates users+leads, idempotent on retry, email doc written; `onRequestSubmitted` allocates sequential IDs across month rollover, updates lead, idempotent, keeps further lead status; `setUserRole` self-demotion blocked; `exportLeadsCsv` rows = leads × requests |
| E2E | Playwright against emulators | sign in (emulator OTP) → lead appears in admin board as NEW_SIGNUP → fill wizard with 2 photos → submit → thank-you shows requestId → tracker shows Submitted → admin sets CONTACTED and logs WhatsApp delivery → user sees entries |
| Manual UAT | checklist | real OTP on Android + iPhone; Google sign-in; HEIC photo; pincode serviceable/not; admin hides prices → wizard hides card; admin adds question → appears at correct step; admin disables 4 BHK → chip gone; CSV opens in Excel; owner receives both emails within 1 min; `wa.me` opens WhatsApp with prefilled text |

Run: `npm run test` (unit), `firebase emulators:exec --only auth,firestore,storage,functions "npm run test:rules && npm run test:functions"`, `npm run e2e`.

---

## 15. Deployment runbook

```bash
# 0. Prereqs
npm i -g firebase-tools && firebase login
# 1. Console: create aesatech-dev and aesatech-prod; upgrade to Blaze; GCP Billing → Budgets → ₹200/month alert (50/90/100 %).
# 2. Enable: Authentication (Phone + Google; add aesatech.web.app to authorised domains), Firestore (asia-south1),
#    Storage (asia-south1), Functions, App Check (reCAPTCHA v3), Hosting, Google Analytics.
# 3. Trigger Email extension:
firebase ext:install firebase/firestore-send-email --project aesatech-dev   # collection: mail; SMTP URI from Brevo/Resend free tier; FROM no-reply@<verified sender>
# 4. Repo
git clone <repo> && cd aesa-tech && npm install
cp apps/web/.env.example apps/web/.env.local       # fill from Project settings → Web app
# 5. Secrets / params
firebase use dev
firebase functions:secrets:set OWNER_NOTIFY_EMAIL
# APP_BASE_URL is prompted on first deploy (default https://aesatech.web.app)
# 6. Local dev
firebase emulators:start                           # terminal 1
VITE_USE_EMULATORS=true npm --prefix apps/web run dev   # terminal 2
FIRESTORE_EMULATOR_HOST=localhost:8080 npx tsx scripts/seedConfig.ts
# 7. Deploy
npm --prefix apps/web run build
firebase deploy --only firestore:rules,firestore:indexes,storage,functions,hosting
# 8. First admin (uid from Authentication → Users)
npx tsx scripts/setAdmin.ts <uid>
# 9. Seed prod config, then edit from /admin
GOOGLE_APPLICATION_CREDENTIALS=<sa.json> npx tsx scripts/seedConfig.ts
# 10. Site is live at https://aesatech-prod.web.app  (rename project id or add a hosting site "aesatech" for https://aesatech.web.app)
#     Later: Hosting → Add custom domain → aesatech.com (TXT + A records at registrar, SSL automatic, no extra hosting cost)
```

`.github/workflows/deploy.yml`:

```yaml
name: deploy
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
jobs:
  build-test-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run test
      - run: npm --prefix apps/web run build
        env:
          VITE_FIREBASE_API_KEY: ${{ secrets.VITE_FIREBASE_API_KEY }}
          VITE_FIREBASE_AUTH_DOMAIN: ${{ secrets.VITE_FIREBASE_AUTH_DOMAIN }}
          VITE_FIREBASE_PROJECT_ID: ${{ secrets.VITE_FIREBASE_PROJECT_ID }}
          VITE_FIREBASE_STORAGE_BUCKET: ${{ secrets.VITE_FIREBASE_STORAGE_BUCKET }}
          VITE_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.VITE_FIREBASE_MESSAGING_SENDER_ID }}
          VITE_FIREBASE_APP_ID: ${{ secrets.VITE_FIREBASE_APP_ID }}
          VITE_RECAPTCHA_SITE_KEY: ${{ secrets.VITE_RECAPTCHA_SITE_KEY }}
      - name: Preview (PR)
        if: github.event_name == 'pull_request'
        uses: FirebaseExtended/action-hosting-deploy@v0
        with: { repoToken: "${{ secrets.GITHUB_TOKEN }}", firebaseServiceAccount: "${{ secrets.FIREBASE_SERVICE_ACCOUNT }}", projectId: aesatech-dev }
      - name: Deploy (main → prod)
        if: github.ref == 'refs/heads/main'
        run: npx firebase-tools deploy --only hosting,functions,firestore,storage --project aesatech-prod --token "${{ secrets.FIREBASE_TOKEN }}"
```

---

## 16. Spark-only fallback deltas (no card on file)

Use only if the owner will not enable Blaze. Expected trade-offs: no Phone OTP, no server-side notifications, photos inside Firestore.

| Area | Blaze (default) | Spark fallback |
|---|---|---|
| Auth providers | Phone OTP + Google | **Google + Email-link** (`sendSignInLinkToEmail`); phone number collected as a form field and verified only by the owner's call |
| Lead creation | `onLeadCreated` | Client: after first sign-in, `setDoc(leads/{uid}, initialLead, { merge: true })` guarded by the create rule in §5.1 |
| Request ID | `onRequestSubmitted` transaction | Client: `runTransaction` on `counters/requests` — requires rules `allow read, write: if isOwner-of-new-request` → instead use `requestId = "AESA-" + yyyymm + "-" + last4(autoId).toUpperCase()` (not sequential, collision-negligible) |
| Lead sync on submit | function | Client writes `leads/{uid}` (`status: SUBMITTED`, `requestIds: arrayUnion`) — rules must add `requestIds` and `SUBMITTED` to the owner-allowed transition from `FORM_IN_PROGRESS`/`NEW_SIGNUP` |
| Photos | Storage, ≤ 300 KB | `browser-image-compression` to ≤ 150 KB, stored as `dataUrl` base64 strings in `land.photos[].dataUrl`; 3 × 150 KB ≈ 600 KB < 1 MiB doc limit; rules check `land.photos.size() <= 3` |
| Owner notification | Trigger Email | **EmailJS** from the client (200/month free) with templates `new_lead` and `new_request`; plus realtime admin board. Snippet: |

```ts
import emailjs from "@emailjs/browser";
export async function notifyOwnerNewRequest(r: Request) {
  if (!import.meta.env.VITE_EMAILJS_SERVICE_ID) return;
  await emailjs.send(import.meta.env.VITE_EMAILJS_SERVICE_ID, import.meta.env.VITE_EMAILJS_TEMPLATE_NEW_REQUEST,
    { request_id: r.requestId, name: r.contact.name, phone: r.contact.phone, pincode: r.contact.pincode,
      summary: `${r.requirements.bhk} BHK · ${r.requirements.toilets} toilets · ${r.requirements.floors} floors`,
      admin_link: `${location.origin}/admin/requests/${r.id}` },
    { publicKey: import.meta.env.VITE_EMAILJS_PUBLIC_KEY });
}
```

| `setUserRole` | callable | Not available; set the claim once with `scripts/setAdmin.ts` from the developer machine |
| `exportLeadsCsv` | callable | Client-side CSV from the admin board's loaded documents |
| Project pausing | n/a | Firebase Spark does not pause projects; Firestore 50k reads/day is ample |

Switching Spark → Blaze later needs no data migration; re-enable Phone Auth and deploy Functions.

---

## 17. Antigravity build order

Feed as sequential tasks; each should compile and pass tests before the next.

1. **Scaffold**: npm workspaces with `apps/web` (Vite + React + TS + Tailwind), `functions`, `packages/shared`; configs from §2; `firebase init` files; `.env.example`.
2. **Shared package**: `types.ts` (§3), `constants.ts`, `status.ts` (§9.2), `links.ts` (§8.9), `pricing.ts` (§7), `schemas.ts` incl. `buildAnswersSchema`/`buildRequirementsSchema`/`buildLandSchema` (§8.4, §12) + Vitest tests.
3. **Rules and indexes**: `firestore.rules`, `storage.rules`, `firestore.indexes.json` (§4–5) + rules tests on emulator.
4. **Auth and shell**: `lib/firebase.ts` (emulator switch, App Check), `useAuth` (writes `lastLoginAt`, `consentAt`, `lastSeenAt`), `Login` (Phone OTP with invisible reCAPTCHA, Google, consent line), `AppShell`, `Logo`, guards, routes with placeholder pages.
5. **Functions part 1**: `admin.ts`, `util.ts`, `email.ts`, `onLeadCreated`; verify in emulator that a new auth user yields a lead + mail doc.
6. **Config and public pages**: `useConfig`, `seedConfig.ts`, `Landing` (hero, how-it-works, flat prices if `showPrices`, `PincodeChecker`), `ServiceAreas`, `Support`, `LegalPage` (markdown).
7. **Wizard**: `wizardStore` + autosave (§8.3), resume banner, `StepContact`, `StepLocation`, `StepLand` (+ `PhotoUploader`, `lib/upload.ts`), `StepRequirements` (dynamic options + `QuestionRenderer` + `IndicativePriceCard`), `StepReview` + submit.
8. **Functions part 2**: `onRequestSubmitted` with ID allocation, lead sync, owner + user emails; emulator tests incl. idempotency and month rollover.
9. **User tracking**: `ThankYou`, `MyRequests`, `RequestDetail` (`StatusTracker`, `DeliveryLogList`, `NotesFromTeam`, `CallWhatsAppButtons`).
10. **Admin core**: `RequireAdmin`, `Dashboard` KPIs, `LeadsBoard` (realtime, filters, Call/WhatsApp, follow-up date, private notes), `RequestsTable`, `AdminRequestDetail` (`StatusControl` with mirroring, `NotesPanel`, `DeliveryLogForm`), `withAudit()`.
11. **Admin configuration**: `PricingEditor`, `FormBuilder` (`OptionListEditor`, `QuestionEditor`), `PincodeManager` (CSV import), `ContentEditor`, `AdminUsers` + `setUserRole`, `exportLeadsCsv` button.
12. **Polish**: loading/empty/error states, accessibility pass, Lighthouse ≥ 85 mobile, GA4 events (`sign_in`, `wizard_step`, `photo_uploaded`, `request_submitted`, `price_viewed`, `call_clicked`, `whatsapp_clicked`).
13. **Ops**: GitHub Actions, dev → prod, seed prod config, first admin, budget alert, Trigger Email SMTP verified sender, backups, UAT checklist sign-off, hand over admin walkthrough.

---

## 18. v2 extension note (payments)

When payments return: add `payment` object to `Request`, a `PENDING_PAYMENT`/`PAID` pair between `IN_DISCUSSION` and `DESIGN_IN_PROGRESS` (or a separate `payments` collection), a callable `createRazorpayOrder` that recomputes the agreed amount server-side from an admin-entered `agreedPrice`, and the `razorpayWebhook` HTTPS function. The v0.1 LLD in `docs/archive-v0.1/03-LLD.md` §6.2–6.3 contains ready code for both.
