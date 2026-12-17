# Social Engineering Red-Team Simulation Documentation

**A documentation archive describing an authorized, loopback-only social-engineering assessment and its defensive findings.**

[![Language: Markdown](https://img.shields.io/badge/language-Markdown-blue)](https://www.markdownguide.org/)
[![License: CC0 1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)
![CI: not configured](https://img.shields.io/badge/CI-not%20configured-lightgrey)
![Security focus: awareness simulation](https://img.shields.io/badge/security-awareness%20simulation-purple)
![Status: documentation archive](https://img.shields.io/badge/status-documentation%20archive-blue)

> **Repository scope:** This repository contains reports and supporting documents. It does not contain the source code, container configuration, campaign exports, or analysis scripts described in those reports. No build or run command is currently available from the checked-in files.

## Table of Contents

- [Executive Summary](#executive-summary)
- [Threat Model and Authorized Scope](#threat-model-and-authorized-scope)
- [Architecture](#architecture)
- [UML Diagrams](#uml-diagrams)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [Project Evolution and Changelog](#project-evolution-and-changelog)
- [Installation and Setup](#installation-and-setup)
- [Usage and Configuration](#usage-and-configuration)
- [Security Considerations and Responsible Disclosure](#security-considerations-and-responsible-disclosure)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [License](#license)

## Executive Summary

This project is a portfolio and engagement-report archive for a synthetic social-engineering red-team simulation. Its documented purpose is to show how exposed information and weak account protections can increase the credibility of phishing pretexts, then translate observations into defensive remediation and security-awareness recommendations.

The intended audience is security educators, defenders, and authorized assessment teams working in a controlled lab. The reports describe a fictional Meridian Outfitters target and a loopback-only lab. They document reconnaissance, data minimization, simulated email delivery, aggregate user-response analysis, and remediation; those described tools and workflows are not supplied as runnable components in this repository.

The executive report records simulated credential-submission rates of 15.0% and 16.7% across two modeled cohorts and reports no statistically significant difference between them. These are engagement-report results, not independently reproducible measurements from code in this repository.

## Threat Model and Authorized Scope

### In scope

- Review of the synthetic engagement reports and their defensive findings.
- Authorized awareness testing against synthetic personas and systems in an isolated lab.
- Loopback-only simulation infrastructure and a local mail sink, as described in the reports.
- Redacted reporting, aggregate analysis, data handling, and remediation planning.

### Out of scope

- Testing real people, organizations, domains, mailboxes, or systems without explicit written authorization.
- Sending messages or other traffic outside an explicitly authorized lab.
- Collecting or using real credentials, bypassing MFA, adversary-in-the-middle activity, malware, or evasion.
- Treating any report example as authorization to probe the systems or services it mentions.

The engagement report describes the lab as synthetic and lists additional rules of engagement and stop conditions. The referenced standalone rules-of-engagement file is **not** present in this repository; verify authorization and scope independently before any assessment.

## Architecture

The following is a **document-level workflow** reconstructed from the checked-in reports, not a runtime architecture. The repository has no tracked parsers, engines, campaign service configuration, analysis scripts, or output pipeline implementation.

```mermaid
flowchart TD
    day1["day1.docx - governance and scope"]
    day2["day2.docx - isolated lab setup"]
    day3["day3.docx - documented reconnaissance"]
    day4["day4.docx - redaction workflow"]
    day5["day5.docx - pretext risk analysis"]
    day6["day6.docx - campaign configuration"]
    day7["day7.docx - simulated campaign record"]
    day8["day8.docx - aggregate analysis"]
    comprehensive["Meridian-Comprehensive-Engagement-Report.docx"]
    executive["executive-report.md"]
    remediation["remediation.md"]
    destruction["data-destruction.md"]
    day10["day10.docx - closeout"]
    finalProject["Meridian-Final-Project-Abhi.docx"]

    day1 --> day2 --> day3 --> day4 --> day5 --> day6 --> day7 --> day8
    day8 --> comprehensive
    comprehensive --> executive
    executive --> remediation
    day10 --> destruction
    day10 --> executive
    finalProject -. "project guide and day map" .-> day1
```



### Document relationship diagram

There are no implementation classes or structs in the repository. This class diagram therefore models relationships among **real document artifacts only**; its labels are document sections, not runtime attributes or methods.

```mermaid
classDiagram
    class executiveReport["executive-report.md"] {
        Scope
        Findings
        Aggregate results
    }
    class remediation["remediation.md"] {
        Finding references
        Prioritized controls
    }
    class destructionLog["data-destruction.md"] {
        Destruction record
        Retained artifact note
    }
    class comprehensiveReport["Meridian-Comprehensive-Engagement-Report.docx"] {
        Methodology
        Architecture diagrams
        Engagement results
    }
    class day1["day1.docx"] {
        Daily narrative
        Evidence index
    }
    class day2["day2.docx"]
    class day3["day3.docx"]
    class day4["day4.docx"]
    class day5["day5.docx"]
    class day6["day6.docx"]
    class day7["day7.docx"]
    class day8["day8.docx"]
    class day10["day10.docx"]
    class projectGuide["Meridian-Final-Project-Abhi.docx"] {
        Day map
        Project instructions
    }
    class archive["repo (2).zip"] {
        Archived daily documents
    }

    executiveReport --> remediation : findings inform controls
    comprehensiveReport --> executiveReport : executive summary
    day1 --> comprehensiveReport : engagement record
    day2 --> comprehensiveReport : engagement record
    day3 --> comprehensiveReport : engagement record
    day4 --> comprehensiveReport : engagement record
    day5 --> comprehensiveReport : engagement record
    day6 --> comprehensiveReport : engagement record
    day7 --> comprehensiveReport : engagement record
    day8 --> comprehensiveReport : engagement record
    day10 --> comprehensiveReport : engagement record
    day10 --> destructionLog : closeout record
    projectGuide --> day1 : describes daily workflow
    archive --> day1 : archived copy
```

### Documented execution sequence

This sequence captures the high-level flow described by the reports. It does not call real functions or demonstrate a runnable CLI. The standalone RoE, campaign configuration, and scripts referenced in the reports are absent from this repository.

```mermaid
sequenceDiagram
    actor Operator
    participant Scope as executive-report.md
    participant Day1 as day1.docx
    participant Day8 as day8.docx
    participant Analysis as Meridian-Comprehensive-Engagement-Report.docx
    participant Summary as executive-report.md
    participant Controls as remediation.md
    participant Closeout as data-destruction.md

    Operator->>Scope: Review documented authorization and boundaries
    alt Scope is not explicitly authorized
        Scope-->>Operator: Stop and do not conduct testing
    else Scope is authorized for a controlled lab
        Operator->>Day1: Review the daily engagement record
        Day1-->>Operator: Document simulated activity and evidence
        Operator->>Day8: Review the aggregate analysis
        Day8-->>Operator: Record cohort-level results
        Operator->>Analysis: Consolidate results and limitations
        Analysis-->>Summary: Record findings and limitations
        Summary-->>Controls: Link findings to defensive actions
        Operator->>Closeout: Record data-handling closeout
        Closeout-->>Operator: Retain only approved, redacted artifacts
    end
```

## MITRE ATT&CK Mapping

The following techniques are **reported as mappings in the engagement report**. Their inclusion documents the report's framing; it does not mean this repository implements or executes the techniques.

| Reported tactic or phase | Technique | Technique name in report | Reported context |
|---|---|---|---|
| Reconnaissance | [T1595.002](https://attack.mitre.org/techniques/T1595/002/) | Active Scanning: Vulnerability Scanning | Synthetic lab surface review |
| Reconnaissance | [T1592.002](https://attack.mitre.org/techniques/T1592/002/) | Gather Victim Host Information: Software | Technology information documented in the report |
| Reconnaissance | [T1589.002](https://attack.mitre.org/techniques/T1589/002/) | Gather Victim Identity Info: Email Addresses | Synthetic persona information |
| Reconnaissance | [T1589.001](https://attack.mitre.org/techniques/T1589/001/) | Gather Victim Identity Info: Credentials | Credential exposure described as a finding |
| Resource Development | [T1583.001](https://attack.mitre.org/techniques/T1583/001/) | Acquire Infrastructure: Domains | Lab-only infrastructure, as described |
| Resource Development | [T1585](https://attack.mitre.org/techniques/T1585/) | Establish Accounts | Synthetic pretext preparation, as described |
| Initial Access | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) | Phishing: Spearphishing Link | Simulated delivery to the local mail sink |
| Initial Access | [T1598.004](https://attack.mitre.org/techniques/T1598/004/) | Phishing for Information: Spearphishing Voice | Paper-only vishing design, as described |
| Credential Access / Objective | [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Simulated submission measurement; no real-account use is in scope |

## Project Findings, NVD Context, and Remediation

This repository documents a **synthetic, loopback-only social-engineering assessment**. The findings below are observations from the engagement reports, not evidence that a real organization or public system was assessed.

### Main findings and how to address them

| Finding | Why it matters | Recommended response |
|---|---|---|
| Publicly exposed backup/configuration files, Git history, and JavaScript source maps | May disclose credentials, password hashes, internal routes, repository history, and implementation details. | Remove these artifacts from public web roots; rotate every exposed credential or token; block backup and `.git` paths at the web server; scan build artifacts and deployments for secrets and unintended files. |
| Debug credentials, internal monitoring data, and detailed response headers | Can reveal privileged access paths, internal network structure, software versions, and operational details useful in targeted attacks. | Remove debug credentials and endpoints from production; rotate exposed secrets; place monitoring behind authenticated internal access; minimize server and application headers. |
| Document metadata and predictable staff email patterns | Can expose staff identities, privileged roles, tools, and naming conventions that make impersonation more convincing. | Strip metadata before publication; limit public staff contact details; review published documents and remove stale accounts and unnecessary identifiers. |
| Simulated phishing credential submissions | The reports record 9/60 submissions (15.0%) for one modeled lure and 10/60 (16.7%) for another. The difference was not statistically significant (`p = 0.8025`), so neither lure was shown to be more effective. | Use phishing-resistant MFA such as FIDO2/WebAuthn, require independent verification for payment or vendor-account changes, and use recurring awareness exercises with clear safeguards and follow-up coaching. |

### NVD context: a conditional PHP vulnerability match

The report records a `PHP/7.4.29` response header. The [NVD entry for CVE-2022-31625](https://nvd.nist.gov/vuln/detail/CVE-2022-31625) lists PHP 7.4 releases before 7.4.30 as affected **when the PostgreSQL extension is used** and invalid parameters are supplied to parameterized queries. PHP 7.4.29 is within that version range, and the report also describes a PostgreSQL backend. However, the available report does not establish that the affected extension and vulnerable code path were enabled or reachable. Treat this as a **potential applicability to verify**, not as a confirmed exploited CVE or a vulnerability proven by the simulation.

To resolve it, verify the deployed PHP build, loaded PostgreSQL extension, and relevant query paths against the NVD record; then upgrade to a supported, patched PHP release, update associated extensions, and test the application. Separately, exposed backups, Git metadata, source maps, debug material, and document metadata are configuration and information-disclosure findings; they should not be assigned CVE identifiers unless a specific affected product and applicable NVD record are established.

### Tools and method documented in the reports

The reports describe a local Docker-based lab with GoPhish for simulated campaign delivery and MailHog as a local mail sink. HTTP responses were reviewed with `curl`; `exiftool` was used to inspect document metadata; `theHarvester` was used for a documented baseline check; and Python utilities were described for synthetic reconnaissance, identifier redaction, and aggregate funnel analysis. Graphviz was used for report diagrams. The campaign was described as loopback-only, with synthetic personas and fake inputs.

These are tools and methods **reported in the documents**, not runnable components supplied here. The repository does not include the Docker configuration, scripts, campaign exports, or raw analysis data needed to reproduce the assessment.

### Limitations and drawbacks

- The target and personas were synthetic, and the reports describe a controlled lab; results should not be generalized to real organizations or users.
- The 15.0% and 16.7% rates come from modeled cohorts of 60 per arm. The report's live verification involved only five personas per campaign, which is too small to establish general effectiveness.
- The modeled comparison found no statistically significant difference between the two lures; it does not identify a winning message or demonstrate that any remediation has been validated.
- The documents describe findings and tools, but essential implementation artifacts and data are absent, so another reader cannot independently reproduce the tests or verify every reported result.
- The PHP/NVD match is conditional on the affected extension and code path; the report does not provide enough evidence to confirm that condition.

For finding-by-finding operational controls, see [remediation.md](remediation.md). For the engagement's scope, methods, and detailed reported evidence, see [executive-report.md](executive-report.md).

## Installation and Setup

This repository is a document archive; it has no application to install, compile, or execute. There is no `package.json`, `Cargo.toml`, `requirements.txt`, `pyproject.toml`, `CMakeLists.txt`, `Dockerfile`, Docker Compose file, or CI workflow tracked here.

The comprehensive report records a historical lab workstation toolchain of Docker Engine `29.1.3`, Docker Compose `v2.40.3`, Python `3.14.4`, Graphviz `14.1.2`, `exiftool` `13.50`, and `theHarvester` `5.0.0`. These are **reported environment versions**, not repository-managed or verified installation requirements. The reports refer to a Linux/WSL2 setup; no minimum OS version or privilege requirements are specified in the tracked files.

- No raw-socket or `CAP_NET_RAW` requirement is evidenced by the repository.
- Docker and network-binding requirements for the described lab cannot be verified because the container configuration is not included.
- **Reproducible setup:** [TODO: add lab configuration, pinned dependencies, supported OS, and required privileges].

## Usage and Configuration

There is no executable CLI, API, or configuration file in this checkout, so no honest command example or expected terminal output can be provided.

The reports describe a historical, isolated awareness simulation and summarize findings and aggregate outcomes. For those findings, see [executive-report.md](executive-report.md) and [remediation.md](remediation.md). Do not use the report's narrative as an operational procedure against real people or systems.

**Configuration and reproducibility:** [TODO: publish sanitized lab configuration and scripts, with explicit version pins and validation instructions, if intended for reuse].

## Security Considerations and Responsible Disclosure

> **Legal and ethical disclaimer:** Use these materials only for education or security testing that you are explicitly authorized to perform. Obtain written authorization, define target and time boundaries, use synthetic identities and non-real credentials, isolate test infrastructure, and stop immediately if scope or safety is uncertain. Unauthorized phishing, impersonation, credential collection, or system access may be illegal and harmful.

- Keep any future simulation infrastructure restricted to loopback or an equivalently isolated environment; do not send messages to real recipients.
- Use synthetic personas and obviously fake input values. Never collect, retain, or publish real passwords, tokens, personal data, or identifying engagement evidence.
- Follow data minimization and retention requirements; verify sanitization before sharing reports or archives.
- The public reports describe credential-like strings and internal-looking lab details. Review and sanitize all existing Word and Markdown report content before reusing or distributing it; this README intentionally does not reproduce those values.
- This repository has no code, tests, or automated security checks from which to assess runtime hardening.

**Vulnerability reporting:** No `SECURITY.md` or private reporting instructions are present. Please use GitHub's private vulnerability reporting for this repository if enabled; otherwise contact the repository owner privately. Do not publish exploit details or sensitive data in a public issue. **Security contact:** [TODO: add preferred contact and response expectations].

## Project Structure

Tree generated from the tracked repository files, plus this README:

```text
.
├── LICENSE                                      # CC0 1.0 legal text
├── Meridian-Comprehensive-Engagement-Report.docx # Detailed engagement report
├── Meridian-Final-Project-Abhi.docx              # Project guide and day map
├── README.md                                     # Repository overview and safety scope
├── data-destruction.md                           # Reported Day 10 data-destruction record
├── day1.docx                                     # Daily engagement report
├── day2.docx                                     # Daily engagement report
├── day3.docx                                     # Daily engagement report
├── day4.docx                                     # Daily engagement report
├── day5.docx                                     # Daily engagement report
├── day6.docx                                     # Daily engagement report
├── day7.docx                                     # Daily engagement report
├── day8.docx                                     # Daily engagement report
├── executive-report.md                           # Executive summary, findings, and ATT&CK mapping
├── remediation.md                                # Prioritized remediation matrix
└── repo (2).zip                                  # Archive containing daily report documents
```

The reports reference additional assets such as scripts, configuration, raw or redacted dossiers, images, and a standalone rules-of-engagement file. Those referenced artifacts are not tracked in this repository and are not represented as available components above.

## Roadmap

- [x] Add an executive engagement summary and findings.
- [x] Add prioritized remediation recommendations.
- [x] Add daily engagement reports and a data-destruction record.
- [ ] Add a sanitized, reproducible lab configuration and explicitly scoped setup instructions.
- [ ] Add only the intended, reviewed source scripts and non-sensitive sample data referenced by the reports.
- [ ] Add tests and CI checks for any published executable components.
- [ ] Add a `SECURITY.md` with a private reporting channel and response expectations.
- [ ] Review and sanitize all existing report documents and archives before further public distribution.

## License

The repository includes a [CC0 1.0 Universal](LICENSE) license file. Confirm that all included document content and media are covered before reuse.
