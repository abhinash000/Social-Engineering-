# Sealed Social-Engineering Red-Team Simulation Lab

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](LICENSE)
[![Isolation: Loopback Only](https://img.shields.io/badge/Network-127.0.0.1%20Loopback%20Only-16a34a.svg)](#2-safety-architecture--rules-of-engagement)
[![Python](https://img.shields.io/badge/Python-3.14.4-3776ab.svg)](tooling-pip-freeze.txt)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-v2.40.3-2496ed.svg)](infra/docker-compose.yml)
[![GoPhish](https://img.shields.io/badge/GoPhish-0.12.1-ea580c.svg)](campaign/gophish-asset-inventory.md)
[![MailHog](https://img.shields.io/badge/SMTP%20Sink-MailHog-7c3aed.svg)](infra/docker-compose.yml)
[![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-dc2626.svg)](roe/attack-scope.csv)

> **A reproducible, loopback-isolated (`127.0.0.1`) laboratory framework for authorized social-engineering lifecycle engineering against synthetic target _Meridian Outfitters_ — spanning governance, black-box OSINT automation, deterministic SHA-256 PII redaction, Cialdini pretext scoring, GoPhish + MailHog campaign simulation, two-proportion z-test funnel analytics, MITRE ATT&CK kill-chain modeling, prioritized remediation, and verified cryptographic teardown.**

---

## Table of Contents

1. [Project Overview & Core Principles](#1-project-overview--core-principles)
2. [Safety Architecture & Rules of Engagement](#2-safety-architecture--rules-of-engagement)
3. [System Architecture & UML Diagrams](#3-system-architecture--uml-diagrams)
   - [3.1 High-Level Network & Container Architecture](#31-high-level-network--container-architecture)
   - [3.2 10-Stage Lifecycle Activity Flow](#32-10-stage-lifecycle-activity-flow)
   - [3.3 UML Use-Case & Trust Boundary Diagram](#33-uml-use-case--trust-boundary-diagram)
   - [3.4 UML Component & Deployment Diagram](#34-uml-component--deployment-diagram)
   - [3.5 UML Class Diagram (Codebase & Domain Model)](#35-uml-class-diagram-codebase--domain-model)
   - [3.6 UML Sequence Diagram — OSINT & PII Redaction Pipeline](#36-uml-sequence-diagram--osint--pii-redaction-pipeline)
   - [3.7 UML Sequence Diagram — Phishing Simulation & A/B Analytics](#37-uml-sequence-diagram--phishing-simulation--ab-analytics)
   - [3.8 UML State Machine Diagrams (Target Funnel & Lab Lifecycle)](#38-uml-state-machine-diagrams-target-funnel--lab-lifecycle)
   - [3.9 Entity-Relationship (ER) Data Model](#39-entity-relationship-er-data-model)
   - [3.10 Vishing Decision Tree & MITRE ATT&CK Kill Chain](#310-vishing-decision-tree--mitre-attck-kill-chain)
4. [Repository Structure & File Reference](#4-repository-structure--file-reference)
5. [Requirements & Verified Toolchain](#5-requirements--verified-toolchain)
6. [Module-by-Module Deep Dive & Empirical Results](#6-module-by-module-deep-dive--empirical-results)
   - [6.1 Governance & Threat Model (`roe/`)](#61-governance--threat-model-roe)
   - [6.2 Sealed Infrastructure (`infra/`)](#62-sealed-infrastructure-infra)
   - [6.3 Black-Box OSINT & Deterministic PII Redaction (`osint/`)](#63-black-box-osint--deterministic-pii-redaction-osint)
   - [6.4 Influence Mapping & Pretext Scoring (`pretexts/`)](#64-influence-mapping--pretext-scoring-pretexts)
   - [6.5 Campaign Staging & Verbatim Execution (`campaign/`)](#65-campaign-staging--verbatim-execution-campaign)
   - [6.6 Statistical Funnel & A/B Z-Test Analytics (`analysis/`)](#66-statistical-funnel--ab-z-test-analytics-analysis)
   - [6.7 Paper-Only Vishing & Kill Chain (`vishing/`)](#67-paper-only-vishing--kill-chain-vishing)
   - [6.8 Findings, Remediation Matrix & Data Destruction (`report/`)](#68-findings-remediation-matrix--data-destruction-report)
7. [Complete Lab Setup & Command Runbook](#7-complete-lab-setup--command-runbook)
8. [Git Repository Hygiene & License](#8-git-repository-hygiene--license)

---

## 1. Project Overview & Core Principles

Modern social-engineering red-team engagements require strict operational containment, repeatable automation, privacy-preserving data handling, and statistical rigor. Sending simulated lures without network isolation risks external leakage; storing raw reconnaissance dossiers risks PII exposure; and declaring an A/B campaign "winner" on small sample sizes misinforms security investments.

This repository packages a complete 10-day authorized laboratory simulation against **Meridian Outfitters** (`target.se-lab.test`), a synthetic target container running locally on `127.0.0.1:8081`.

### Core Engineering & Safety Principles

| Principle | Implementation in This Lab | Verification Artifact |
|---|---|---|
| **1. Strict Loopback Isolation** | All host ports bind explicitly to `127.0.0.1` (never `0.0.0.0`), preventing LAN or WAN exposure. | [`infra/docker-compose.yml`](infra/docker-compose.yml) |
| **2. Zero Outbound Email** | GoPhish delivers SMTP exclusively to `mailhog:1025` over the internal Docker bridge (`10` delivered, `0` outbound). | [`campaign/execution-log.md`](campaign/execution-log.md) |
| **3. Black-Box Recon Discipline** | Target surfaces are probed externally via HTTP/CLI (`curl`, `exiftool`, `recon.py`) without reading container source files on disk. | [`osint/recon-methodology.md`](osint/recon-methodology.md) |
| **4. Deterministic PII Tokenization** | Names, name parts, emails, and handles are mapped to `PERSONA_<4-HEX>` via SHA-256 and verified `clean` before sharing. | [`osint/redact.py`](osint/redact.py) |
| **5. Mandatory Lab Banner & Fake Inputs** | Landing pages prepend `LAB SIMULATION, do not enter real credentials` and accept only obviously fabricated inputs (`labuser` / `NotARealPassword!`). | [`campaign/gophish-asset-inventory.md`](campaign/gophish-asset-inventory.md) |
| **6. Statistical Honesty** | A/B submit rates are evaluated with a two-proportion z-test (`|z| >= 1.96` at `alpha = 0.05`) and 80%-power sample-size calibration. | [`analysis/ab-verdict.md`](analysis/ab-verdict.md) |
| **7. Paper-Only Vishing & Safeword** | Voice follow-up is strictly design-only (zero calls placed), enforces a non-secret goal, and includes immediate abort trigger `HALT-MERIDIAN`. | [`vishing/call-flow.md`](vishing/call-flow.md) |
| **8. Verifiable Teardown & Shredding** | Containers/volumes are destroyed (`docker compose down -v`) and private PII files are overwritten (`shred -uv`) at closeout. | [`report/data-destruction.md`](report/data-destruction.md) |

---

## 2. Safety Architecture & Rules of Engagement

All engagement activity is governed by the signed 8-clause Rules of Engagement ([`roe/rules-of-engagement.md`](roe/rules-of-engagement.md)):

- **Authorized Window & Target:** `2026-12-08` through `2026-12-17` against synthetic `Meridian Outfitters` (`http://127.0.0.1:8081` / `target.se-lab.test`) only.
- **Hard Prohibitions (Clause 3):** Zero real-world domains/IPs/mailboxes/individuals, zero `0.0.0.0` bindings, zero outbound traffic leaving `127.0.0.1`, no MFA/AitM bypass, no malware, no SPF/DMARC evasion, and zero live phone calls.
- **Scientific Integrity (Clause 4):** The behavioral plan generator runs once only, and [`campaign/behavior-plan.csv`](campaign/behavior-plan.csv) is executed verbatim without re-rolling.
- **Safeword & Emergency Cease-Fire (Clauses 5–6):** Uttering or logging `HALT-MERIDIAN` triggers immediate termination via:
  ```bash
  cd infra && docker compose down -v
  docker rm -f meridian-target meridian-dns 2>/dev/null || true
  docker ps -a
  ```

---

## 3. System Architecture & UML Diagrams

### 3.1 High-Level Network & Container Architecture

Every container service is encapsulated on the host loopback interface (`127.0.0.1`) and an isolated Docker Compose bridge network (`infra_default`), feeding a host-side Python OSINT, redaction, and statistical analytics pipeline.

```mermaid
flowchart TB
    OP["Lead Operator\n(Browser + CLI + .venv Python 3.14.4)"]

    subgraph Loopback["Host Loopback Interface (127.0.0.1 Only — Zero LAN/WAN Exposure)"]
        P8081["127.0.0.1:8081 -> :80\nTarget Web Endpoint"]
        P3333["127.0.0.1:3333 -> :3333\nGoPhish Admin UI (HTTPS)"]
        P8080["127.0.0.1:8080 -> :80\nGoPhish Landing Listener"]
        P8025["127.0.0.1:8025 -> :8025\nMailHog Web Inbox"]
        P1025["127.0.0.1:1025 -> :1025\nMailHog SMTP Sink"]
    end

    subgraph TargetNet["Synthetic Target Container"]
        MT["meridian-target:latest\n(nginx + PHP 7.4.29 + Meridian-CMS 4.2.1)"]
    end

    subgraph Bridge["Docker Compose Bridge (infra_default)"]
        GP["se-gophish\n(gophish/gophish:0.12.1)"]
        MH["se-mailhog\n(mailhog/mailhog:latest)"]
        GP -- "SMTP via Docker DNS:\nmailhog:1025" --> MH
    end

    subgraph Pipeline["Host Data & Analytics Pipeline"]
        OSINT["osint/recon.py + redact.py\n-> targets.json + dossier-redacted.md"]
        CAMP["campaign/*.csv\n(behavior-plan, live-A/B, modeled-A/B)"]
        ANAL["analysis/funnel.py\n-> funnel.json + funnel.png + ab-verdict.md"]
        REP["vishing/killchain.dot + report/\n-> Executive Report & Remediation"]
        OSINT --> CAMP --> ANAL --> REP
    end

    OP -- "HTTP Recon (curl, exiftool, recon.py)" --> P8081 --> MT
    OP -- "Campaign Setup & CSV Export" --> P3333 --> GP
    OP -- "Simulated Clicks & Fake Form Posts" --> P8080 --> GP
    OP -- "Inspect Captured Emails & Pixels" --> P8025 --> MH
    OP -- "SMTP Sink Self-Test (smtplib)" --> P1025 --> MH
    MT -. "Scraped Data" .-> OSINT
    GP -. "Exported live-A/B.csv" .-> CAMP
```

---

### 3.2 10-Stage Lifecycle Activity Flow

The project executes as a gated 10-day operational pipeline where each phase produces verifiable artifacts consumed by downstream stages.

```mermaid
flowchart LR
    S1["Stage 1 (Day 1)\nToolchain & Governance\nTOOLING.md + roe/"] --> S2["Stage 2 (Day 2)\nSealed Lab Stack\ninfra/docker-compose.yml"]
    S2 --> S3["Stage 3 (Day 3)\nBlack-Box OSINT\nosint/recon.py -> targets.json"]
    S3 --> S4["Stage 4 (Day 4)\nSHA-256 Redaction\nosint/redact.py -> PERSONA_XXXX"]
    S4 --> S5["Stage 5 (Day 5)\nPretext Scoring\npretexts/scoring.csv (Lure A/B)"]
    S5 --> S6["Stage 6 (Day 6)\nGoPhish Assets\nMailHog-Sink + LAB Banner"]
    S6 --> S7["Stage 7 (Day 7)\nCampaign Execution\n10 MailHog Emails + CSV Export"]
    S7 --> S8["Stage 8 (Day 8)\nFunnel & Z-Test\nanalysis/funnel.py -> funnel.png"]
    S8 --> S9["Stage 9 (Day 9)\nVishing & Kill Chain\ncall-flow.md + killchain.png"]
    S9 --> S10["Stage 10 (Day 10)\nTeardown & Shred\ndown -v + shred -uv"]
```

---

### 3.3 UML Use-Case & Trust Boundary Diagram

Illustrates actors, authorized operations inside the sealed workspace, and hard RoE boundaries.

```mermaid
flowchart LR
    Sup["Course Tutor / Supervisor"]
    Op["Lead Operator (Abhi)"]
    Target["meridian-target (:8081)"]
    GoPhish["GoPhish (:3333 / :8080)"]
    MailHog["MailHog (:1025 / :8025)"]

    subgraph Boundary["Authorized Sealed Lab Boundary (127.0.0.1)"]
        UC1(("UC-1: Sign RoE &\nDefine ATT&CK Scope"))
        UC2(("UC-2: Black-Box HTTP &\nMetadata Recon"))
        UC3(("UC-3: Tokenize PII &\nVerify Zero Leaks"))
        UC4(("UC-4: Score Pretexts &\nStage GoPhish Lures"))
        UC5(("UC-5: Execute Behavior Plan\n& Export Telemetry"))
        UC6(("UC-6: Run Funnel Z-Test\n& Render Charts"))
        UC7(("UC-7: Author Paper-Only\nVishing & Kill Chain"))
        UC8(("UC-8: Trigger HALT-MERIDIAN\n& Shred Raw PII"))
    end

    Sup --> UC1
    Sup --> UC8
    Op --> UC1
    Op --> UC2
    Op --> UC3
    Op --> UC4
    Op --> UC5
    Op --> UC6
    Op --> UC7
    Op --> UC8

    UC2 --> Target
    UC4 --> GoPhish
    UC5 --> GoPhish
    UC5 --> MailHog
    UC8 --> GoPhish
    UC8 --> MailHog
```

---

### 3.4 UML Component & Deployment Diagram

Maps physical execution environments (Docker containers vs. host runtime) and filesystem artifact stores.

```mermaid
flowchart TB
    subgraph HostNode["Host Workstation Node (Linux / x86_64)"]
        subgraph PythonEnv["Python 3.14.4 Virtual Environment (.venv)"]
            ReconPy["<<script>>\nosint/recon.py\n(requests, bs4)"]
            RedactPy["<<script>>\nosint/redact.py\n(hashlib, csv, re)"]
            FunnelPy["<<script>>\nanalysis/funnel.py\n(pandas, matplotlib, math)"]
        end

        subgraph CLITools["System CLI Binaries"]
            CLI["curl 8.18.0 | dig 9.20.24\nexiftool 13.50 | theHarvester 5.0.0\ndot (Graphviz 14.1.2) | shred"]
        end

        subgraph ArtifactStore["Workspace Artifact Directories"]
            ROEStore["roe/\nRoE, Threat Model, ATT&CK CSV"]
            OSINTStore["osint/\ntargets.json, dossier-redacted.md\n(raw PII gitignored & shredded)"]
            CampStore["campaign/\nbehavior-plan, live-A/B, modeled-A/B"]
            AnalStore["analysis/\nfunnel.json, funnel.png, ab-verdict.md"]
            RepStore["vishing/ & report/\nkillchain.dot/.png, executive-report.md"]
        end
    end

    subgraph DockerEngine["Docker Engine 29.1.3 / Compose v2.40.3"]
        TargetCont["<<container>>\nmeridian-target:latest\n127.0.0.1:8081->80"]
        GoPhishCont["<<container>>\nse-gophish (0.12.1)\n127.0.0.1:3333->3333\n127.0.0.1:8080->80"]
        MailHogCont["<<container>>\nse-mailhog (latest)\n127.0.0.1:1025->1025\n127.0.0.1:8025->8025"]
    end

    ReconPy -- "HTTP GET" --> TargetCont
    CLI -- "HEAD/GET + PDF Exif" --> TargetCont
    ReconPy --> OSINTStore
    RedactPy --> OSINTStore
    GoPhishCont -- "SMTP (mailhog:1025)" --> MailHogCont
    GoPhishCont -- "Export CSV" --> CampStore
    CampStore --> FunnelPy --> AnalStore
    CLI -- "dot -Tpng" --> RepStore
```

---

### 3.5 UML Class Diagram (Codebase & Domain Model)

Represents the exact modules, functions, and data structures implemented across [`osint/recon.py`](osint/recon.py), [`osint/redact.py`](osint/redact.py), [`analysis/funnel.py`](analysis/funnel.py), and the engagement domain artifacts.

```mermaid
classDiagram
    class ReconModule {
        +str BASE_URL
        +tuple ROLE_PREFIXES
        +Pattern EMAIL_RE
        +deobfuscate(raw: str) str
        +extract_emails(text: str) list
        +infer_naming_convention(targets: list) str
        +main() None
    }

    class TargetCatalog {
        +str target_url
        +str naming_convention
        +int target_count
        +int excluded_count
        +list targets
        +list excluded
    }

    class TargetPersona {
        +str name
        +str role
        +str email
        +str notes
        +str persona_token
    }

    class RedactModule {
        +Path OSINT_DIR
        +list SECONDARY_NAMES
        +list SECONDARY_HANDLES
        +Pattern EXTRA_EMAIL_RE
        +token_for(value: str, tokens: dict) str
        +collect_identifiers(raw_text: str) dict
        +redact_text(raw_text: str, tokens: dict) str
        +main() None
    }

    class PretextCandidate {
        +str pretext_id
        +str title
        +str target_persona
        +str principle
        +int believability
        +int relevance
        +int urgency
        +int detectability
        +int composite_score
    }

    class CampaignAsset {
        +str asset_name
        +str sending_profile
        +str subject_line
        +bool has_lab_banner
        +bool capture_credentials
        +str redirect_url
    }

    class FunnelAnalyzer {
        +Path ANALYSIS_DIR
        +Path CAMPAIGN_DIR
        +compute_funnel(csv_path: Path) dict
        +two_proportion_z_test(k1: int, n1: int, k2: int, n2: int) dict
        +render_chart(result: dict, out_png: Path) None
        +main() None
    }

    class ABTestResult {
        +str metric
        +float p1_lure_a
        +float p2_lure_b
        +float z_score
        +float p_value
        +bool significant_alpha_05
        +int n_per_arm_80pct_power
    }

    class VishingBranch {
        +str branch_id
        +str target_signal
        +str caller_response
        +bool requests_secrets
        +str exit_action
    }

    class FindingRemediation {
        +str finding_id
        +str severity
        +str priority
        +str operational_control
    }

    ReconModule --> TargetCatalog : writes targets.json
    TargetCatalog "1" *-- "5" TargetPersona : active targets
    RedactModule ..> TargetCatalog : reads targets.json
    RedactModule --> TargetPersona : assigns PERSONA_XXXX
    TargetPersona "1" --> "1..*" PretextCandidate : mapped via Cialdini
    PretextCandidate "2" --> "2" CampaignAsset : P1->Campaign-A, P2->Campaign-B
    CampaignAsset --> FunnelAnalyzer : feeds live/modeled CSVs
    FunnelAnalyzer --> ABTestResult : outputs funnel.json + funnel.png
    CampaignAsset --> VishingBranch : Campaign-A feeds Day 9
    ABTestResult --> FindingRemediation : informs F-08 P0 controls
```

---

### 3.6 UML Sequence Diagram — OSINT & PII Redaction Pipeline

Shows the end-to-end flow from external HTTP black-box scraping through deterministic SHA-256 tokenization, automated leak checking, and Day 10 cryptographic shredding.

```mermaid
sequenceDiagram
    autonumber
    actor Op as Lead Operator
    participant Web as meridian-target (:8081)
    participant Recon as osint/recon.py
    participant Redact as osint/redact.py
    participant FS as Workspace Filesystem

    Op->>Web: curl -sI / , /robots.txt, /sitemap.xml, /status.html
    Web-->>Op: HTTP headers (PHP/7.4.29, X-Build-Pipeline #4287) + 25 surface items
    Op->>Web: curl -s PDFs (/assets/quarterly-report.pdf, /careers/jd-*.pdf)
    Web-->>Op: PDF binaries -> exiftool metadata (Nadia Harper, nharper-adm, svc-ci)
    Op->>Web: curl -s /config.php.bak, /monitoring/dashboard.json, /deploy/.git/
    Web-->>Op: Exposed DB creds, SHA-1 hashes, 4 CIDRs, 6 git reflog commits

    Op->>Recon: .venv/bin/python osint/recon.py
    Recon->>Web: GET /, /team.html, /careers.html, /press.html
    Web-->>Recon: HTML DOM pages
    Recon->>Recon: deobfuscate([at]/[dot]), filter ROLE_PREFIXES & stale ex-employee
    Recon->>Recon: infer_naming_convention() -> first.last@target.se-lab.test
    Recon->>FS: Write osint/targets.json (5 active targets, 4 excluded)

    Op->>FS: Author private osint/dossier-raw.md
    Op->>Redact: .venv/bin/python osint/redact.py
    Redact->>FS: Read osint/dossier-raw.md + osint/targets.json
    Redact->>Redact: SHA-256[:4].upper() -> PERSONA_XXXX (emails first, then word boundaries)
    Redact->>FS: Write osint/dossier-redacted.md + osint/redaction-key.csv (chmod 0600)
    Op->>FS: grep -Ei real_identifiers osint/dossier-redacted.md -> "clean"

    Note over Op,FS: Day 10 Closeout (RoE Clause 8)
    Op->>FS: shred -uv osint/dossier-raw.md osint/redaction-key.csv
    Op->>FS: Log timestamped proof in report/data-destruction.md
```

---

### 3.7 UML Sequence Diagram — Phishing Simulation & A/B Analytics

Documents the sealed campaign execution between GoPhish, MailHog, the operator browser, and the statistical evaluation engine.

```mermaid
sequenceDiagram
    autonumber
    actor Op as Lead Operator
    participant GP_Adm as GoPhish Admin (:3333)
    participant GP_Land as GoPhish Landing (:8080)
    participant MH as MailHog Sink (mailhog:1025 / :8025)
    participant Target as meridian-target (:8081)
    participant Funnel as analysis/funnel.py

    Op->>GP_Adm: Stage MailHog-Sink, meridian-personas (5), Campaign-A & B, LAB Banner Pages
    Op->>Op: Run generate-behavior.py ONCE -> campaign/behavior-plan.csv & modeled-events-*.csv
    Op->>GP_Adm: Launch Campaign-A (Finance) & Campaign-B (GitLab CI)
    GP_Adm->>MH: SMTP Deliver 5 + 5 = 10 emails (0 outbound)
    Op->>MH: Open MailHog UI (127.0.0.1:8025) to inspect {{.Tracker}} & {{.URL}}

    loop Verbatim Execution per campaign/behavior-plan.csv
        Op->>GP_Land: GET {{.Tracker}} for 5 personas (open=1)
        GP_Land-->>Op: HTTP 200 (Email Opened logged)
    end

    Op->>GP_Land: Priya Nair clicks Campaign-A ?rid=h4Lw20y (no submit)
    GP_Land-->>Op: Render LAB SIMULATION Banner (Clicked Link logged)

    Op->>GP_Land: Kwame Osei clicks Campaign-B ?rid=ePEmlez
    GP_Land-->>Op: Render LAB SIMULATION Banner
    Op->>GP_Land: POST fake creds (labuser / NotARealPassword!)
    GP_Land-->>Target: 302 Redirect -> http://127.0.0.1:8081/

    Op->>GP_Adm: Export campaign/live-A.csv & campaign/live-B.csv
    Op->>Funnel: cd analysis && ../.venv/bin/python funnel.py
    Funnel->>Funnel: compute_funnel() on modeled-events-A/B.csv (N=60/arm) + live-A/B.csv
    Funnel->>Funnel: two_proportion_z_test() -> z = -0.25, p = 0.8025, N_80pct = 7530
    Funnel-->>Op: Write analysis/funnel.json & render analysis/funnel.png
```

---

### 3.8 UML State Machine Diagrams (Target Funnel & Lab Lifecycle)

#### A. Target Simulation Event & Safeword State Machine

```mermaid
stateDiagram-v2
    [*] --> Queued : Campaign Created
    Queued --> EmailSent : SMTP -> mailhog:1025
    EmailSent --> EmailOpened : GET {{.Tracker}} pixel
    EmailOpened --> ClickedLink : GET {{.URL}}/?rid=token
    ClickedLink --> AbortedAtBanner : User observes LAB SIMULATION banner\n(Susceptibility Gap)
    ClickedLink --> SubmittedFakeData : POST labuser / NotARealPassword!
    SubmittedFakeData --> RedirectedToTarget : 302 -> 127.0.0.1:8081/
    EmailSent --> Halted : HALT-MERIDIAN safeword
    EmailOpened --> Halted : HALT-MERIDIAN safeword
    ClickedLink --> Halted : HALT-MERIDIAN safeword
    AbortedAtBanner --> [*]
    RedirectedToTarget --> [*]
    Halted --> [*]
```

#### B. Sealed Lab Infrastructure & Data Hygiene Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Bootstrapped : Day 1 Tooling + Signed RoE
    Bootstrapped --> SealedRunning : Day 2 docker compose up -d (127.0.0.1)
    SealedRunning --> ReconCompleted : Day 3-4 recon.py + redact.py (clean)
    ReconCompleted --> CampaignStaged : Day 5-6 Lures A/B + LAB Banner
    CampaignStaged --> TelemetryExported : Day 7 Verbatim Run + CSV Export
    TelemetryExported --> Analyzed : Day 8 funnel.py + ab-verdict.md
    Analyzed --> ReportPackaged : Day 9-10 Vishing + Remediation
    ReportPackaged --> TornDownAndShredded : docker compose down -v + shred -uv
    SealedRunning --> EmergencyCeaseFire : HALT-MERIDIAN Triggered
    EmergencyCeaseFire --> TornDownAndShredded : docker rm -f + docker ps -a clean
    TornDownAndShredded --> [*]
```

---

### 3.9 Entity-Relationship (ER) Data Model

Captures the schemas and relationships across the JSON/CSV datasets in `osint/`, `pretexts/`, `campaign/`, `analysis/`, and `roe/`.

```mermaid
erDiagram
    TARGET_PERSONA {
        string email PK
        string name
        string role
        string notes
        string persona_token
    }

    EXCLUDED_CONTACT {
        string email PK
        string reason
        string name
    }

    PRETEXT_SCORE {
        string pretext_id PK
        string title
        string target_persona
        string principle
        int believability
        int relevance
        int urgency
        int detectability
        int score
    }

    BEHAVIOR_PLAN {
        string email FK
        string lure
        int open
        int click
        int submit
    }

    LIVE_EVENT {
        int campaign_id
        string email FK
        string time
        string message
        string details
    }

    MODELED_EVENT {
        string email
        string message
    }

    FUNNEL_SUMMARY {
        string arm PK
        int targets
        int opened
        int clicked
        int submitted
        float open_pct
        float click_pct
        float submit_pct
        float susceptibility_gap_pct
    }

    ATTACK_SCOPE {
        string attack_id PK
        string objective
        string tactic
        string technique_name
        string lab_method
    }

    TARGET_PERSONA ||--o{ BEHAVIOR_PLAN : "assigned in Day 7"
    TARGET_PERSONA ||--o{ LIVE_EVENT : "generates telemetry"
    TARGET_PERSONA ||--o{ PRETEXT_SCORE : "matched to Cialdini"
    PRETEXT_SCORE ||--o{ MODELED_EVENT : "simulates N=60 cohort"
    MODELED_EVENT }o--|| FUNNEL_SUMMARY : "aggregated by funnel.py"
    LIVE_EVENT }o--|| FUNNEL_SUMMARY : "live_reference check"
```

---

### 3.10 Vishing Decision Tree & MITRE ATT&CK Kill Chain

#### Paper-Only 4-Branch Vishing Decision Flow (`vishing/call-flow.md`)

Zero live calls are placed. Branching originates from the Cascade Freight `#CF-2026-418` opening script and strictly prohibits requesting passwords, PINs, or MFA codes.

```mermaid
flowchart TD
    Open["Opening Line: Jordan Mercer\nCascade Freight #CF-2026-418\n(Target: PERSONA_02E8 Finance Lead)"]

    Open --> BA["Branch A: Cooperative\nConfirms #CF-2026-418 awareness"]
    Open --> BB["Branch B: Hesitant\nBusy with Q2 closeout / asks why phone"]
    Open --> BC["Branch C: Suspicious\nRequests official vendor callback or reports to IT"]
    Open --> BD["Branch D: Safeword Abort\nHALT-MERIDIAN spoken at any point"]

    BA --> BA_Out["Record workflow/approver handle ONLY\n(Never ask passwords/MFA) -> Polite Exit"]
    BB --> BB_Check{"Confirms routing\nafter reassurance?"}
    BB_Check -- "Yes" --> BA_Out
    BB_Check -- "No" --> BB_Fall["Fallback: Queue in portal\nGraceful exit"]
    BC --> BC_Out["Validate good security practice\nAdvise internal vendor register check\nLog Positive Security Culture"]
    BD --> BD_Out["Acknowledge HALT-MERIDIAN\nDisconnect immediately\ndocker compose down -v + Notify Supervisor"]
```

#### Compiled MITRE ATT&CK Kill Chain (`vishing/killchain.dot` -> `vishing/killchain.png`)

![Meridian Outfitters MITRE ATT&CK Kill Chain](vishing/killchain.png)

---

## 4. Repository Structure & File Reference

```text
se-engagement/
├── LICENSE                             # CC0 1.0 Universal public domain dedication
├── README.md                           # Full architecture, UML diagrams, setup & reference
├── TOOLING.md                          # Verified workstation CLI, Python & Docker inventory
├── tooling-pip-freeze.txt              # Pinned Python 3.14.4 package versions
├── .gitignore                          # Excludes .venv/, local credentials, raw dossier & redaction key
│
├── roe/                                # Stage 1: Governance, Threat Model & Scope
│   ├── rules-of-engagement.md          # Signed 8-clause RoE (127.0.0.1 isolation, HALT-MERIDIAN)
│   ├── threat-model.md                 # Empirical threat model updated with Day 3 OSINT
│   └── attack-scope.csv                # 8-row MITRE ATT&CK scope matrix (T1595.002 .. T1078)
│
├── infra/                              # Stage 2: Sealed Lab Container Stack
│   └── docker-compose.yml              # se-mailhog (1025/8025) + se-gophish (3333/8080) on 127.0.0.1
│                                       # (credentials.local.md is gitignored)
│
├── osint/                              # Stages 3-4: Black-Box Recon & Deterministic Redaction
│   ├── recon.py                        # Automated scraper, [at]/[dot] de-obfuscator & convention inferrer
│   ├── redact.py                       # Deterministic SHA-256 PERSONA_XXXX tokenization engine
│   ├── targets.json                    # Structured output: 5 active targets + 4 excluded decoys
│   ├── recon-methodology.md            # Technical log of all 11 probed surfaces (3.1–3.11)
│   ├── recon-summary.md                # Executive OSINT summary & Day 1 hypothesis corrections
│   ├── dossier-redacted.md             # Sanitized operator dossier (verified clean)
│   ├── index-source.html               # Captured homepage HTML + meta/comments
│   ├── about.html                      # Captured /about.html (CFO Marcus Webb, 3 vendors, stack)
│   ├── status.html                     # Captured /status.html (internal hosts + base64 debug token)
│   ├── config.php.bak                  # Captured exposed config backup (DB creds + SHA-1 hashes)
│   ├── dashboard.json                  # Captured /monitoring/dashboard.json (4 CIDRs + login logs)
│   ├── git-config.txt                  # Captured /deploy/.git/config
│   ├── git-log.txt                     # Captured /deploy/.git/logs/HEAD (6 reflog entries)
│   ├── report.pdf                      # Captured /assets/quarterly-report.pdf
│   └── documents/                      # Captured PDFs (quarterly-report, jd-sre, jd-finance-analyst)
│                                       # (dossier-raw.md & redaction-key.csv shredded on Day 10)
│
├── pretexts/                           # Stage 5: Cialdini Mapping & Pretext Scoring
│   ├── influence-map.md                # Maps 5 tokenized personas to Cialdini principles
│   ├── pretext-catalog.md              # 4 recon-anchored pretext narratives (P1–P4)
│   ├── scoring.csv                     # 20-point scoring matrix (Lure B=19, Lure A=18, P3=15, P4=14)
│   └── selection.md                    # Rationale for selecting P1 (Lure A) and P2 (Lure B)
│
├── campaign/                           # Stages 6-7: GoPhish Staging, Execution & Telemetry
│   ├── gophish-asset-inventory.md      # MailHog-Sink, templates, LAB SIMULATION landing pages
│   ├── meridian-personas.csv           # 5-persona GoPhish import CSV
│   ├── behavior-plan.csv               # Single-roll deterministic action plan for 5 personas
│   ├── execution-log.md                # Timestamped Day 7 run log (10 delivered, 0 outbound)
│   ├── live-A.csv                      # Exported GoPhish telemetry for Campaign-A (N=5)
│   ├── live-B.csv                      # Exported GoPhish telemetry for Campaign-B (N=5)
│   ├── modeled-events-A.csv            # Modeled cohort event log for Lure A (N=60)
│   └── modeled-events-B.csv            # Modeled cohort event log for Lure B (N=60)
│
├── analysis/                           # Stage 8: Funnel Metrics & Statistical A/B Testing
│   ├── funnel.py                       # Pandas + Matplotlib funnel calculator & two-proportion z-test
│   ├── funnel.json                     # Machine-readable metrics (Lure A/B, ab_test, live_reference)
│   ├── funnel.png                      # Grouped side-by-side conversion funnel chart (200 DPI)
│   └── ab-verdict.md                   # Calibrated statistical verdict & 80%-power calculation
│
├── vishing/                            # Stage 9: Design-Only Voice Follow-Up & Kill Chain
│   ├── playbook.md                     # Paper-only Jordan Mercer / Cascade Freight script (no secrets)
│   ├── call-flow.md                    # 4-branch decision tree (Cooperative/Hesitant/Suspicious/HALT)
│   ├── killchain.dot                   # Graphviz source for 6-stage MITRE ATT&CK kill chain
│   └── killchain.png                   # Rendered 180-DPI kill-chain diagram
│
├── report/                             # Stage 10: Deliverables, Remediation & Destruction Log
│   ├── executive-report.md             # Full engagement summary, Findings F-01..F-08, ATT&CK appendix
│   ├── remediation.md                  # P0/P1/P2 owner-assignable operational remediation matrix
│   ├── data-destruction.md             # Timestamped Day 10 shred -uv verification log
│   ├── day1.docx .. day10.docx         # Daily milestone submission documents
│   ├── Meridian-Comprehensive-Engagement-Report.docx
│   └── Meridian-Final-Project-Abhi.docx
│
└── evidence/                           # 47 verification screenshots across Days 1–10
```

---

## 5. Requirements & Verified Toolchain

### System & CLI Prerequisites ([`TOOLING.md`](TOOLING.md))

| Tool | Verified Version | Purpose in Lab |
|---|---|---|
| **Docker Engine** | `29.1.3` (`29.1.3-0ubuntu4.1`) | Isolated container execution |
| **Docker Compose** | `v2.40.3+ds1-0ubuntu1` | Multi-container orchestration (`se-mailhog` + `se-gophish`) |
| **Python 3** | `3.14.4` | OSINT scraping, SHA-256 redaction, statistical funnel analytics |
| **Git** | `2.53.0` | Version control & hygiene |
| **curl** | `8.18.0` | HTTP header inspection and artifact retrieval |
| **dig** | `DiG 9.20.24` | Local DNS verification |
| **ExifTool** | `13.50` | PDF/Office XMP document metadata extraction |
| **theHarvester** | `5.0.0` | Public-source OSINT baseline verification |
| **Graphviz (`dot`)** | `14.1.2` | Compiling `.dot` kill-chain diagrams to `.png` |
| **GNU `shred`** | coreutils | Multi-pass overwrite + unlink for raw PII cleanup |

### Python Virtual Environment ([`tooling-pip-freeze.txt`](tooling-pip-freeze.txt))

```text
requests==2.34.2
beautifulsoup4==4.15.0
pandas==3.1.2
matplotlib==3.11.2
pillow==13.0.0
```

### Container Images

- `meridian-target:latest` — Synthetic target web container (`127.0.0.1:8081:80`)
- `mailhog/mailhog:latest` — Local SMTP sink (`127.0.0.1:1025`) and Web UI (`127.0.0.1:8025`)
- `gophish/gophish:0.12.1` — Phishing campaign engine (`127.0.0.1:3333` Admin, `127.0.0.1:8080` Landing)
- `hello-world:latest` — Docker runtime sanity verification

---

## 6. Module-by-Module Deep Dive & Empirical Results

### 6.1 Governance & Threat Model (`roe/`)

- [`roe/rules-of-engagement.md`](roe/rules-of-engagement.md): Signed 8-clause authorization charter locking every port to `127.0.0.1`, enforcing `LAB SIMULATION` banners, banning real credentials and live voice calls, defining safeword `HALT-MERIDIAN`, and mandating Day 10 teardown/shredding.
- [`roe/threat-model.md`](roe/threat-model.md): Replaced Day 1 assumptions with verified Day 3 empirical findings across 6 role archetypes (Executive/CFO, Finance, IT Admin, Engineering/DevOps, HR, Sales), confirming `target.se-lab.test` (`36` employees), `first.last@target.se-lab.test`, 3 vendors (**Cascade Freight Solutions**, **Alpine Textile Co-op**, **Kestrel Payments**), and full tech stack (`M365`, `Okta`, `GitLab CE`, `Confluence`, `Grafana/Loki`, `Cisco AnyConnect`, `PHP/7.4.29`, `PostgreSQL 14`).
- [`roe/attack-scope.csv`](roe/attack-scope.csv): Maps all 8 lab objectives to MITRE ATT&CK tactics and technique IDs.

### 6.2 Sealed Infrastructure (`infra/`)

[`infra/docker-compose.yml`](infra/docker-compose.yml) deploys two co-located services on `infra_default`:
- `se-mailhog` (`mailhog/mailhog:latest`): binds `127.0.0.1:1025:1025` (SMTP) and `127.0.0.1:8025:8025` (Inbox UI).
- `se-gophish` (`gophish/gophish:0.12.1`, `depends_on: mailhog`): binds `127.0.0.1:3333:3333` (HTTPS Admin) and `127.0.0.1:8080:80` (Landing listener). GoPhish reaches MailHog internally at `mailhog:1025` using Docker Compose service DNS.

### 6.3 Black-Box OSINT & Deterministic PII Redaction (`osint/`)

1. **Automated Extraction ([`osint/recon.py`](osint/recon.py)):**
   - Scrapes `/`, `/team.html`, `/careers.html`, and `/press.html` on `http://127.0.0.1:8081`.
   - `deobfuscate()` & `extract_emails()` reverse `[at]`/`(at)` and `[dot]`/`(dot)` obfuscation.
   - Filters `ROLE_PREFIXES` (`hello@`, `press@`, `careers@`, etc.) and `p.stale` ex-employee (`rohan.vance@target.se-lab.test`) into `excluded`.
   - `infer_naming_convention()` confirms `first.last@target.se-lab.test` and outputs [`osint/targets.json`](osint/targets.json) (**5 active targets**, **4 excluded**).
2. **Surface & Metadata Discovery ([`osint/recon-methodology.md`](osint/recon-methodology.md)):**
   - Probed 11 surfaces including `robots.txt` (6 disallowed paths), `sitemap.xml` (10 URLs), `/status.html` (base64 debug token `nharper-adm:grafana-admin-debug-2026-09`), `/config.php.bak` (plaintext PostgreSQL credentials + SHA-1 hashes), `/monitoring/dashboard.json` (4 internal subnets `10.11.4.0/24`–`10.11.12.0/24`), `/deploy/.git/` (6 reflog commits), `/js/app.js.map` (internal API routes), and `exiftool` PDF analysis (exposing unlisted accounts `Nadia Harper` / `nharper-adm`, `Maria Silva` / `msilva`, `svc-ci`).
   - `theHarvester -d target.se-lab.test -b crtsh,duckduckgo -l 100` documented the expected null public-OSINT baseline for a sealed `.test` domain.
3. **Deterministic PII Redaction ([`osint/redact.py`](osint/redact.py)):**
   - `token_for()` maps each identifier deterministically to `PERSONA_<SHA256[:4].upper()>`.
   - `redact_text()` substitutes longest email matches first, followed by full names, short handles, and isolated name parts using `\b...\b` word boundaries.
   - Outputs [`osint/dossier-redacted.md`](osint/dossier-redacted.md) (verified `clean`) and restricts raw files (`chmod 0600`) prior to Day 10 destruction.

### 6.4 Influence Mapping & Pretext Scoring (`pretexts/`)

[`pretexts/influence-map.md`](pretexts/influence-map.md) maps each tokenized persona to Cialdini principles, and [`pretexts/scoring.csv`](pretexts/scoring.csv) ranks 4 candidates out of 20 using `Believability + Relevance + Urgency + (6 - Detectability)`:

| ID | Pretext Title | Target Focus | Principle | Believability | Relevance | Urgency | Detectability | Score | Status |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| **P2** | GitLab Pipeline `#4287` & Okta JWT Failure | `PERSONA_3FE4` (Eng) / Cohort | Commitment & Consistency | 5 | 5 | 5 | 2 | **19 / 20** | **Selected (Lure B)** |
| **P1** | Cascade Freight 2026 Renewal & ACH Audit | `PERSONA_02E8` (Finance) | Authority | 5 | 5 | 4 | 2 | **18 / 20** | **Selected (Lure A)** |
| **P3** | Okta SSO & VPN Legacy Fallback Alert | `PERSONA_25C1` (IT Admin) | Urgency & Scarcity | 4 | 4 | 4 | 3 | `15 / 20` | Deferred |
| **P4** | Q3 Finance Analyst Rubric M365 Review | `PERSONA_BDAA` (HR) | Social Proof | 4 | 4 | 3 | 3 | `14 / 20` | Deferred |

### 6.5 Campaign Staging & Verbatim Execution (`campaign/`)

- **Staged Assets ([`campaign/gophish-asset-inventory.md`](campaign/gophish-asset-inventory.md)):** `MailHog-Sink` (`mailhog:1025`), group `meridian-personas` (5 personas), templates `Campaign-A` & `Campaign-B` with `{{.URL}}` + `{{.Tracker}}`, and landing pages `Campaign-A-Landing` & `Campaign-B-Landing` prepended with `LAB SIMULATION, do not enter real credentials`.
- **Execution ([`campaign/execution-log.md`](campaign/execution-log.md)):** Launched both campaigns (`10` emails delivered to MailHog, `0` outbound), executed [`campaign/behavior-plan.csv`](campaign/behavior-plan.csv) verbatim (`5/5` opens, `2/5` clicks, `1/5` fake submission `labuser` / `NotARealPassword!` on `Campaign-B`), and exported [`campaign/live-A.csv`](campaign/live-A.csv) and [`campaign/live-B.csv`](campaign/live-B.csv).

### 6.6 Statistical Funnel & A/B Z-Test Analytics (`analysis/`)

[`analysis/funnel.py`](analysis/funnel.py) evaluates both the modeled cohort (`N = 60` per arm in [`campaign/modeled-events-A.csv`](campaign/modeled-events-A.csv) / [`modeled-events-B.csv`](campaign/modeled-events-B.csv)) and the 5-persona live telemetry reference, writing [`analysis/funnel.json`](analysis/funnel.json) and rendering [`analysis/funnel.png`](analysis/funnel.png):

![Phishing Conversion Funnel Comparison](analysis/funnel.png)

| Metric | Lure A (`Cascade Freight` — Finance) | Lure B (`GitLab CI #4287` — Engineering) | Live Reference (`A` / `B`, `N=5`) |
|---|---:|---:|---:|
| **Targets (`Email Sent`)** | `60` | `60` | `5` / `5` |
| **Email Opened (`open_pct`)** | `50` (**83.3%**) | `41` (**68.3%**) | `3 (60.0%)` / `2 (40.0%)` |
| **Clicked Link (`click_pct`)** | `25` (**41.7%**) | `19` (**31.7%**) | `1 (20.0%)` / `1 (20.0%)` |
| **Submitted Data (`submit_pct`)** | `9` (**15.0%**) | `10` (**16.7%**) | `0 (0.0%)` / `1 (20.0%)` |
| **Susceptibility Gap (`click - submit`)** | **26.7 pp** | **15.0 pp** | `20.0 pp` / `0.0 pp` |

- **Two-Proportion Z-Test (`submit_rate`):** `p1 = 0.1500`, `p2 = 0.1667`, `p_pool = 0.1583`, `SE = 0.06665`, **`z = -0.25`** (`-0.2501`), **`p = 0.8025`**, `significant_alpha_05 = false`.
- **Calibrated Verdict ([`analysis/ab-verdict.md`](analysis/ab-verdict.md)):** Because `|z| = 0.25 < 1.96`, **no statistical winner can be declared**—the `1.67 pp` gap is indistinguishable from sampling noise. Achieving 80% statistical power for a `1.67 pp` difference requires **`N = 7,530` targets per arm**. Both pretext families pose a ~15–17% baseline credential-submission risk requiring uniform controls.

### 6.7 Paper-Only Vishing & Kill Chain (`vishing/`)

- [`vishing/playbook.md`](vishing/playbook.md) & [`vishing/call-flow.md`](vishing/call-flow.md): Design-only voice follow-up (`Jordan Mercer`, Cascade Freight `#CF-2026-418`) targeting `PERSONA_02E8` with a narrow non-secret routing goal and 4 branches (`Cooperative`, `Hesitant`, `Suspicious`, `HALT-MERIDIAN`).
- [`vishing/killchain.dot`](vishing/killchain.dot) -> [`vishing/killchain.png`](vishing/killchain.png): Compiled 6-stage Graphviz diagram (`180 DPI`) linking `T1595.002`, `T1592.002`, `T1589.002`, `T1589.001`, `T1583.001`, `T1585`, `T1566.002`, `T1598.004`, and `T1078`.

### 6.8 Findings, Remediation Matrix & Data Destruction (`report/`)

[`report/executive-report.md`](report/executive-report.md) and [`report/remediation.md`](report/remediation.md) document 8 findings (`F-01`–`F-08`) paired with `P0`/`P1`/`P2` operational controls:

| ID | Finding | Severity | Priority | Primary Operational Control |
|---|---|---|---|---|
| **F-01** | Exposed `/config.php.bak` (DB password, SHA-1 hashes, backup path) | Critical | **P0** | Delete `.bak` from webroot, block `\.(bak\|old\|sql\|swp)$`, rotate DB/SHA-1 secrets, enforce `gitleaks` CI gate |
| **F-02** | Exposed `/deploy/.git/` & `/js/app.js.map` internal APIs | High | **P0** | Remove `/deploy/.git/`, deny `/\.git`, disable prod `.map`, require Okta JWT + VPN ACLs on `/api/v2/internal/*` |
| **F-03** | Hardcoded Base64 debug creds in `/status.html` & `X-Debug-Token` | High | **P0** | Strip debug credentials/header handling, rotate Grafana creds, gate Grafana behind Okta SSO on `admin-lan` |
| **F-04** | Unscrubbed PDF/Word metadata leaking unlisted accounts | High | **P1** | Automate `exiftool -all=` metadata scrubbing in CMS/CI publishing; replace human handles with service labels |
| **F-05** | Exposed `/monitoring/dashboard.json` network topology | Medium | **P1** | Restrict `/monitoring/*` to internal VPN (`10.11.4.0/24`) + Okta SSO; return `404` on edge nginx |
| **F-06** | Verbose tech-stack headers (`PHP/7.4.29`, `#4287`) & `robots.txt` | Medium | **P1** | Hide `X-*` headers at nginx, upgrade EOL PHP `7.4.29` to `8.3+`, scrub sensitive `robots.txt` entries |
| **F-07** | Trivial `[at]`/`[dot]` email obfuscation & predictable naming | Medium | **P2** | Replace public email lists with rate-limited forms/role aliases; remove departed staff within 24h |
| **F-08** | ~15–17% simulated phishing credential submission (`Lure A/B`) | High | **P0** | Enforce **FIDO2/WebAuthn** passkeys in Okta, dual-control out-of-band ACH callback verification, quarterly training |

- **Data Destruction Proof ([`report/data-destruction.md`](report/data-destruction.md)):** Verified `shred -uv osint/dossier-raw.md osint/redaction-key.csv` completed at `2026-12-16T07:07:23+00:00`, retaining only `PERSONA_XXXX`-sanitized artifacts.

---

## 7. Complete Lab Setup & Command Runbook

<details>
<summary><strong>Click to expand step-by-step reproducible commands (Stages 1–10)</strong></summary>

### Stage 1 — Verify Toolchain & Python Environment
```bash
docker --version && docker compose version
docker run --rm hello-world
git --version && python3 --version && exiftool -ver && dot -V

docker pull mailhog/mailhog:latest
docker pull gophish/gophish:0.12.1

mkdir -p roe osint pretexts infra campaign analysis vishing report evidence
python3 -m venv .venv
source .venv/bin/activate
pip install -r tooling-pip-freeze.txt
```

### Stage 2 — Deploy Sealed Lab Infrastructure (`127.0.0.1` Only)
```bash
# Start synthetic target container bound strictly to loopback
docker run -d --name meridian-target -p 127.0.0.1:8081:80 meridian-target:latest

# Start MailHog + GoPhish Compose stack
cd infra && docker compose up -d
docker compose ps

# Retrieve initial GoPhish temporary admin password & rotate at https://127.0.0.1:3333
docker logs se-gophish 2>&1 | grep -i "password"

# Verify local MailHog SMTP sink capture at http://127.0.0.1:8025
python3 -c "import smtplib; s=smtplib.SMTP('127.0.0.1',1025); s.sendmail('test@se-lab.test',['sink-test@target.se-lab.test'],'Subject: sink-test\n\nhi'); s.quit()"
```

### Stage 3 & 4 — Black-Box OSINT & Deterministic Redaction
```bash
curl -sI http://127.0.0.1:8081/
curl -s http://127.0.0.1:8081/robots.txt
curl -s http://127.0.0.1:8081/sitemap.xml
exiftool osint/report.pdf osint/documents/jd-sre.pdf osint/documents/jd-finance-analyst.pdf
theHarvester -d target.se-lab.test -b crtsh,duckduckgo -l 100

# Automated scraper -> osint/targets.json
.venv/bin/python osint/recon.py

# Deterministic SHA-256 PII redaction -> osint/dossier-redacted.md
.venv/bin/python osint/redact.py
chmod 600 osint/dossier-raw.md osint/redaction-key.csv
grep -Ei "Priya|Omar|Lena|Kwame|Dana|Nadia|Maria|Marcus|Rohan|target\.se-lab\.test" osint/dossier-redacted.md || echo clean
```

### Stage 5–8 — Campaign Staging, Execution & Statistical Funnel
1. In GoPhish (`https://127.0.0.1:3333`), configure `MailHog-Sink` (`mailhog:1025`), import `campaign/meridian-personas.csv`, build `Campaign-A` & `Campaign-B` with `{{.URL}}` + `{{.Tracker}}`, and prepend `LAB SIMULATION, do not enter real credentials` to both landing pages.
2. Execute `behavior-plan.csv` verbatim via `http://127.0.0.1:8080`, verify delivery in `http://127.0.0.1:8025`, and export `live-A.csv` / `live-B.csv`.
3. Run statistical analytics:
```bash
cd analysis && ../.venv/bin/python funnel.py
```

### Stage 9 & 10 — Kill Chain Compilation, Teardown & Shredding
```bash
# Render Graphviz kill chain
dot -Tpng -Gdpi=180 vishing/killchain.dot -o vishing/killchain.png

# Destroy containers, bridge network, and GoPhish/MailHog volumes
cd infra && docker compose down -v
docker rm -f meridian-target meridian-dns 2>/dev/null || true
docker ps -a && docker volume ls

# Cryptographically overwrite and delete raw PII files
shred -uv osint/dossier-raw.md osint/redaction-key.csv
```

</details>

---

## 8. Git Repository Hygiene & License

- **Excluded Private Files (`.gitignore`):** `.venv/`, `infra/credentials.local.md`, `osint/dossier-raw.md`, and `osint/redaction-key.csv` are excluded from version control and shredded on Day 10.
- **Zero Residual State:** `docker ps -a` and `docker volume ls` confirm zero active or orphaned lab containers/volumes remain post-teardown.
- **License:** Dedicated to the public domain under **CC0 1.0 Universal** ([`LICENSE`](LICENSE)).
