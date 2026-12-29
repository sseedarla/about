<div align="center">

# Sunil Seedarla

**Senior QA Engineer** · Mobile, Web, Healthcare ERP/RCM & AI-Native QA  
Hyderabad, India · Open to Remote / Hybrid / Onsite · 15 Days Notice

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3500&pause=1200&color=38BDF8&center=true&vCenter=true&width=640&lines=6%2B+Yrs+Software+QA+%7C+Life360+%26+Vida+Health+%7C+14%2B+Real+Devices;4%2B+Yrs+US+Healthcare+RCM+%26+EHR+Migrations+(Aprima+%2F+Athena);Playwright+%2B+TypeScript+%E2%80%A2+Appium+%E2%80%A2+Charles+Proxy+%E2%80%A2+AI-Native+QA)](https://github.com/sseedarla)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sunilsunils-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8)](https://www.linkedin.com/in/sunilsunils/)
[![Email](https://img.shields.io/badge/Email-sunilseedarla%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=F87171)](mailto:sunilseedarla@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-sseedarla%2FPortfolio-0F172A?style=flat-square&logo=github&logoColor=34D399)](https://github.com/sseedarla/Portfolio)
[![Resume](https://img.shields.io/badge/Resume-PDF-0F172A?style=flat-square&logo=adobeacrobatreader&logoColor=A78BFA)](https://github.com/sseedarla/about/blob/main/SunilSeedarlaResume.pdf)

</div>

---

## Summary

Senior QA Engineer with **6+ years in software quality engineering** across high-scale consumer mobile apps (**Life360**, **Vida Health**) and US healthcare ERP/EHR platforms, backed by **4+ years in US medical billing & Revenue Cycle Management (RCM)**.

I focus on **root-cause engineering over surface-level UI checks**—isolating failures across `adb logcat`, `Charles Proxy` network traces, REST APIs, and analytics telemetry (`Amplitude`, `Statsig`, `LaunchDarkly`). Currently advancing into **Playwright (TypeScript)**, **prompt-driven test generation**, and **AI-native QA agent workflows**.

| Experience | Real-Device Lab | Test Coverage | Domain Depth |
| :--- | :--- | :--- | :--- |
| **6+ Years** Software QA | **14+ Physical Devices** (iOS & Android) | **150+ Core Scenarios** in TestRail | **4+ Years** US Healthcare RCM & EHR |

---

## Technical Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Automation & API** | `Playwright (TypeScript)` · `Appium (Java)` · `Selenium (Java)` · `TestNG` · `RestAssured` · `Postman` · `JMeter` |
| **Mobile & Debugging** | `iOS (TestFlight / Sandbox)` · `Android (ADB / Logcat / Play Beta)` · `Charles Proxy` · `Network & Offline QA` |
| **Telemetry & Releases** | `Amplitude` · `Statsig` · `Braze` · `LaunchDarkly` · `Firebase` · `Apple Sandbox` · `Google Play Billing` |
| **CI/CD & Management** | `Jenkins` · `Sauce Labs` · `GitHub Actions` · `AWS` · `TestRail` · `Jira` · `Confluence` |
| **Healthcare ERP / RCM** | `Aprima` · `Athenahealth` · `HealthFusion` · `Patient Registration` · `Eligibility & Claims` · `Office Migrations` |
| **Languages & AI-Native** | `Java` · `TypeScript` · `Kotlin` · `Bash` · `SQL` · `Prompt-Driven QA` · `QA Agents` |

---

## Experience & Impact

### Sr Software Test Engineer L2 — *Life360 & Vida Health* (`Apr 2022 – Sep 2025` · Remote)
- Authored and executed **150+ TestRail scenarios** covering real-time location tracking, safety alerts, messaging, accounts, and subscriptions.
- Validated builds across **14+ physical iOS and Android devices** under poor connectivity, offline transitions, and OS permission edge cases; led **TestFlight** & **Google Play Beta** rollouts.
- Verified in-app purchases & renewals (**Apple Sandbox**, **Google Play Billing**), event accuracy (**Amplitude**, **Statsig**), messaging (**Braze**), and feature flags (**LaunchDarkly**).
- Triaged production-grade defects using **Charles Proxy**, **ADB/Logcat**, and **Postman**; maintained **Appium (Java)** regression suites on **Jenkins** and **Sauce Labs**, supporting a **5-month idea-to-rollout** release.

### Software Test Engineer L1 & Scrum Master — *TechO2* (`Jun 2019 – Mar 2022` · Hyderabad)
- Led end-to-end functional, regression, and UAT testing for US healthcare ERP/EHR platforms (**Aprima**, **Athenahealth**, **HealthFusion**), **REEL LMS**, e-commerce payments, and medical exam portals.
- Built **Selenium (Java)** regression scripts for critical workflows, cutting manual regression cycle time.
- Acted as **Scrum Master**, facilitating sprint ceremonies and partnering directly with the client CTO and engineering leads on requirements and release readiness.

### Senior Associate / Team Leader — *JSD Medical Business Management Services* (`Jul 2015 – Sep 2019`)
- Directed US outpatient medical & dental RCM operations: patient registration, insurance eligibility, claims processing, AR reconciliation, and old-to-new EHR office data migrations.

---

## QA Release Architecture

```mermaid
flowchart LR
    A[PRD & Shift-Left Review] --> B[Prompt-Driven Test Matrix]
    B --> C[TestRail + Playwright / Appium]
    C --> D[14+ Real Devices & Charles Proxy]
    D --> E[Jenkins & Sauce Labs CI]
    E --> F[LaunchDarkly & Amplitude Verification]
    F --> G[TestFlight / Play Beta Rollout]
```

---

## Interactive: Production Triage Lab (Mini-Game)

Test your debugging instincts on 3 real-world QA scenarios. Inspect the trace, pick a root cause, and expand to verify.

<details>
<summary><b>Case 01 · iOS In-App Purchase Succeeds, User Remains on Free Tier</b></summary>

```http
POST /v2/iap/apple/verify  -->  200 OK { "status": "valid", "plan": "gold" }
GET  /v1/user/entitlements -->  200 OK { "tier": "free", "source": "cache" }
```
**What is the most likely root cause?**
1. Apple Sandbox charged the wrong card
2. Client read stale entitlement cache before `LaunchDarkly` / backend entitlement sync completed
3. The iOS device has low storage

<details>
<summary>Reveal Diagnosis</summary>

**Answer: `2`** — The receipt verification succeeded, but the client pulled `/v1/user/entitlements` from cache before the async entitlement update or `LaunchDarkly` flag refresh propagated. Fix: force cache invalidation on IAP callback and verify the `Amplitude` `subscription_activated` event fires only after entitlement state updates.

</details>
</details>

<details>
<summary><b>Case 02 · Post-Migration Healthcare Claims Rejected at Clearinghouse (12% Failure)</b></summary>

```text
Migration Audit: Patients = 14,820 / 14,820 (100% match)
Clearinghouse Log: ERR_PAYER_ID_UNMAPPED on 12% of secondary claims
```
**Where did the migration QA gap occur?**
1. Patient demographic counts were validated, but payer IDs and secondary eligibility mappings were not reconciled
2. The clearinghouse server was offline
3. Front-desk browsers needed a hard refresh

<details>
<summary>Reveal Diagnosis</summary>

**Answer: `1`** — Row-count parity on patient demographics hides relational mapping bugs. Reconciling **payer IDs**, **eligibility rules**, and **AR balances** between the legacy EHR (`Aprima`) and target platform (`Athenahealth`) catches this before live billing.

</details>
</details>

<details>
<summary><b>Case 03 · Android Location Alerts Fail After 20 Minutes in Background</b></summary>

```text
$ adb logcat -v time | grep QA_TRACE
W/ActivityManager: Stopping service due to app standby bucket (RESTRICTED)
D/LocationWorker:  Job deferred — Doze mode active
```
**Which test condition reproduces this reliably?**
1. Running an emulator with `Stay Awake` enabled
2. Testing on a physical Android 14 device under battery optimization + network switching
3. Clearing app data before login

<details>
<summary>Reveal Diagnosis</summary>

**Answer: `2`** — Emulators rarely surface OEM battery throttling or Doze restrictions. Real-device testing with backgrounded app state, `adb logcat`, and network transitions is essential for location-based apps like Life360.

</details>
</details>

---

## Selected Repositories

| Repository | Stack | Purpose |
| :--- | :--- | :--- |
| [**Portfolio**](https://github.com/sseedarla/Portfolio) | `HTML / CSS / JS` | Interactive QA portfolio with workbench simulations & case studies |
| [**AppiumFrameworkCloud**](https://github.com/sseedarla/AppiumFrameworkCloud) | `Java / Appium` | Cloud-ready mobile test automation framework |
| [**RestAssured**](https://github.com/sseedarla/RestAssured) | `Java / RestAssured` | REST API automation & response schema validation |
| [**appium**](https://github.com/sseedarla/appium) | `Java / Appium` | Mobile UI automation scripts & utilities |
| [**Kotlin**](https://github.com/sseedarla/Kotlin) | `Kotlin` | Kotlin practice & mobile automation exploration |
| [**shell**](https://github.com/sseedarla/shell) | `Shell` | CLI & environment automation helpers |

---

## GitHub Activity

<div align="center">

![Contribution Snake](https://raw.githubusercontent.com/sseedarla/about/output/github-contribution-grid-snake-dark.svg)

<br/>

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=sseedarla&show_icons=true&count_private=true&theme=github_dark&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=sseedarla&layout=compact&theme=github_dark&hide_border=true)

</div>

---

<div align="center">

**Contact:** [sunilseedarla@gmail.com](mailto:sunilseedarla@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sunilsunils/)

</div>
