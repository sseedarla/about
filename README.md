![Sunil Seedarla Banner](./assets/hero-banner.svg)

<p align="center">
  <a href="https://github.com/sseedarla/Portfolio"><img src="https://img.shields.io/badge/Portfolio-sseedarla%2FPortfolio-0F766E?style=flat-square&logo=github&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sunilsunils/"><img src="https://img.shields.io/badge/LinkedIn-sunilsunils-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sunilseedarla@gmail.com"><img src="https://img.shields.io/badge/Email-sunilseedarla%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## Live QA Workbench

![Live QA Workbench](./assets/qa-workbench.svg)

---

## What I Build & Focus On

- **Mobile & Real-Device Engineering:** Testing high-scale iOS & Android apps across **14+ physical devices**—network switching, offline states, TestFlight/Play Beta, and in-app purchase flows.
- **Root-Cause Debugging:** Tracing failures beyond the UI using **Charles Proxy**, **ADB / Android Logcat**, **Postman**, and telemetry (`Amplitude`, `Statsig`, `LaunchDarkly`, `Braze`).
- **Automation & AI-Native QA:** Building **Playwright (TypeScript)**, **Appium (Java)**, **Selenium**, and **RestAssured** suites alongside prompt-driven test generation and QA agents.
- **Healthcare ERP & Data Integrity:** Validating complex clinical, billing, and EHR migration workflows (`Aprima`, `Athenahealth`, `HealthFusion`).

---

## QA Arcade — Pac-Man Maze

![Pac-Man Maze Game](./assets/pacman-maze.svg)

---

## Interactive: Production Triage Mini-Game

Inspect the production trace, pick the root cause, and click to reveal the diagnosis.

<details>
<summary><b>Bug 01 · iOS In-App Purchase Succeeds, User Still Sees Free Tier</b></summary>

```http
POST /v2/iap/apple/verify   -->  200 OK { "status": "valid", "plan": "gold" }
GET  /v1/user/entitlements  -->  200 OK { "tier": "free", "source": "cache" }
```

- **A)** Apple Sandbox charged the wrong card
- **B)** Client read stale entitlement cache before `LaunchDarkly` / backend entitlement sync completed
- **C)** The iOS device ran out of storage

**Diagnosis — B:** Receipt verification succeeded, but `/v1/user/entitlements` served a cached `free` state before the async entitlement sync or feature flag refresh completed. Force cache invalidation on the IAP callback and verify the `Amplitude` `subscription_activated` event fires only after state updates.

</details>

<details>
<summary><b>Bug 02 · 12% of Healthcare Claims Rejected After EHR Office Migration</b></summary>

```text
Migration Audit:  Patients = 14,820 / 14,820 (100% match)
Clearinghouse:    ERR_PAYER_ID_UNMAPPED on 12% of secondary claims
```

- **A)** Patient counts matched, but payer IDs and secondary eligibility mappings were not reconciled
- **B)** The clearinghouse server was down
- **C)** Front-desk browsers needed a hard refresh

**Diagnosis — A:** Row-count parity on patient demographics hides relational mapping bugs. Reconciling **payer IDs**, **eligibility rules**, and **AR balances** between the legacy EHR (`Aprima`) and target platform (`Athenahealth`) catches this before live billing.

</details>

<details>
<summary><b>Bug 03 · Android Location Alerts Stop Firing After 20 Minutes in Background</b></summary>

```text
$ adb logcat -v time | grep QA_TRACE
W/ActivityManager: Stopping service due to app standby bucket (RESTRICTED)
D/LocationWorker:  Job deferred — Doze mode active
```

- **A)** Running an emulator with `Stay Awake` enabled
- **B)** Testing on a physical Android 14 device under battery optimization & network switching
- **C)** Clearing app data before login

**Diagnosis — B:** Emulators rarely surface OEM battery throttling or Doze restrictions. Real-device testing with backgrounded app state, `adb logcat`, and network transitions is essential for location-based apps.

</details>

---

## Featured Repositories

| Repository | Stack | Description |
| :--- | :--- | :--- |
| [**Portfolio**](https://github.com/sseedarla/Portfolio) | `HTML / CSS / JS` | Interactive QA portfolio with workbench simulations & case studies |
| [**AppiumFrameworkCloud**](https://github.com/sseedarla/AppiumFrameworkCloud) | `Java / Appium` | Cloud-ready mobile test automation framework |
| [**RestAssured**](https://github.com/sseedarla/RestAssured) | `Java / RestAssured` | REST API automation & response schema validation |
| [**appium**](https://github.com/sseedarla/appium) | `Java / Appium` | Mobile UI automation scripts & helper utilities |
| [**Kotlin**](https://github.com/sseedarla/Kotlin) | `Kotlin` | Kotlin practice & mobile automation exploration |
| [**shell**](https://github.com/sseedarla/shell) | `Shell` | CLI & environment automation helpers |

---

## Core Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **Automation & API** | Playwright (TypeScript), Appium (Java), Selenium (Java), TestNG, RestAssured, Postman, JMeter |
| **Mobile & Debugging** | iOS (TestFlight, Apple Sandbox), Android (ADB, Logcat, Play Beta), Charles Proxy |
| **Telemetry & CI/CD** | Amplitude, Statsig, Braze, LaunchDarkly, Firebase, Jenkins, Sauce Labs, GitHub Actions, AWS |
| **Languages & AI** | Java, TypeScript, Kotlin, Bash, SQL, Prompt-Driven QA, QA Agents |

---

## Engineering & GitHub Snapshot

![Engineering & Repository Snapshot](./assets/github-stats.svg)
