# `app_blueprint.md`
**LocalBoost AI — Production System Blueprint & Specification**  
**Aetheria Scientific OS Architecture Document**  
**Document Version:** `1.0.0-PROD` | **Security Level:** `HOST-ENCRYPTED`

---

## 1. Executive Summary & Product Identity

### 1.1 Metadata & Identity Matrix
| Attribute | Specification |
| :--- | :--- |
| **Product Name** | **LocalBoost AI** |
| **Internal Codename** | *Auto-Growth Marketing Chat* |
| **Package ID / App ID** | `ai.localboost.app` |
| **Current Target Version**| `v1.0.0` (Build `10001`) |
| **Lead Architect** | **Shamim Reza Saikat** |
| **Target Distribution** | Primary: Android APK (via Capacitor 6.x)<br>Secondary: Standalone PWA (iOS/Safari parity via Web Manifest) |
| **Pricing Architecture** | One-time purchase tier: **$7.00 – $12.00 USD** (Perpetual license, zero recurring subscriptions) |

### 1.2 Core Value Proposition
LocalBoost AI delivers immediate, hyper-targeted local commercial visibility for micro-businesses, independent contractors, and local service providers. Operating entirely without continuous API subscription dependencies, it deterministically generates:
1. **Geo-Targeted Keyword Matrices:** Combinatorial City/State/ZIP-anchored terms for Google Search & High-Intent Google Ads.
2. **Organic Social Syndication:** Facebook Marketplace listing drafts and localized, algorithm-optimized hashtag clusters.
3. **Frictionless Conversion:** 1-tap clipboard delivery for rapid deployment into ad managers, Google Business Profiles (GBP), and social chats.

### 1.3 Zero-Quota Constraint & Fee Transparency
* **API-Quota-Free Guarantee:** The baseline product operates via an embedded client-side combinatorial engine and offline rule templates. It never locks functionality behind recurring paid OpenAI/Anthropic model calls.
* **Payment Processor Overhead (Gumroad Baseline):**
  * Sale Price: `$10.00`
  * Platform Fee: `10%` flat (`-$1.00`)
  * Payment Processing: `2.9% + $0.30` (`-$0.59`)
  * **Net Unit Realization:** `~TODO / VERIFY net after Gumroad + processing fees
  * *No recurring cloud server infrastructure overhead; gross margin per unit approaches ~98% post-processor deduction.*

---

## 2. System Topology, Control Plane & CI/CD Pipeline

```
[ Termux Environment (Mobile Host) ] <--- Git Over SSH ---> [ ASUS X556UQ (Local Node) ]
                    \                                            /
                     \---> [ GitHub Repository (Private) ] <----/
                                      |
                           [ GitHub Actions Runner ]
                          (ubuntu-latest / Java 17)
                                      |
                             [ Release Artifact ]
                           ai.localboost.app.apk
```

### 2.1 Control Plane & Agent Ownership
* **Sovereign Agent Model:** All code modifications, PRs, and branch deployments originate from the host's authenticated local terminal (Termux Git client or ASUS X556UQ host terminal).
* **Restricted Contractor Boundary:** External automated bots or unvetted LLM integrations are prohibited from executing automated direct merges to the `main` branch. Merges demand an authenticated GPG-signed commit or an explicit manual terminal fast-forward by the Lead Architect.

### 2.2 Hardware & Build Factory Specifications
* **Edge Terminal Node:** Mobile Termux (Android 12/13/14, aarch64), used for hot-patching, telemetry inspection, and git commit orchestration.
* **Local Compute Host:** ASUS X556UQ Workstation:
  * CPU: Intel Core i5/i7 (6th Gen Skylake architecture)
  * GPU: NVIDIA GeForce 940MX (2GB VRAM - Bounded, non-CUDA inference mode)
  * RAM: Bounded allocation (8GB–12GB physical capacity); local dev engines must limit memory footprints to $\le 2.5\text{ GB}$.
* **Cloud Factory (CI/CD):** GitHub Actions Runner (`ubuntu-latest`):
  * Node.js: `v20.x` LTS
  * JDK/Java: `17` (Eclipse Temurin)
  * Android SDK Build-Tools: `34.0.0`
  * Capacitor CLI sync & Gradle distribution caching enabled.

### 2.3 Decoupled Thin-Client Architecture
* **Interface Layer:** Pure Vanilla ES6+ Web Components or ultra-light Vite template (`www/index.html`, `www/css/main.css`, `www/js/app.js`).
* **Packaging Bridge:** Capacitor 6 (`capacitor.config.json`) wrapping the `www/` build target directly into the native `android/` project scaffold.
* **Offline Independence:** Content dictionaries, localized zip-code centroids, and industry copy-structures reside in immutable assets within the compiled binary (`www/assets/data/`). Zero API dependencies are required to assemble commercial campaigns.

### 2.4 Secret & Token Isolation Guardrails
* **Client-Side Zero-Trust:** No GitHub Personal Access Tokens (PATs), production keystore credentials, or vendor API keys shall ever exist in source code, client bundles (`www/`), or decompilable strings within the APK.
* **Signing Keystore Security:** Release keys (`release-keystore.jks`) are base64-encoded and held exclusively within **GitHub Actions Secrets** (`ANDROID_RELEASE_KEYSTORE_BASE64`).
* **Proxy Requirement for Enhanced AI Runs:** If an optional generative query is made, it must terminate at an authenticated, rate-limited proxy (e.g., Firebase Cloud Functions v2 backed by Google Cloud Secret Manager). The client passes only an ephemeral session token.

---

## 3. App DNA, Data Schemas & Freshness Gates

### 3.1 Growth Pack Schema (`schemas/growth_pack.schema.json`)
The immutable contract governing campaign generation templates:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GrowthPack",
  "type": "object",
  "required": ["pack_id", "industry_key", "version", "status", "verified_at", "templates"],
  "properties": {
    "pack_id": { "type": "string", "pattern": "^gp_[a-z0-9_]{4,32}$" },
    "industry_key": { "type": "string", "enum": ["plumbing", "roofing", "detailing", "hvac", "cleaning", "general_retail"] },
    "version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
    "status": { "type": "string", "enum": ["ACTIVE", "ARCHIVED", "DONE"] },
    "verified_at": { "type": "string", "format": "date-time" },
    "source_url": { "type": "string", "format": "uri-reference" },
    "templates": {
      "type": "object",
      "required": ["facebook_post", "marketplace_description", "google_keywords"],
      "properties": {
        "facebook_post": { "type": "array", "items": { "type": "string" } },
        "marketplace_description": { "type": "string" },
        "google_keywords": { "type": "array", "items": { "type": "string" } }
      }
    }
  },
  "additionalProperties": false
}
```

### 3.2 Offline Fallback Structure (`www/assets/data/fallback_packs.json`)
```json
{
  "packs": [
    {
      "pack_id": "gp_detailing_001",
      "industry_key": "detailing",
      "version": "1.0.0",
      "status": "ACTIVE",
      "verified_at": "2026-12-31T00:00:00Z",
      "source_url": "TODO / VERIFY",
      "templates": {
        "facebook_post": [
          "🚗 Bringing the showroom shine directly to your driveway in {CITY}, {STATE}! Special offer this week: Get {OFFER} when you book today. Slots are filling up fast for ZIP {ZIP} residents! Drop a comment or message us directly.",
          "Transform your ride without leaving your house in {CITY}. We specialize in high-end exterior restoration and interior sanitization. Book now and claim: {OFFER}!"
        ],
        "marketplace_description": "Mobile Auto Detailing Services in {CITY}, {STATE} ({ZIP}).\n\nPackage includes: Deep interior extraction, multi-stage hand wash, clay bar treatment, and wheel decontamination.\n\nCurrent Promotion: {OFFER}.\n\nFully licensed and insured. Message for an instant quote!",
        "google_keywords": [
          "mobile auto detailing {CITY}",
          "best car wash {ZIP}",
          "paint correction {CITY} {STATE}",
          "interior car detailing near me",
          "affordable car detail {CITY}"
        ]
      }
    }
  ]
}
```

### 3.3 Data Hygiene & Freshness Gatekeeper Rules
1. **Compilation Gate:** Any data pack where `"status" !== "ACTIVE"` is stripped out of production bundles during the packaging phase.
2. **Freshness Invalidation:** Any growth pack whose `"verified_at"` epoch exceeds $180\text{ days}$ ($15,552,000\text{ seconds}$) without explicit re-verification drops into a warning state and is blocked from algorithmic priority.
3. **Integrity Rule:** `source_url` cannot be null; it must link to verified internal or upstream market validation schemas.

---

## 4. Core Modules & Feature Specifications

### 4.1 Primary Track: LocalBoost AI Engine

```
[ User Input Form ]
  ├── Industry / Business Type
  ├── Custom Offer / Promotion
  └── Target Location (City, State, ZIP)
              │
              ▼
[ Combinatorial Rules Engine ] ──(If Network Available & Proxied)──► [ Optional Proxy LLM ]
              │                                                             │
              ├─────── Fallback / Deterministic Yield <─────────────────────┘
              ▼
[ Output Generator Hub ]
  ├── Facebook Marketplace Ad Copy
  ├── High-Intent Local Hashtags (#CityDetailing, #StatePlumbing)
  └── Google High-Intent Keywords ([best plumber City], [ZIP HVAC service])
              │
              ▼
[ 1-Tap System Clipboard Injector ] ──► (Copied to Android/Web Clipboard)
```

#### Detailed Execution Profile
* **Module Identifier:** `engine/localboost_core.js`
* **Input Interfaces:**
  * `business_type`: String (Sanitized, $\le 60\text{ chars}$)
  * `offer_text`: String (e.g., "$25 Off First Service", $\le 100\text{ chars}$)
  * `geo_city`: String ($\le 50\text{ chars}$)
  * `geo_state`: String (2-letter US State code or international region code, $\le 10\text{ chars}$)
  * `geo_zip`: String (5-digit US Postal or local alphanumeric code, $\le 10\text{ chars}$)
* **Processing Logic:**
  1. Normalize input tokens: enforce uppercase states, title-case cities, trimmed ZIP codes.
  2. Query `fallback_packs.json` matching `industry_key` to normalized business type.
  3. If match found, interpolate strings: replace `{CITY}`, `{STATE}`, `{ZIP}`, `{OFFER}`.
  4. If unmatched, invoke the deterministic fallback meta-template to construct standard commercial intent arrays.
  5. Concatenate high-conversion hashtags: `#${City}${Industry}`, `#${State}${Industry}`, `#Local${Industry}`.
* **Output Interface:** Structured tabbed view (Marketplace Post, FB Hashtags, Google Ads terms).
* **Storage:** Results written to `localStorage.getItem("lb_recent_campaigns")` (FIFO queue capped at 25 entries).

---

### 4.2 Companion Track A: BD Job Tracker (`bdjobtracker`)
*Current State: Secondary/Reference Track (Code-Isolated).*

* **Module Purpose:** Telemetry-focused, strict government/NGO circular analyzer and deadline monitor for the Bangladesh market.
* **UI Palette:** Deep-navy telemetry layout (`background: #0B132B; surface: #1C2541; accent: #48CAE4; text: #FFFFFF;`).
* **Source Database:** `assets/data/circulars.json`.
* **State Isolation Rule:** 
  * Only records with `"status": "ACTIVE"` are mounted to the view.
  * Records with `"status": "DONE"` or `"status": "ARCHIVE"` are excluded.
  * *Strict Exclusion:* Internal departmental leave orders, seniority rosters, and notifications with expired deadlines are discarded at parse time via date-boundary verification:
    $$\text{Deadline} \ge \text{Date.now()}_{\text{UTC}}$$

---

### 4.3 Companion Track B: Manga Animation Player
*Current State: Secondary/Reference Track (Code-Isolated).*

* **Module Purpose:** Ultra-lightweight deterministic timeline player for high-cadence motion comics.
* **Architecture:** Decoupled animation playback running on HTML5 Canvas / WebGL.
* **Timeline Schema:** `assets/chapters/{chapter_id}/timeline.json`.
* **Guarantees:** Zero on-device diffusion inference, zero LLM dependencies. Operates exclusively via deterministic keyframe transforms (CSS3 GPU matrix hardware transforms: `scale3d`, `translate3d`, coordinate shake, and WebAudio SFX triggers).

---

## 5. Telemetry, State Models & Guardrails

### 5.1 Local Flight Recorder Telemetry
To achieve true operational sovereignty without telemetry backdoors or quota drain, events are appended locally to an on-device FIFO buffer and exported via `flight_recorder.csv`:

```
timestamp_iso,session_id,event_name,latency_ms,resonance_score,error_code
2025-05-18T10:14:22Z,sess_a1b2,GENERATE_SUCCESS,14.2,0.98,NONE
2025-05-18T10:15:01Z,sess_a1b2,CLIPBOARD_COPY,2.1,0.99,NONE
```

* **Storage Target:** IndexedDB or Capacitor Filesystem directory (`lb_telemetry_logs/`).
* **Buffer Cap:** Hard capped at 2,000 rows. Drops oldest entries upon reaching boundary limits.

### 5.2 Bounded Resource Profiles
* **CI Hardware Guardrails:**
  * GitHub Action Timeout: Capped at `15 minutes`.
  * `concurrency.cancel-in-progress`: Set to `true` to kill redundant builds on rapid branch updates.
  * Execution limited strictly to changes in path: `www/**`, `android/**`, `.github/workflows/**`.
* **Client Device Limits (ASUS Host & Low-Spec Android Devices):**
  * DOM Node Cap: Maximum 350 nodes rendered concurrently in the viewport.
  * Zero active background daemons when the app transitions to `pause` lifecycle state.

### 5.3 Resonance Engine State Model
The system vitality and structural alignment are tracked via our Aetheria Equilibrium Formula:

$$I_{t+1} = \text{clamp}\Big(I_t - (\Delta \text{Gap} \cdot \alpha) + \text{Recovery}, \; 0.0, \; 1.0\Big)$$

Where:
* $I_t$: The current system integrity/resonance index at time step $t$.
* $\Delta \text{Gap} = |E_{\text{expected}} - E_{\text{observed}}|$: Drift from target operational behavior (e.g., UI latency, missing schema keys, or failed generation cycles).
* $\alpha$: Vulnerability attenuation factor (configured strictly to $0.05$).
* $\text{Recovery}$: Baseline healing rate per clean operational cycle ($+0.01$).
* **FSM Guardrail:** If $I_t < 0.60$, the system enters a defensive degraded mode—disabling complex UI transitions and running strictly on hardened, deterministic fallbacks.

```
       [ HIGH RESONANCE (0.80 - 1.00) ]
                      │
           ΔGap > 0.40│ Recovery Cycles
                      ▼
       [ NOMINAL MODE (0.60 - 0.79) ]
                      │
           ΔGap > 0.60│ Recovery Cycles
                      ▼
       [ DEGRADED DEFENSE (0.00 - 0.59) ]
           (Lock animations, enforce 100% 
            deterministic local fallbacks)
```

### 5.4 Human-in-the-Loop Release Gate
1. Automated CI pipelines may only produce unsigned/test APK artifacts on secondary branches.
2. Production builds to `main` require explicit, manual trigger (`workflow_dispatch`) or a verified merge signed off by **Shamim Reza Saikat**.
3. Release APK publishing to Gumroad or deployment distribution requires local physical terminal verification.

---

## 6. Repository & Directory Scaffold

```
ai.localboost.app/
├── .github/
│   └── workflows/
│       └── build-apk.yml           # Headless Android Capacitor CI/CD Factory
├── android/                        # Capacitor-generated native Android wrapper
├── schemas/
│   ├── growth_pack.schema.json     # Campaign template validation schema
│   └── telemetry.schema.json       # Flight recorder validation schema
├── telemetry/
│   └── flight_recorder.csv        # Local test harness record
├── www/
│   ├── assets/
│   │   ├── css/
│   │   │   └── main.css            # Ultra-light responsive interface
│   │   ├── data/
│   │   │   └── fallback_packs.json # Immutable commercial templates
│   │   └── icons/
│   │       ├── icon-192.png
│   │       └── icon-512.png
│   ├── js/
│   │   ├── app.js                  # Core controller & clipboard handling
│   │   ├── engine.js               # Combinatorial keyword & copy generator
│   │   └── flight_recorder.js      # Telemetry logger & clamp state machine
│   ├── index.html                  # Core application presentation DOM
│   └── manifest.json               # Safari/iOS & Chrome PWA metadata
├── capacitor.config.json           # Native runtime configuration
└── package.json                    # Dependency and script manifests
```

### 6.1 Capacitor Configuration (`capacitor.config.json`)
```json
{
  "appId": "ai.localboost.app",
  "appName": "LocalBoost AI",
  "webDir": "www",
  "bundledWebRuntime": false,
  "server": {
    "androidScheme": "https",
    "cleartext": false
  },
  "android": {
    "buildOptions": {
      "keystorePath": null,
      "keystorePassword": null
    }
  }
}
```

### 6.2 Production CI/CD Workflow (`.github/workflows/build-apk.yml`)
```yaml
name: Build & Package LocalBoost AI (APK)

on:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-android:
    name: Build Production Android APK
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4

      - name: Setup Node.js 20.x
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Setup Java Development Kit (JDK) 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install Dependencies
        run: npm ci

      - name: Sync Capacitor Native Android Project
        run: npx cap sync android

      - name: Build Android Release APK via Gradle
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleRelease --stacktrace

      - name: Stage Production APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: LocalBoost-AI-v1.0.0-Release
          path: android/app/build/outputs/apk/release/app-release-unsigned.apk
          retention-days: 7
```

---

## 7. Verification, Distribution & Release Checklist

### Step 1: Static Analysis & Schema Integrity
- [ ] Run JSON Schema lint against `www/assets/data/fallback_packs.json` using `schemas/growth_pack.schema.json`.
- [ ] Verify zero occurrences of `eval()`, zero unvetted external scripts, and that strict Content Security Policy (`CSP`) meta headers are enforced in `www/index.html`.
- [ ] Confirm no third-party analytic trackers or external telemetry beacons are compiled in the client bundle.

### Step 2: Local Terminal & PWA Audit
- [ ] Serve `www/` locally via lightweight HTTP server:
  ```bash
  npx serve www -p 8080
  ```
- [ ] Verify ServiceWorker registration and offline load state in browser DevTools with network throttled to "Offline".
- [ ] Verify 1-tap copy executes reliably on mobile browser views (navigator.clipboard fallback tested).

### Step 3: CI/CD Build Verification
- [ ] Push signed patch commit to remote repository from ASUS/Termux node.
- [ ] Confirm `.github/workflows/build-apk.yml` triggers cleanly, finishes in $< 6\text{ minutes}$, and produces `app-release-unsigned.apk`.
- [ ] Verify zero leak of local environment paths or secrets in runner logs.

### Step 4: Native Signing & Sideload Integrity Check
- [ ] Download release artifact; execute local zipalign and apksigner with host production key:
  ```bash
  zipalign -v -p 4 app-release-unsigned.apk LocalBoost-aligned.apk
  apksigner sign --ks $LOCAL_KEYSTORE_PATH --out LocalBoost-Signed.apk LocalBoost-aligned.apk
  ```
- [ ] Sideload onto physical Android test device:
  ```bash
  adb install -r LocalBoost-Signed.apk
  ```
- [ ] Confirm zero runtime crashes on boot, offline input forms render accurately, and clipboard permissions pass cleanly.

### Step 5: Gumroad Direct-to-Consumer Packaging
- [ ] Package release asset into archive: `LocalBoost_AI_v1.0.0_Android.zip` (containing `LocalBoost-Signed.apk` and `README_INSTALL.pdf`).
- [ ] Configure listing:
  * **Price:** `$9.99` (One-time purchase).
  * **Digital Content:** Secure file delivery linked directly to the signed `.zip`.
  * **Accounting Check:** Calculate net fee allocation ($10.00 sale $\to \approx \TODO / VERIFY net after Gumroad + processing fees
  * **License Key Option:** Disabled for frictionless offline setup; security relies on native code execution and compiled schemas.

### Step 6: Rollback & Disaster Mitigation Runbook
1. If fatal regression or compilation break occurs on `main`, execute immediate rollback to last verified tag:
   ```bash
   git checkout main
   git revert --no-edit HEAD
   git push origin main
   ```
2. Trigger `.github/workflows/build-apk.yml` manually to re-compile the known-stable binary.
3. If bad APK was deployed to Gumroad, instantly replace the release file with the prior verified version (`LocalBoost_AI_v0.9.9_STABLE.zip`) and notify buyers via Gumroad's direct broadcast center.

