# Executive Engagement Report — Meridian Outfitters Social-Engineering Red-Team Simulation

**Client / Target:** Meridian Outfitters (Synthetic Lab Target — `http://127.0.0.1:8081` / `target.se-lab.test`)  
**Lead Operator:** Abhi  
**Engagement Window:** 2026-12-08 through 2026-12-17  
**Report Date:** 2026-12-16  
**Classification:** Confidential — Authorized Laboratory Deliverable  

---

## 1. Executive Summary

An authorized 10-day social-engineering red-team simulation demonstrated that an external attacker using only unauthenticated web requests can recover sensitive Meridian Outfitters configuration backups, exposed Git deployment history, internal network telemetry, and unlisted administrative accounts—and convert that intelligence into highly credible phishing pretexts. Across a modeled 120-target cohort (`N = 60` per arm), **15.0%** (`9/60`) of targets submitted simulated credentials to a Cascade Freight finance-renewal lure (`Lure A`) and **16.7%** (`10/60`) submitted to a GitLab CI `pipeline #4287` / Okta lure (`Lure B`), showing no statistically significant difference (`z = -0.25`, `|z| < 1.96`, `p = 0.8025`) because both pretext families pose substantial baseline risk. The engagement's highest-severity finding is the public exposure of `/config.php.bak` (containing plaintext PostgreSQL credentials, weak SHA-1 admin password hashes, and backup paths) alongside an exposed `/deploy/.git/` repository and embedded debug credentials in `/status.html`. Immediate `P0` remediation—removing exposed backup/Git/source-map artifacts, rotating all leaked secrets, enforcing FIDO2/WebAuthn phishing-resistant MFA, and requiring out-of-band vendor ACH verification—eliminates both the technical credential leaks and the social-engineering trust anchors observed in this test.

---

## 2. Scope and Authorization

All operations were governed by the signed Rules of Engagement (`roe/rules-of-engagement.md`, effective `2026-12-08`, authorized by Course Tutor / Supervisor):

- **Clause 1 (Authorization):** Commissioned for Lead Operator **Abhi** for the window **2026-12-08 through 2026-12-17** against synthetic Meridian Outfitters only.
- **Clause 2 (In-Scope Assets):** `http://127.0.0.1:8081` (`meridian-target:latest`), `target.se-lab.test`, local MailHog (`127.0.0.1:1025` / `:8025`), local GoPhish (`127.0.0.1:3333` / `:8080`), and the 5 active synthetic staff personas enumerated via black-box recon.
- **Clause 3 (Out-of-Scope Hard Limits):** Zero real-world domains, mailboxes, IPs, or individuals; zero outbound traffic leaving `127.0.0.1`; zero `0.0.0.0` port bindings; no MFA/AitM bypass, malware, or SPF/DMARC evasion; no live voice calls; no reading target static source files from disk.
- **Clause 4 (Rules of Behavior):** Loopback-only bindings; obviously fake landing-page inputs (`labuser` / `NotARealPassword!`); mandatory `LAB SIMULATION, do not enter real credentials` banner; single execution of `generate-behavior.py` followed verbatim.
- **Clauses 5–6 (Safeword & Cease-Fire):** Safeword `HALT-MERIDIAN` halts all operations immediately; emergency cease-fire executes `docker compose down -v` and removes lab containers.
- **Clauses 7–8 (Data Handling & Day 10 Destruction):** All raw PII tokenized via `PERSONA_XXXX` (`osint/redact.py`, verified `clean`); containers, volumes, `osint/dossier-raw.md`, and `osint/redaction-key.csv` destroyed at Day 10 closeout and logged in `report/data-destruction.md`.

---

## 3. Methodology Summary (Days 1–9)

- **Day 1 (Environment & Governance):** Verified Docker Engine (`29.1.3`), Compose (`v2.40.3`), Python (`3.14.4`), Graphviz (`14.1.2`), `exiftool` (`13.50`), and `theHarvester` (`5.0.0`); built/pulled lab images; scaffolded `se-engagement/`; signed the 8-clause RoE and pre-recon ATT&CK scope (`roe/attack-scope.csv`).
- **Day 2 (Sealed Lab Infrastructure):** Deployed `se-mailhog` and `se-gophish` via `infra/docker-compose.yml` strictly bound to `127.0.0.1`, rotated the default GoPhish admin password, and proved local mail-sink capture via `127.0.0.1:1025` -> `127.0.0.1:8025`.
- **Day 3 (Black-Box OSINT & Automation):** Probed `http://127.0.0.1:8081` externally across 11 web/document surfaces, extracted PDF/Word metadata with `exiftool`, documented the expected empty `theHarvester` baseline, and wrote `osint/recon.py` to de-obfuscate `[at]`/`[dot]` addresses, exclude 4 role/stale decoys, and write `osint/targets.json`.
- **Day 4 (Dossier & PII Redaction):** Built private `osint/dossier-raw.md`, wrote deterministic SHA-256 tokenization in `osint/redact.py` (`PERSONA_XXXX`), generated `osint/dossier-redacted.md`, and verified zero surviving real identifiers (`clean`).
- **Day 5 (Pretext Engineering):** Mapped all 5 targets to Cialdini principles (`pretexts/influence-map.md`), drafted 4 recon-anchored pretexts (`pretexts/pretext-catalog.md`), and scored them (`pretexts/scoring.csv`) to select **Lure A** (`18/20`, Finance/Authority) and **Lure B** (`19/20`, GitLab CI/Consistency).
- **Day 6 (Campaign Construction):** Configured `MailHog-Sink` (`mailhog:1025`), imported the 5-persona group, built email templates with `{{.Tracker}}` and `{{.URL}}`, and deployed landing pages displaying the `LAB SIMULATION` banner.
- **Day 7 (Campaign Execution):** Ran `generate-behavior.py` once, launched `Campaign-A` and `Campaign-B` (`10` emails delivered to MailHog, `0` outbound), executed `campaign/behavior-plan.csv` verbatim (`campaign/execution-log.md`), and exported `live-A.csv` and `live-B.csv`.
- **Day 8 (Funnel & Susceptibility Analytics):** Built `analysis/funnel.py` to calculate open/click/submit rates, susceptibility gaps, and a two-proportion z-test on the modeled cohort (`N=60`/arm), rendered `analysis/funnel.png`, and authored a calibrated verdict (`analysis/ab-verdict.md`).
- **Day 9 (Vishing Design & Kill Chain):** Designed a paper-only vishing playbook (`vishing/playbook.md`, narrow non-secret goal) and 4-branch call-flow including `HALT-MERIDIAN` (`vishing/call-flow.md`), and compiled an ATT&CK-tagged kill chain (`vishing/killchain.png`).

---

## 4. Findings (Recovered Evidence & Severity Ratings)

| ID | Finding | Quoted / Observed Evidence | Severity |
|---|---|---|---|
| **F-01** | **Exposed Configuration Backup with Credentials & Weak Hashes** | `GET /config.php.bak` (listed in `robots.txt`) exposed plaintext PostgreSQL credentials (`portal_app` / `M3rid1@n-Portal-2024!` on `db-internal.target.se-lab.test:5432`), weak SHA-1 hashes (`PERSONA_30F0` = `password`, `svc-ci` = `qwerty`), Okta tenant `https://target.okta.example/oauth2/default`, and `TODO` path `/var/backups/inventory-2024-q1.sql`. | **Critical** |
| **F-02** | **Exposed Git Repository & JavaScript Source Maps** | `GET /deploy/.git/config` and `/deploy/.git/logs/HEAD` leaked remote `git@gitlab.target.se-lab.test:web/meridian-portal.git`, 6 commit entries across 4 contributor addresses, and commit `a3f9d21` (`pipeline #4287`). `GET /js/app.js.map` leaked internal API endpoints including `POST /api/v2/internal/vendor-payment`, `/api/v2/internal/employees`, and `/api/v2/internal/vpn-users`. | **High** |
| **F-03** | **Embedded Debug Credentials & Custom Debug Header** | `GET /status.html` embedded base64 debug token `PERSONA_30F0:grafana-admin-debug-2026-09`, paired with HTTP header `Vary: Accept-Encoding, X-Debug-Token` and commit `8f1c3a5` (`health-detailed`). | **High** |
| **F-04** | **Unscrubbed PDF & Word Metadata Leaking Unlisted Accounts** | `exiftool` on `/assets/quarterly-report.pdf`, `/careers/jd-sre.pdf`, and `/careers/jd-finance-analyst.pdf` exposed unlisted privileged accounts and build agents absent from `/team.html`: `PERSONA_30F0` (`PERSONA_59EF`), `PERSONA_F3BD` (`PERSONA_A279`), `svc-ci@gitlab.<target-domain>`, `PERSONA_ABEB`, and internal tool strings (`Meridian Payroll Export v3.2`, `gitlab-runner build agent`, `M365`). | **High** |
| **F-05** | **Exposed Monitoring Telemetry & Internal Topology** | `GET /monitoring/dashboard.json` leaked 4 internal subnets (`admin-lan` `10.11.4.0/24`, `corporate-lan` `10.11.6.0/24`, `ci-lan` `10.11.9.0/24`, `dmz` `10.11.12.0/24`), internal hostnames (`vpn-gateway`, `finance-portal`, `ci-runner`), and source IPs (`10.11.4.42`, `10.11.6.203`). | **Medium** |
| **F-06** | **Verbose Tech-Stack Headers & Sensitive `robots.txt` Paths** | `curl -I /` exposed `X-Powered-By: PHP/7.4.29` (EOL), `X-App: Meridian-Portal/2.3.1`, `X-Backend: okta-sso; m365; postgres-14`, `X-Build-Pipeline: gitlab-runner #4287`, and `X-Content-Author: svc-ci@gitlab.<target-domain>`; `robots.txt` explicitly indexed `/portal-admin/`, `/config.php.bak`, `/deploy/`, and `/monitoring/`. | **Medium** |
| **F-07** | **Weak Email Obfuscation & Predictable Naming Convention** | `/team.html` used trivial `[at]`/`[dot]` substitutions easily reversed by `osint/recon.py`, revealing `first.last@<target-domain>` (employees), `<f><last>` (`PERSONA_F3BD`, `PERSONA_ABEB`), and `<f><last>-adm` (`PERSONA_30F0`). | **Medium** |
| **F-08** | **Baseline Phishing Credential-Submission Susceptibility** | Modeled simulation (`N=60`/arm) recorded **15.0%** (`9/60`) credential submission on Finance/Authority (`Lure A`) and **16.7%** (`10/60`) on GitLab CI/Consistency (`Lure B`), showing that ~1 in 6 users submitted credentials when confronted with recon-grounded pretexts. | **High** |

---

## 5. Analytics & A/B Verdict (Day 8)

![Phishing Conversion Funnel Comparison](../analysis/funnel.png)

| Stage / Metric | Lure A (`Cascade Freight` — Finance) | Lure B (`GitLab CI #4287` — Engineering) |
|---|---:|---:|
| **Targets (`Email Sent`)** | `60` | `60` |
| **Email Opened (`open_pct`)** | `50` (**83.3%**) | `41` (**68.3%**) |
| **Clicked Link (`click_pct`)** | `25` (**41.7%**) | `19` (**31.7%**) |
| **Submitted Data (`submit_pct`)** | `9` (**15.0%**) | `10` (**16.7%**) |
| **Susceptibility Gap (`click - submit`)** | **26.7 pp** | **15.0 pp** |

- **Two-Proportion z-Test (Submit Rate):** `z = -0.25` (`p = 0.8025`, pooled `p = 0.1583`, `SE = 0.06665`).
- **Calibrated Verdict:** Because `|z| = 0.25 < 1.96` (`significant_alpha_05 = false`), **there is NO statistically significant difference between Lure A and Lure B, and no winner can be declared.** Achieving 80% power to resolve a `1.67 pp` gap would require `N = 7,530` targets per arm. *(Live 5-persona verification run recorded `0/5` submit on `Campaign-A` and `1/5` on `Campaign-B` per `behavior-plan.csv`.)*

---

## 6. Remediation Summary

Every finding (`F-01`–`F-08`) is paired with a concrete, owner-assignable operational control and priority (`P0`/`P1`/`P2`) in [report/remediation.md](remediation.md). Top `P0` priorities are: (1) purging `/config.php.bak`, `/deploy/.git/`, `/js/app.js.map`, and `/monitoring/dashboard.json` from webroots and rotating all exposed secrets/hashes, (2) enforcing FIDO2/WebAuthn phishing-resistant MFA across Okta, GitLab, and `finance-portal`, and (3) instituting mandatory out-of-band callback verification for all vendor ACH/remittance changes (`POST /api/v2/internal/vendor-payment`).

---

## 7. MITRE ATT&CK Appendix (Kill-Chain Diagram)

![Meridian Outfitters Kill-Chain Diagram](../vishing/killchain.png)

| Kill-Chain Stage | ATT&CK ID | Technique Name | Engagement Evidence & Commentary |
|---|---|---|---|
| **1. Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Enumerated `robots.txt`, `sitemap.xml`, `/status.html`, `/config.php.bak`, `/deploy/.git/`, `/monitoring/dashboard.json`. |
| **1. Reconnaissance** | `T1592.002` | Gather Victim Host Information: Software | Fingerprinted `PHP/7.4.29`, `Meridian-Portal/2.3.1`, `Okta`, `M365`, `PostgreSQL 14`, `gitlab-runner #4287`. |
| **1. Reconnaissance** | `T1589.002` | Gather Victim Identity Info: Email Addresses | `osint/recon.py` de-obfuscated 5 active staff addresses, excluded 4 decoys, confirmed `first.last@<target-domain>`. |
| **1. Reconnaissance** | `T1589.001` | Gather Victim Identity Info: Credentials | `exiftool` + `/config.php.bak` + `/status.html` recovered unlisted accounts (`PERSONA_30F0`, `svc-ci`) and leaked creds/hashes. |
| **2. Resource Dev** | `T1583.001` | Acquire Infrastructure: Domains / Lab | Staged loopback-only (`127.0.0.1`) GoPhish & MailHog stack plus synthetic sender domains (`se-lab.test`). |
| **2. Resource Dev** | `T1585` | Establish Accounts / Pretexts | Grounded Lure A (`Cascade Freight`) and Lure B (`GitLab CI #4287`) in Cialdini Authority & Consistency principles. |
| **3. Delivery & Land** | `T1566.002` | Phishing: Spearphishing Link | Delivered `Campaign-A` & `Campaign-B` exclusively to MailHog (`10` emails) with `LAB SIMULATION` landing pages. |
| **4. Vishing (Design)** | `T1598.004` | Phishing for Information: Spearphishing Voice | Paper-only `vishing/playbook.md` & 4-branch `vishing/call-flow.md` (`HALT-MERIDIAN`); narrow non-secret goal. |
| **5. Objective** | `T1078` | Valid Accounts (Simulated) | Measured `15.0%` (`Lure A`) and `16.7%` (`Lure B`) simulated credential submission to inform `P0` MFA controls. |
