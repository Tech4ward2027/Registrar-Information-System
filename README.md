# Registrar Information System (RIS) for PUP Taguig

A centralized, web-based platform developed to modernize academic document request submission, verification, processing-status tracking, and release management for the **Office of the Campus Registrar** at the **Polytechnic University of the Philippines – Taguig Campus (PUP Taguig)**.

---

## Overview & Scope

Previously, registrar document requests at PUP Taguig relied on disconnected tools—including standalone online forms (Google Forms), spreadsheets and document templates (Microsoft Excel, Google Sheets, Microsoft Word), cloud folders (Google Drive), and physical logbooks—resulting in manual cross-checking, limited requestor status visibility, and on-campus follow-ups.

**RIS** centralizes core digital document-request workflows across five user roles (**Undergraduate Requestor**, **Student**, **Alumni** [SIS / NON-SIS], **Admin**, and **Super Admin**):
* **Requestor Workflows:** Undergraduate registration and email verification, multi-item document request submission, real-time item- and request-level status tracking, in-app and email notifications, RIS Inbox messaging, support tickets, and QR / 6-character short-code claiming references.
* **Registrar & Administrative Workflows:** Two-tier Cashier Official Receipt (OR) verification and reconciliation (with human-in-the-loop **AI-Assisted Label Suggestions** for unmatched receipt descriptions and controlled overrides), configurable working-day **Business Calendar** and SLA tracking, item-level **Deficiency Notices** (pausing affected item SLAs without canceling the entire request), **Dynamic Fulfillment Tracks** (e.g., Standard Track vs. Prior-Requirement Track), **Limited Free-Benefit Control** (Institutional First-Copy Free Issuance for COG/TOR upon graduation clearance and **RA 11261** First Time Jobseekers verification), version-controlled certificate templates and signatories, digital logbooks, operational analytics, and role switching.
* **Governance, Security & Continuity:** University Single Sign-On (Microsoft 365 SSO / IdP) with a restricted Super Admin emergency local login, server-side Role-Based Access Control (RBAC) and module-level permissions, **SHA-256 hash-chained** tamper-evident audit logs, records archiving, and system-health monitoring.

> **Operational Boundaries:** Physical fee collection at the campus cashier, physical document preparation/signing, and over-the-counter release remain outside the application. AI functionality is strictly a decision-support aid for Cashier reconciliation and does not independently approve payments or alter official records.

---

## Capstone Research Synthesis

* **Methodology & Frameworks:** Descriptive-developmental study with quantitative evaluation using an **Agile** development process (Requirements, Design, Development, Testing, Deployment), anchored on **Task-Technology Fit (TTF)** theory, structured via an **IPOF** conceptual model, and evaluated against six **ISO/IEC 25010:2011** quality characteristics (*Functional Suitability*, *Performance Efficiency*, *Compatibility*, *Usability*, *Reliability*, and *Security*).
* **Technical Software Evaluation:**
  * **Functional Suitability:** **246 / 246** test cases (**100.00%**) passed across 17 modules (`MOD-01` to `MOD-17`; 239 initial pass + 7 remediated and retested on Build v1.2).
  * **Performance Efficiency (Grafana k6, 10 / 25 / 50 VUs):** In the session-reuse retest on an upgraded staging host (2 vCPUs, 7.8 GiB RAM), RIS completed `358`, `958`, and `1,891` flows (`12.55` to `67.05 req/s`) with **100.00%** student request page availability (`p95`: `123.80 ms`, `40.16 ms`, `40.29 ms`), overall HTTP `p95` of `491.76 ms`, `74.47 ms`, and `73.97 ms` (`< 3,000 ms`), authenticated API (`HTTP 200`) `p95` of `1.24 s`, `1.07 s`, and `2.16 s` (`<= 3,000 ms`), and **0.00%** `HTTP 5xx` errors.
  * **Compatibility & Usability:** **15 / 15** cross-browser scenarios across Chrome, Edge, Firefox, Safari, and Opera (desktop & mobile) and **15 / 15** technical usability test cases passed.
  * **Reliability & Security:** **8 / 8** BCDR and continuity test cases passed (including `262.13 MB` encrypted backup in `4.35s`, off-site replication with SHA-256 checksum, 35-table restoration drill in `11.4s`, and `13,074` SHA-256 hash-chained audit rows verified with zero mismatches). Staging VAPT found **0 Critical** and **0 High** issues; 1 Medium (missing HTTP security headers) and 1 Low (server banner disclosure) finding were remediated and verified resolved alongside RBAC (`HTTP 403`), login rate limiting (`HTTP 429` after 10 attempts/min), and input/error hardening.
* **User Acceptance Testing ($n = 636$):** Exceeded the Cochran target of `385` (620 Students, 13 Alumni, 1 Student-Admin, 1 Admin, 1 Super Admin-Admin; non-probability voluntary sample). Composite ISO/IEC 25010 UAT mean: **4.70** (*Strongly Agree*, highest in Security at **4.73** and Functional Suitability at **4.71**); Overall Satisfaction mean: **4.69** (*Strongly Agree*).
* **Comparative Timed Workflow Gains:**
  * **Record Organization & Retrieval:** `116.00s` $\rightarrow$ `38.00s` (`78.00s` faster; **67.24%** reduction).
  * **Processing Updates & Audit Logging:** `101.00s` $\rightarrow$ `16.00s` (`85.00s` faster; **84.16%** efficiency gain).
  * **Requestor Status Access:** `84.00s` $\rightarrow$ `9.00s` (`75.00s` faster; **89.29%** reduction in access friction).

---

## Architecture & Tech Stack

| Layer / Component | Technologies & Services |
| :--- | :--- |
| **Backend & Real-Time** | PHP, Laravel, Laravel Reverb (WebSockets), Redis (cache, sessions, queues, scheduler/workers) |
| **Frontend** | JavaScript / TypeScript SPA, Vite, Tailwind CSS |
| **Database** | MySQL (relational schema; administered via MySQL Workbench) |
| **Infrastructure & Proxy** | Docker, Nginx reverse proxy, cloud-hosted architecture (documented with AWS components: CloudFront, S3, EC2/queue workers, RDS MySQL; external integrations: SSO/IdP, Cashier service, GUISIS, PUPTAPS, Email service, Anthropic API) |
| **Testing & QA Tooling** | PHPUnit, Pest PHP, Playwright, Grafana k6, OWASP ZAP, Nmap, Gobuster |

---

## Local Development

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Tech4ward2027/Registrar-Information-System.git](https://github.com/Tech4ward2027/Registrar-Information-System.git)
   cd Registrar-Information-System
