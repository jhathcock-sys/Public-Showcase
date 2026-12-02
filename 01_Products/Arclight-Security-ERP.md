---
title: Arclight Security ERP & CAD
description: Multi-tenant Tri-State (MD/DE/PA) security guard ERP and Computer-Aided Dispatch platform (v0.13.1, Sprints 1–5B + Native iOS) spanning FLSA payroll, Dark-Hours SLA billing, half-duplex PTT + Bluetooth RSM, armory/DVIR custody, fact-locked Gemini field intelligence, zero-scraper licensing, FCRA/I-9/W-4/OSHA compliance, and Expo SDK 52 New Architecture iOS.
tags:
  - products
  - arclight
  - compliance
  - erp
  - cad
  - multi-tenant
  - ios
updated: 2026-12-02
---

# Arclight Security ERP & Computer-Aided Dispatch

**Arclight Security (`v0.13.1` — Sprints 1–5B + Native iOS Verification)** is a multi-tenant Security Guard Enterprise Resource Planning (ERP), Workforce Management, and Computer-Aided Dispatch (CAD) platform engineered for contract security agencies operating across **Maryland, Delaware, and Pennsylvania**.

Mid-market security contractors (`25–500` officers) typically pay **`$25–$55+` per guard per month** stitching together a brittle four-vendor "Frankenstack":
- **Guard Tour & DAR:** Silvertrac, OfficerReports, GuardsPro, or TrackTik with multi-module creep and annual lock-ins.
- **Scheduling & Workforce:** Legacy schedulers built atop janitorial UIs that lack statutory license gating.
- **Payroll & Earned Wage Access:** Manual CSV exports into generic payroll tools that routinely break FLSA multi-rate blended overtime rules.
- **Push-to-Talk Radio:** Separate Zello Work (`~$8/user/mo`) or Motorola WAVE / hardware radio leases (`$25–$35+/mo` over 30-month terms).

Because these four tools share zero state, expired state cards pass schedulers silently, uncertified officers sign out weapons from armories, and unstaffed "dark hours" trigger liquidated damages before operations notices. Arclight replaces all four silos with one deterministic **5-package TypeScript monorepo** (`packages/domain`, `packages/compliance-engine`, `services/functions`, `apps/web-command`, `apps/mobile-guard`) backed by Cloud Firestore, **`84` Cloud Functions v2 (Node 22)**, **`80` Firestore composite indexes**, a Daylight Enterprise command console, a zero-leak client transparency portal, and an offline-capable **Expo SDK 52 (New Architecture + Hermes)** native field app.

---

## High-Level Multi-Tenant Architecture

```mermaid
flowchart LR
    WebCmd["Web Command Console\napps/web-command · React 19 · Vite"] --> Auth["Firebase Auth + App Check\nreCAPTCHA Enterprise · Play Integrity · App Attest"]
    MobGuard["Mobile Guard App\napps/mobile-guard · Expo SDK 52 · Hermes · Face ID"] --> Auth
    ClientPortal["Client Transparency Portal\nStrict CLIENT_VIEWER Read-Only Perimeter"] --> Auth

    Auth --> Rules["Firestore & Storage Rules\n/orgs/{orgId}/** · 80 Composite Indexes"]
    Auth --> Functions["84 Cloud Functions v2 (Node 22)\nservices/functions · Zod AuthClaimsSchema"]

    Functions --> Core["Shared Domain & Compliance Core\npackages/domain · packages/compliance-engine"]
    Functions --> Vault["Cloud KMS + Secret Manager\n34-Entry Catalog · Fail-Closed DryRun* Adapters"]
    Functions --> FieldAI["Fact-Locked Gemini REST\nPre-Egress PII Redaction · SHA-256 Attestation"]
```

Every tenant organization lives strictly under `/orgs/{orgId}/**`, gated by JWT custom claims (`orgId`, `role`, `clientId`, `siteIds`) and server-side Zod validation (`AuthClaimsSchema`) across every callable Cloud Function. All external vendor integrations (QBO, Stripe, Zeal, EWA, SMS, Email, Wallet Passes, Checkr/IdentoGO) default to fail-closed `DryRun*` adapters until live credentials are bound in Cloud Secret Manager.

---

## 1. Tri-State Statutory Compliance & Zero-Scraper Licensing (Sprints 1 & 5B)

Regulatory oversight across Maryland, Delaware, and Pennsylvania spans three incompatible state police regimes. Arclight encodes all statutory gates inside a shared zero-dependency package (`packages/compliance-engine`) audited independently under **Read-Only Primary-Statute Veto Power** and enforced at **three operational boundaries**: shift assignment (`assignOfficerToShift`), geofence clock-in (`clockInOutGeofence`), and armory checkout.

### Zero State-Portal Scrapers: Two-Person HR Document-Verified Licensing
Headless scraping against state licensing portals invites IP bans, brittle CAPTCHA breakage, and stale compliance state. Instead, Arclight enforces a deterministic **zero-scraper verification pipeline**:
- **Cryptographic Document Hashing & Two-Person HR Sign-Off:** Uploaded state guard cards, firearm permits, and training certificates are hashed (`SHA-256`) and require **two-person HR verification** before credentials transition to `VERIFIED`.
- **Multi-Tier Expiration Radar & Automatic Revocation:** A scheduled compliance sweep tracks **`90d` / `30d` / `7d` / `0d`** expiration thresholds. At midnight on `0d` expiration, scheduled jobs automatically **revoke dispatch eligibility and invalidate active Apple/Google Guard Wallet Passes** so lapsed officers cannot be scheduled or badged onto post.
- **PII-Minimized Agency Notifications:** Generates structured, **PII-minimized Delaware State Police (DSP) email drafts** for license roster updates without leaking unnecessary officer fields over plaintext mail.

| Jurisdiction | Regulatory Authority | Enforced Statutes, Training & Watchdogs |
| :--- | :--- | :--- |
| **Maryland (MD)** | Maryland State Police (MSP) | Active MSP Guard Card, **MD SB 760** training certification (`12h` initial / `8h` renewal), **Wear & Carry Permit (`16h`)** on armed posts, automated **MD `§ 19-414` 48-hour Use-of-Force reporting workflow & watchdog** (`forceReportDeadline: ISO`), and **"AI-Assisted" PDF evidentiary disclosure** whenever `polishedNarrative` accompanies immutable `rawOfficerTranscript`. |
| **Delaware (DE)** | Delaware State Police (DSP) | **Title 24 Ch. 13** bifurcation between **Yellow Card** (`16h` unarmed, 5-year cycle) and **Red Card** (`40h` armed firearm endorsement, strict annual Dec 31 expiration + 3-shoot qualification rule). Active Red Cards legally supersede Yellow Cards on unarmed posts. Enforces **19 Del. C. § 707** lone-worker fully paid 30-minute meal periods and PII-minimized DSP email drafts. |
| **Pennsylvania (PA)** | Pennsylvania State Police (PSP) | **Act 235 (`22 P.S. § 41`)** Lethal Weapons certification (`40h` training + physical/psychological clearance, strict 5-year hard expiration) gating armed shifts and armory issuance of **firearms, TASER CEWs, and expandable batons (`18 Pa. C.S. § 908`)**, alongside **`34 Pa. Code § 231.43(d)(2)`** multi-rate weighted-average overtime (*Chevalier* `0.5x` FWW banned). |

*Deep dive:* [Statutory Compliance as Deterministic Code](../03_Architecture-Deep-Dives/Statutory-Compliance-As-Code.md)

---

## 2. Financial Core, Fail-Closed Vendor Adapters & Half-Duplex PTT (Sprints 3A & 3B)

### Integer-Cent Payroll, Dark-Hours SLA & Accounting Adapters
- **Automated Dark-Hours SLA Reconciliation:** `calculateClientInvoiceFromShifts` compares contracted post hours against GPS-verified clock-ins. Whenever site coverage falls below **`98%`** due to unstaffed shifts, the engine flags the SLA breach, computes an automated **`10%` SLA penalty credit**, and formats formal `Newsreader` serif Client Invoices (`INV-YYYY-XXXX`).
- **FLSA `29 C.F.R. § 778.115` & PA `34 Pa. Code § 231.43(d)` Multi-Rate Overtime:** Guards splitting workweeks across unarmed and armed pay rates trigger integer-cents weighted-average regular-rate math (`0.5x` overtime premium across all hours `>40`), proportional state-by-state overtime allocation, local tax bucketing (`PA Act 32` PSD, Philadelphia, Wilmington, MD county), and real-time bill-to-pay margin calculation (`marginPct`).
- **Fail-Closed External Integrations:** QuickBooks Online (QBO balanced double-entry GL journals where `debits === credits`), Stripe invoicing, Zeal payroll disbursements, and Earned Wage Access (EWA) instant-payout caps all route through typed **`DryRun*` adapters** that fail closed with deterministic audit receipts until production secrets are provisioned.

#### Worked Integer-Cents Math Traces (Zero Floating-Point Drift)
All payroll and invoice routines convert dollar rates into integer cents (`Math.round(rate * 100)`) before computing averages or proportional splits:

| Worked Scenario | Concrete Inputs | Exact Integer-Cents Computation | Statutory Outcome |
| :--- | :--- | :--- | :--- |
| **Multi-Rate FLSA Workweek** | `32h` unarmed (`$18.00/h`) + `14h` armed (`$24.00/h`) = `46h` total (`6h` OT) | Straight earnings = `(32×1800) + (14×2400) = 91,200¢` (`$912.00`). Blended regular rate = `Math.round(91200 / 46) = 1,983¢/h` (`$19.83`). Half-time OT premium = `6 × Math.round(1983 * 0.5) = 5,952¢` (`$59.52`). | **Gross Pay: `$971.52`** (`PA`/`MD`/`DE` hours split proportionally) |
| **Dark-Hours Site SLA Breach** | `240h` contracted @ `$38.50/h`; `228h` staffed (`12h` dark = `95.0%` coverage) | Base staffed amount = `228 × 3850 = 877,800¢` (`$8,778.00`). Coverage `< 98.0%` triggers `10%` SLA credit = `87,780¢` (`$877.80`). | **Net Client Invoice: `$7,900.20`** with breach line audit |

### Tactical Half-Duplex PTT, Bluetooth RSM & Man-Down DSP
- **LiveKit Opus PTT & Native Bluetooth RSM:** Integrates live half-duplex tactical radio (`GlobalRadioDock.tsx` Spacebar PTT + `HoldToTalkBar.tsx` `76pt` mobile bar + native **Bluetooth Remote Speaker Microphone (RSM)** module) with HS256 LiveKit token minting, atomic floor leases, `<50ms` dead-man cutover, and dead-zone `STORE_AND_FORWARD` replay.
- **MD/PA Two-Party Wiretap Compliance & `10-33 SOS` Carve-Out:** Enforces explicit recording consent on standard radio channels while forcing **`10-33 SOS` distress alerts to signaling-only (`recordAudio: false`)** so life-safety preemption never violates two-party wiretap statutes.
- **Accelerometer Man-Down DSP:** On-device sensor fusion monitors for `>2.8 G` impact spikes followed by `<0.15 G` stillness intervals, escalating through an audible countdown cancellation window into automatic `10-33` distress dispatch.
- **Procedural Web Audio Signal Synthesizer:** Generates zero-dependency `AudioContext` chimes instead of fragile `.mp3` fetches:

| Signal Kind | Waveform & Frequency Envelope | Operational Meaning |
| :--- | :--- | :--- |
| **`CAD_DISPATCH`** | Sine `587.33 Hz (D5) -> 880.0 Hz (A5)` | Incoming priority dispatch call |
| **`LONE_WORKER_WARNING`** | Triangle double pulse `523.25 Hz (C5)` | Officer check-in interval overdue |
| **`DURESS_EMERGENCY`** | Sawtooth triad `880.0 Hz / 1174.66 Hz (D6)` | Urgent `10-33` / duress alert |
| **`SCAN_SUCCESS`** | Crisp sine `1046.5 Hz (C6)` (`75ms`) | Armory custody checkout/return verified |
| **`SCAN_BLOCKED`** | Low sawtooth drop `220.0 Hz -> 165.0 Hz` | Statutory credential gate rejected checkout |

*Deep dive:* [Half-Duplex Push-to-Talk Over LTE](../03_Architecture-Deep-Dives/Half-Duplex-PTT-Over-LTE.md)

---

## 3. Armory, Fleet DVIR, Patrol Tours, Gatehouse & Digital Wallet Passes (Sprints 4A & 4B)

- **Armory Custody & Fleet DVIR Interlocks:** High-liability sites track serialized custody across `FIREARM`, `TASER_CEW`, `BATON_ASP`, `BODY_CAMERA`, `RADIO`, `MASTER_KEY_RING`, and `PATROL_VEHICLE` assets (`IN_VAULT`, `CHECKED_OUT`, `MAINTENANCE`). Lethal-weapon checkouts require active, post-matched credentials (`MD_WEAR_CARRY`, `DE_RED_CARD`, `PA_ACT_235`); patrol vehicle checkouts validate an active `DRIVERS_LICENSE` and enforce structured **Driver Vehicle Inspection Reports (DVIR)** that lock defective cruisers into `MAINTENANCE` via `INSPECTION_FLAG` records.
- **`<35ms` USB & Bluetooth Scanner Wedge (`createScannerWedgeListener`):** Captures raw HID bursts from 1D/2D barcode scanners with zero driver installation, strips ISO/IEC 15424 AIM headers (`]C1`, `]e0`, `]Q1`, `]d2`) and control bytes, and completes badge + serial custody handoffs in under 2 seconds.
- **GPS / NFC / BLE Patrol Tours & Runsheets:** Officers verify site tours via geofenced GPS coordinates, tap-to-verify NFC checkpoint tags, and **`-78 dBm` BLE proximity beacons**, feeding real-time tour completeness metrics and mobile runsheets for roving patrol units.
- **Gatehouse Visitor & Parking Management:** Logs commercial visitors, vendor passes, vehicle plates, and parking enforcement violations directly against site accounts with timestamped photo evidence.
- **Apple Wallet & Google Wallet Guard Passes:** Issues cryptographically signed **Apple Wallet (`.pkpass`)** and **Google Wallet** officer credentials displaying active agency affiliation and verification status—wired directly to the Sprint 5B license expiry watchdog for automatic revocation upon expiration or termination.

---

## 4. Fact-Locked Gemini Field Intelligence (Sprint 5A)

Field officers frequently dictate chaotic incident notes in low light or under stress. Arclight uses AI strictly as a bounded, auditable drafting assistant—never as an unconstrained author of legal records:

- **Native Node 22 REST Transport:** Calls the Gemini REST API directly via native Node 22 `fetch` with deterministic `temperature: 0.0` JSON schema constraints, eliminating heavy client SDK bloat and cold-start overhead.
- **Pre-Egress PII Redaction:** Strips personally identifiable markers (SSNs, driver's license numbers, personal phone numbers, home addresses) **before** any transcript leaves the Cloud Functions boundary.
- **Immutable Evidence Chain & Human Attestation:** Every AI-assisted incident preserves the verbatim **`rawOfficerTranscript`** immutably alongside its **`SHA-256` integrity digest**. Polished narratives cannot publish or appear on client reports without an explicit **`officerApprovedAt` human attestation timestamp** and mandatory `"AI-Assisted"` PDF evidentiary disclosure.
- **MD `§ 19-414` 48-Hour Use-of-Force Workflow:** Automatically detects reportable use-of-force flags on Maryland posts, initiates a 48-hour statutory reporting countdown (`forceReportDeadline`), and locks supervisor review milestones before MSP submission.

---

## 5. FCRA Webhooks, KMS-Vaulted I-9/W-4 & OSHA Recordkeeping (Sprint 5B)

Sprint 5B completes the regulated HR, background-screening, and workplace-safety backbone required for multi-state security employers:

- **FCRA Background Screening (`Checkr` / `IdentoGO`):**
  - Verifies inbound webhooks using **constant-time HMAC verification against `rawBody`** to prevent timing attacks and body-re-serialization bypasses.
  - Enforces statutory **`5d` / `10d` / `7d` pre-adverse action waiting periods** and an automatic **dispute pause** that halts adverse-action finalization whenever an applicant contests a report.
- **KMS-Vaulted Digital Form I-9 & IRS Form W-4:**
  - Captures digital onboarding forms with **verbatim statutory perjury jurats** and encrypts sensitive payloads inside Cloud KMS-backed storage (`/officerConfidential/{userId}`) with **statutory retention locks** (`3 years` post-hire or `1 year` post-termination for I-9; `4 years` for W-4) preventing premature deletion.
- **OSHA `300` / `300A` / `301` & Tri-State FROI:**
  - Tracks workplace injuries with automated **`8h` (fatality)** and **`24h` (in-patient hospitalization, amputation, or loss of eye)** severe-incident reporting timers.
  - Enforces the OSHA **`180-day` combined cap** on days away from work and restricted duty, applies **`"Privacy Case"`** name masking on sensitive injury classes, locks logs under a **5-year statutory retention lock**, and generates jurisdiction-specific First Report of Injury (FROI) packets for **MD (`Form IA-1`)**, **DE (`IAB`)**, and **PA (`Form LIBC-344`)**.

---

## 6. Strict `CLIENT_VIEWER` Zero-Leak Perimeter & Callable Guards

Client property directors expect live operational visibility without exposing internal guard wages, phone numbers, FCRA background screenings, I-9/W-4 tax vaults, OSHA privacy cases, or draft investigations. `firestore.rules` and `storage.rules` enforce strict separation across all paths under `/orgs/{orgId}/`:

| Collection / Storage Path | `CLIENT_VIEWER` Access | Technical Enforcement Rule |
| :--- | :--- | :--- |
| `/clients/{clientId}` & `/sites/{siteId}` | **Scoped Read Only** | Matches `request.auth.token.clientId` |
| `/shifts/{shiftId}` & `/dispatchCalls/{callId}` | **Scoped Read Only** | Matches `resource.data.clientId == token.clientId` |
| `/incidents/{incidentId}` & `/incidents/**` Storage | **Filtered Read Only** | Requires `clientVisible == true && status != 'DRAFT'` |
| `/dars/{darId}` & `/policyDocuments/{docId}` | **Filtered Read Only** | Requires `clientVisible == true` (approved/public SOPs only) |
| `/clientInvoices/{invoiceId}` | **Scoped Non-Draft Read** | Excludes `DRAFT` invoices; matches `clientId` |
| `/users/{userId}` & `/credentials/{id}` | **DENIED** | Protects PII, state licenses, and private profiles |
| `/timecards/{id}` & `/payrollRuns/{id}` | **DENIED** | Protects internal bill-to-pay margin & guard wages |
| `/fcraChecks`, `/oshaLogs`, `/walletPasses` | **DENIED** | Blocks background screens, injury logs & pass tokens |
| `/shiftBids/{id}`, `/courses`, `/policyAcknowledgments` | **DENIED** | Explicitly blocked via `!isClientViewer(orgId)` |
| `/officerConfidential/{userId}` (KMS I-9/W-4 Vault) | **100% Client-Blocked** | `allow read, write: if false` (Admin SDK / Cloud KMS only) |
| `/radioChannels` & `/radioTransmissions` | **DENIED** | Tactical PTT channels strictly excluded from client portals |

```typescript
// Server-side callable authorization invariant: derive tenant identity strictly from verified JWT claims
export function assertTenantIsolation(authToken: unknown, requestedOrgId: string): AuthClaims {
  const claims = AuthClaimsSchema.parse(authToken);
  if (claims.orgId !== requestedOrgId) {
    throw new HttpsError("permission-denied", "Cross-tenant boundary violation blocked.");
  }
  if (claims.role === "CLIENT_VIEWER") {
    throw new HttpsError("permission-denied", "Client viewers hold strictly read-only perimeter access.");
  }
  return claims;
}
```

---

## 7. Scheduling Automation, State Decomposition & Production Onboarding (Sprints 2–2.5)

- **`T+5m` No-Show Watchdog & Zero-OT (`<=40h`) Ranked Backfill Cascade:** Nudges overdue officers at `T+5m`, alerts dispatch at `T+10m`, and ranks compliance-eligible backfill candidates at `T+15m` strictly by `(projectedWeeklyHours + shiftDuration <= 40)` first to eliminate unbilled overtime.
- **Master Recurring Shift Templates & Anti-Spoof Clock-In:** Supports `2-2-3`, `4-on-4-off`, and weekly rotations, Android mock-location rejection (`isFromMockProvider === false`), `horizontalAccuracyMeters <= 75`, `3s` accelerometer motion variance, toggleable liveness selfie punches, and **hard off-duty sensor teardown** whenever `shift.status !== 'IN_PROGRESS'`.
- **Modular State Decomposition (Wave 0):** Both frontend monoliths were decomposed into domain-scoped slices with `100%` public API backwards compatibility:

| Surface | Monolithic Baseline | Decomposed Core + Slices | Backwards Compatibility |
| :--- | :---: | :---: | :---: |
| **Web Command Context** (`apps/web-command`) | `10,895` LOC | **`421` LOC** orchestrator + **`12` domain slices** | `100%` public hook/context API preserved |
| **Mobile Field Store** (`apps/mobile-guard`) | `5,583` LOC | **`384` LOC** orchestrator + **`7` domain slices** | `100%` public store & offline FIFO API preserved |

- **Clean Production Provisioning & Onboarding:** Immutable `orgMode` (`SANDBOX` vs. `PRODUCTION`) lock in Firestore Rules, 5-step Agency Onboarding Wizard with atomic `<=400`-row RFC-4180 CSV Bulk Roster Importer (deterministically blocking privileged role escalation), 3-step `CLIENT_VIEWER` Portal Provisioning Wizard, 17-topic viewport-clamped `?` `HelpPopover`, and lazy-split `QuickStartDrawer`.

---

## 8. Hardening & Native iOS Verification (`v0.13.1`)

The `v0.13.1` release closed the gap between web-first ERP logic and native mobile security/build readiness:

- **34-Entry Cloud Secret Manager Catalog:** Consolidated every external API key, webhook signing secret, KMS reference, and wallet certificate into a single auditable `34`-entry Secret Manager manifest backed by fail-closed `DryRun*` adapters.
- **Mobile Face ID / Biometric Gate:** Sensitive officer surfaces (paystubs and confidential HR documents) are gated behind **`expo-local-authentication`** with a **`5`-minute session TTL** and automatic **background and context-switch relock** so shared or unattended field handsets never expose wage or tax records.
- **Native iOS Build Verified (Expo SDK 52 New Architecture + Hermes):**
  - Compiled cleanly under **Xcode `27.2` / iOS `27.2`** using a custom **`UIScene` Config Plugin** and workspace-aware **`pnpm` Metro configuration**.
  - Verified **`106` native targets** and **`92` CocoaPods pods** with a clean **iOS Simulator boot** and zero native link or runtime crash regressions.

---

## Verified `v0.13.1` Production Quality & Security Benchmarks

| Verification Pillar | Verified `v0.13.1` Metric | Enforcement Scope |
| :--- | :--- | :--- |
| **Automated Test Suite** | **`1,437` passing tests** (`1,002` workspace unit · `395` Vitest E2E across `92` suites · `40` Playwright browser E2E) | Tri-state compliance, FLSA/PA OT, SLA billing, PTT, armory/DVIR, Gemini fact-locking, FCRA/I-9/W-4/OSHA, onboarding & isolation |
| **Live Production Visual Verification** | **`13/13` live production views verified** (`0` console/page errors · `0px` mobile overflow) | Desktop `1440px` & Mobile `375px` viewports across Command Console & Client Portal |
| **Serverless & Database Footprint** | **`84` Cloud Functions v2 (Node 22)** · **`80` Firestore composite indexes** | Zod `AuthClaimsSchema` tenant isolation, `orgMode` immutability, `34`-entry Secret Manager catalog & fail-closed `DryRun*` adapters |
| **Static Lint & Type Safety** | **`0` `oxlint` warnings across `473` files** · **`5/5` strict TypeScript packages** | `packages/domain`, `packages/compliance-engine`, `services/functions`, `apps/web-command`, `apps/mobile-guard` |
| **Bundle Performance Budget** | **`402.15 kB` max Vite JS chunk (`< 500 KB`)** | Manual Rollup chunking & lazy-split routes/drawers |
| **Native iOS Build Verification** | **Expo SDK 52 New Architecture + Hermes** (`106` native targets · `92` pods) | Xcode `27.2` / iOS `27.2` `UIScene` Config Plugin, `pnpm` Metro config, clean Simulator boot |

### Unified Single-Core Stack vs. Four-Vendor "Frankenstack"

| Operational Capability | Legacy 4-Vendor Stack (`$25–$55+/guard/mo`) | Arclight Unified Monorepo (`v0.13.1`) |
| :--- | :--- | :--- |
| **Compliance-Gated Dispatch & Wallet** | Disconnected PDF spreadsheets (`$0` gate protection) | Zero-scraper two-person HR verification, `90/30/7/0d` radar & auto dispatch/wallet revocation |
| **Tactical PTT & Man-Down** | External `$8–$35+/mo` app/radio subscriptions | Integrated LiveKit Opus PTT + Bluetooth RSM + Man-Down DSP + `10-33 SOS` (`recordAudio: false`) |
| **Field AI, FCRA, I-9/W-4 & OSHA** | Fragmented HR/safety forms & manual PDFs | Fact-locked Gemini REST + constant-time FCRA webhooks + KMS I-9/W-4 vault + OSHA `300/300A/301` |
| **FLSA Payroll & Dark-Hours SLA** | Brittle Monday morning CSV cleanup | Automatic integer-cents weighted OT, county tax, `<98%` SLA reconciliation & fail-closed QBO/Stripe/Zeal/EWA |

---

## Remaining Before Commercial Pilot Launch

All core ERP, compliance, financial, AI, and native mobile engineering milestones (`Sprints 1–5B`) are complete and verified in isolation. Three operational activation gates remain before onboarding paying pilot agencies:

1. **Bind Live Production Vendor Credentials:** Populate the `34`-entry Cloud Secret Manager catalog with live production keys and certificates (QuickBooks Online, Stripe, Zeal, EWA, LiveKit, Gemini, Checkr/IdentoGO, SMS/Email transports, and Apple/Google Wallet signing certs). All external integrations currently fail closed in `DryRun` mode by design.
2. **Enforce Cloud Console App Check & Privileged MFA:** Flip Firebase App Check from monitoring to strict enforcement across **`App Attest`** (iOS), **`Play Integrity`** (Android), and **`reCAPTCHA Enterprise`** (Web), and enforce **TOTP MFA** for all privileged admin roles (`OWNER`, `ADMIN`, `SUPER_ADMIN`).
3. **Mobile Store Signing & Physical-Device Hardware Soak:** Provision mobile store signing profiles (**`EAS Build`**, **TestFlight**, and **Google Play Internal Track**), attach production mobile Firebase configuration files, and complete physical-device hardware soak testing across **Bluetooth RSM handsets, physical NFC checkpoint tags, Face ID/biometric lockouts, and sustained background GPS shifts**.

---

- **Cross-Cutting Deep Dives:** [Statutory Compliance as Code](../03_Architecture-Deep-Dives/Statutory-Compliance-As-Code.md) · [Half-Duplex PTT Over LTE](../03_Architecture-Deep-Dives/Half-Duplex-PTT-Over-LTE.md) · [Anti-Slop UI Engineering](../03_Architecture-Deep-Dives/Anti-Slop-UI-Engineering.md)
