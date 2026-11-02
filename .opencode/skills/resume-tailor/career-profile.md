# Career Profile — Uday Kiran Cherri

> Master source of professional information for resume tailoring.
> Last updated: 2026-11-02
>
> **How to use this file**
> - This file is the authoritative source for identity, education, experience, skills, achievements, and certifications.
> - `project.md` is the authoritative source for project architecture, contributions, and numerical results.
> - `resume-template.tex` is a layout/reference file, not a source of truth. Do not overwrite it.
> - Confidence labels used below:
>   - **[VERIFIED]** — supported by a repository, report, live re-run, or public profile.
>   - **[PARTIAL]** — a primary artifact exists, but scope, attribution, or interpretation needs care.
>   - **[SELF-REPORTED]** — appears only in the resume/portfolio; no independent artifact found.
>   - **[USER-CONFIRMED]** — stated directly by Uday on 2026-11-01; authoritative for personal facts, though no external artifact is recorded.
>   - **[UNVERIFIED]** — no supporting evidence, contradicted, or unsafe to use.
> - Never promote a lower-confidence claim to a higher one without new evidence.
> - Do not turn exposure into proficiency. See the skills matrix for the level definitions.

---

## 1. Identity and Contact

| Field | Value | Status |
|---|---|---|
| Full name | Uday Kiran Cherri | [VERIFIED] |
| Also known as | Uday Cherri | [VERIFIED] |
| Phone | +91 93981 40415 | [VERIFIED] — resume |
| Personal email | cherriuday@gmail.com | [VERIFIED] — resume, portfolio |
| Institutional email | n210665@rguktn.ac.in | [VERIFIED] — RGUKT ID N210665 |
| Location | **India — open to relocation** | [USER-CONFIRMED] — resume template still says Hyderabad; change only in tailored copies, never in the master |
| Work mode | Remote or anywhere in India; open to relocation | [USER-CONFIRMED] |
| GitHub (personal) | https://github.com/UdayCherri | [VERIFIED] |
| GitHub (security) | https://github.com/CYB3R-BO1 | [VERIFIED] |
| LinkedIn | https://linkedin.com/in/uday-kiran-cherri | [VERIFIED] — linked from resume/portfolio |
| Portfolio | https://udaycherri.github.io | [VERIFIED] |
| Security blog | https://cyb3r-bo1.github.io | [VERIFIED] |
| CTF team | https://ctftime.org/team/382929 | [VERIFIED] |

### Aliases and identities

| Alias | Context | Evidence |
|---|---|---|
| `CYB3R-BO1` | Security research / GitHub identity | GitHub account, repos, blog |
| `LUZ1LF3R` | HackerTroupe CTF alias | HackerTroupe website member record; HT-Manager commits |
| `Spy D. Veloper` | Development identity | Portfolio `core.ts` |
| `YuuKayCee` | Design identity | Portfolio `core.ts` |

Use only `Uday Kiran Cherri` on resumes. Aliases are useful for explaining commit attribution and public profiles, not for replacing the legal name.

---

## 2. Professional Identity

### Current status

- B.Tech Computer Science undergraduate at RGUKT Nuzvid.
- Graduating **May 2027**.
- Seeking **internships and early-career roles** in application security, AI security, security research, or security engineering.
- The portfolio says “Open to Internships.” Full-time availability after May 2027 is inferred from the graduation date; confirm before using.

### Target roles

Primary:
- Application Security Engineer
- AI Security Engineer
- Product Security Engineer
- Security Research Engineer
- Cybersecurity Engineer

Secondary (supported by project evidence, but not the primary positioning):
- Security-minded backend/platform engineer
- Detection engineering / security data engineering

### Verified base summary

Computer Science undergraduate at RGUKT Nuzvid (graduating May 2027). Started with forensics and CTFs, then founded HackerTroupe — the university CTF team — serving as reverse engineer / pwn. Now focused on AI Security (AI-For-Security and Security-For-AI). Built **MCP Sentinel**, a five-component scanner and runtime guardrail for MCP servers and tool-calling agents; contributed the CTI graph layer and integration work to **FedShield-CTI**, a five-person federated intrusion-detection project; built **TRENCH-IDS**, a continual-learning benchmark for heterogeneous graph-based network intrusion detection; built **HT-Manager**, a Discord operations bot for HackerTroupe. Also a Cyber Security Intern at THE RED USERS (remote, 1 month, Nov 2024). Active in bug bounty (specialization not yet chosen). Works across Python, TypeScript, PyTorch/PyG, FastAPI, PostgreSQL, Docker, and CI; toolkit includes Burp Suite, Ghidra, IDA, Nmap, Autopsy, Hydra, Metasploit, and SQLMap.

Do not use the same summary for every application. Generate role-specific versions from the positioning angles below.

### Positioning angles

| Angle | Strongest evidence | What to emphasize | What not to overclaim |
|---|---|---|---|
| Application security | MCP Sentinel | Interprocedural taint analysis, SAST/SCA, runtime policy enforcement, MCP/agent security, CI SARIF gate | No professional pentest experience; prompt-injection detection is heuristic, not a classifier |
| AI security | FedShield-CTI, MCP Sentinel, TRENCH-IDS, A3DL | Federated learning, heterogeneous GNNs, continual learning, LLM-agent security, adversarial ML | FedShield’s final paper does not evaluate PSI, SecAgg+, DP, audit, xAI, or FedProx |
| Security research | TRENCH-IDS, FedShield-CTI | Benchmark design, controlled experiments, paired statistics, reproducibility, negative results | No peer-reviewed publication yet; FedShield manuscript status is unverified |
| Security/platform engineering | HT-Manager, MCP Sentinel, nezu/ACADIP | Layered backend design, PostgreSQL, Docker Compose, CI, audit logging, automation | HT-Manager deployment on Azure is not confirmed; no large-scale production ops |

---

## 3. Education

### B.Tech in Computer Science

| Field | Value |
|---|---|
| Institution | Rajiv Gandhi University of Knowledge Technologies (RGUKT), Nuzvid |
| Degree | B.Tech in Computer Science |
| Duration | 2023 – May 2027 |
| CGPA / GPA | **Not found in any reviewed source — do not add** |
| Location | Nuzvid, Andhra Pradesh, India |

### Relevant coursework

- C programming
- Object-Oriented Programming with Java
- Data Structures
- Operating Systems
- Computer Networks
- Cryptography and Network Security
- Data Science with Python
- Discrete Mathematics
- Probability and Statistics

These are from the existing resume/profile. No grade or rank evidence was found.

### Pending examinations

- NPTEL **CS161 — Internet of Things** — exam hall ticket dated 28 October 2026.
- NPTEL **CS171 — Large Language Models** — exam hall ticket dated 28 October 2026.

Status: **pending / results not found**. Do not list these as completed certifications.

---

## 4. Experience

### 4.1 FedShield-CTI — Summer Internship Project

| Field | Value |
|---|---|
| Role | **Integration Lead, CTI Graph (C1)** |
| Organization | Department of Computer Science and Engineering, RGUKT Nuzvid |
| Duration | May – June 2026 (report dated July 2026) |
| Guide | Mr. Kumar Anurupam |
| Team | 5 members (see below) |
| Project | FedShield-CTI — federated intrusion detection over heterogeneous CTI graphs |
| Status | Research pipeline frozen for handoff at `paper-finalization-v1`; manuscript separate; not a deployment system |

**Team and roles (from the internship project summary):**

| Member | ID | Role |
|---|---|---|
| Cherri Uday Kiran | N210665 | Integration Lead, CTI Graph (C1) |
| Baswa Harsha Vardhan | N210191 | R-GAT Model & Explainability (C3 model, xAI) |
| Devannagari Nandeesh | N210030 | Blockchain Audit Layer (C4) |
| Gutti Bhanu Teja | N210025 | Federated Learning Server (C3 training) |
| Reddyvari Umeshchandra Reddy | N210176 | Privacy-Preserving Set Intersection (C2) |

**Verified contributions:**

- Owned the **CTI graph layer (C1)**: heterogeneous graph schema, attack-family organization partition, class-conditional sequential temporal split, split-isolated PyG `HeteroData` construction, and train-only preprocessing.
- Built/validated the leakage controls: excluded the `flow_session → mitre_technique` label-leaking edge; audited train/validation/test isolation; verified graph fingerprints for all nine organization/split graphs.
- Served as **integration lead**: worked across team interface contracts, integrated M1/M2 modules, ran end-to-end pipeline checks, debugged split/leakage issues, and contributed to the final evaluation and paper-finalization artifacts.
- Git evidence: **34 commits** under `UdayCherri` during the project work (16 June – 1 September 2026, continuing after the May–June internship window), plus **7 paper-finalization commits** under `CYB3R-BO1` (30 October – 1 November 2026).
- The final paper draft uses a placeholder author block (`M1`–`M5`); do not claim a named authorship position or “sole author.”

**What to say:**

- “Contributed the CTI graph layer and integration work to a five-person federated intrusion-detection project.”
- “Built the heterogeneous graph pipeline and audited split isolation for a nine-graph, five-seed experiment.”
- “Co-authored the internship report and paper-finalization artifacts as part of a team.”

**What not to say:**

- “Sole author” or “led the project” — the report lists a five-person team and Uday’s role is Integration Lead / C1.
- “Published” or “accepted at ICDCN” — the manuscript is a draft package; submission/acceptance is not verified.
- Any PSI, SecAgg+, differential privacy, on-chain audit, explainability, FedProx, or Byzantine-defense result as a **final paper** result. Those are legacy/internship-phase work and are outside the frozen `paper-finalization-v1` experiment.

### 4.2 HackerTroupe — Founder & 2025 CTF Team Lead

| Field | Value |
|---|---|
| Title | **Founder & 2025 CTF Team Lead** |
| Organization | HackerTroupe, RGUKT Nuzvid |
| Dates | Founded 2025; led the team in 2025 |
| Team website | Lists Uday (`LUZ1LF3R`) as the **2025 leader** (`isLeader: true`, `year: ['2025']`); the 2026 leader is Harshith Bandari (`H45H_G4L4XY`) |
| GitHub org | Created 2025-04-30 |
| Status | Founding and 2025 leadership confirmed by Uday (2026-11-01); no formal title beyond 2025 is claimed |

**Verified or user-confirmed activities:**

- **Founding and leadership:** founded HackerTroupe in 2025 and led the team through the 2025 season. The team website and GitHub org creation date are consistent with this; no separate founding document exists. [USER-CONFIRMED + PARTIAL]
- **Team growth:** grew the team to **20+ members at its peak**. Current public listings show **9 members** on the team website and **13 on CTFtime**, so use “20+ at its peak” rather than “20+ current.” [USER-CONFIRMED + PARTIAL]
- **Team website:** built/maintained the HackerTroupe website (React 18, TypeScript, Vite, Tailwind, Cloudflare Pages). The repository has 28 commits from December 2025 to August 2026; the initial commits are by `LUZ1LF3R`.
- **HT-Manager:** built the team’s Discord operations bot as the sole developer (33 commits, August 2026; 19 slash commands; Python 3.13, discord.py, PostgreSQL, Docker Compose).
- **CTF participation:** HackerTroupe competed in **50+ competitions**; its CTFtime record lists **54 team events** across 2025–2026 (47 in 2025, 7 in 2026 as of 1 November 2026). This is a team-level count; do not claim Uday personally played every event. The team’s 2025 rating place was **985 globally / 79 in India**.
- **ImaginaryCTF 2025:** team placed 215th; Uday (`LUZ1LF3R`) solved **8 challenges** across misc, pwn, and reverse engineering, including `babybof`, `weird-app`, `comparing`, `nimrod`, `stacked`, `sanity-check`, `discord`, and `tax-return`.
- **Team operations:** automated CTF curation, Discord workspace setup, participation tracking, result sync, and cleanup through HT-Manager.

**Still unverified:**

- “Mentor to the team.” No artifact; confirm if you want to keep it.
- “Reduced competition setup time by 50%.” Uday confirmed there is no measurement behind the figure. **Do not use the 50% claim.** Describe the automation instead.

**Safer phrasing:**

- “Founder and 2025 team lead of HackerTroupe.”
- “Grew HackerTroupe to 20+ members at its peak; current public listings show 9–13 members.”
- “Built the team website and HT-Manager, which automates CTF curation, workspace setup, participation tracking, and result sync.”
- “HackerTroupe competed in 50+ competitions (54 CTFtime-listed events across 2025–2026)” — team-level, not personal.
- “Solved 8 challenges at ImaginaryCTF 2025 across misc, pwn, and reverse engineering.”

### 4.3 THE RED USERS — Cyber Security Intern

| Field | Value |
|---|---|
| Role | Cyber Security Intern |
| Organization | THE RED USERS |
| Duration | 1 month, remote (starting 20-11-2024) |
| Status | [SELF-REPORTED] — no certificate or artifact found; listed by user |

**Safer phrasing:**

- “Cyber Security Intern at THE RED USERS (remote, 1 month, Nov 2024).”

---

## 5. Technical Skills Matrix

**Level definitions**

- **Strong** — used to design, build, and test a nontrivial system; can explain tradeoffs and failure modes.
- **Working** — used in a real project or repeated CTF work; may need references for details.
- **Exposure** — coursework, tutorials, or light use; do not present as proficiency.
- **Unverified** — appears only in the resume; no supporting evidence found.

### 5.1 Languages and general engineering

| Skill | Level | Evidence / notes |
|---|---|---|
| Python | **Strong** | MCP Sentinel, TRENCH-IDS, FedShield-CTI, HT-Manager, SPIDER, BAT, ACADIP, A3DL |
| TypeScript | **Working** | Portfolio, HackerTroupe website, Groundwork, Agentic Job Application Tool |
| JavaScript | **Working** | Portfolio/website/game projects; React/Vite |
| SQL | **Working** | PostgreSQL schemas/queries in HT-Manager, ACADIP, nezu; SQLite in Groundwork/A3DL |
| Bash | **Working** | Shell scripts, CTF work, WSL/Anvil integration; MCP Sentinel’s POSIX-shell tests are skipped on Windows |
| C | **Working / exposure** | Coursework, CTF pwn, BAT analyzes C memory bugs; not a C application developer |
| C++ | **Exposure** | Coursework/CTF only; no project evidence |
| Go | **Unverified** | Resume only; no Go repository or module found in reviewed sources |
| Java | **Exposure** | OOPS coursework |
| LaTeX | **Working** | Resume, FedShield paper draft, TRENCH technical supplement |

### 5.1a Domain expertise

| Domain | Level | Evidence / notes |
|---|---|---|
| Forensics | **Working** | Autopsy for beginners tutorial (blog); CTF forensics writeups; Nmap/Autopsy toolkit |
| Reverse Engineering | **Working** | ImaginaryCTF rev/pwn solves, SPIDER, Ghidra/radare2/IDA |
| AI Security | **Working** | FedShield-CTI, TRENCH-IDS, A3DL (adversarial ML), MCP Sentinel agent security; Security-For-AI and AI-For-Security focus from E3 onward |
| Web Exploitation | **Working** | CTF writeups, PortSwigger Web LLM walkthrough; Burp Suite, SQLMap; not professional pentest |

### 5.2 Application and AI security

| Skill | Level | Evidence / notes |
|---|---|---|
| Interprocedural taint analysis | **Strong** | MCP Sentinel AST-based engine across files/call chains |
| SAST / SCA | **Strong** | MCP Sentinel scanner, supply-chain SBOM, pip-audit, license classification |
| MCP / agent security | **Strong** | MCP Sentinel: vulnerable fixture, scanner, runtime proxy, threat model |
| Runtime policy enforcement | **Strong** | MCP Sentinel fail-closed YAML proxy, host/path/SQL containment, rate limiting |
| Prompt-injection detection | **Working** | MCP Sentinel output-side detector; regex heuristics, not a classifier |
| Web/API exploitation | **Working** | CTF writeups, PortSwigger Web LLM walkthrough; not professional pentest |
| SQL injection / XSS / SSRF / deserialization | **Working** | MCP Sentinel rules; CTF writeups; no formal pentest report |
| Reverse engineering | **Working** | ImaginaryCTF rev/pwn solves, SPIDER, Ghidra/radare2/IDA |
| Binary analysis | **Working** | SPIDER multi-agent RE, BAT C memory-bug scanner |
| Cryptanalysis | **Exposure / working** | CTF crypto; RSA and AES-CBC padding-oracle claims are resume-only |
| Forensics | **Working** | Autopsy tutorial (blog), CTF forensics writeups; not a professional forensics role |
| OSINT | **Working** | SWIMMER OSINT CTF 2026 writeup; CTF team operations |
| Threat modeling | **Working** | MCP Sentinel `THREAT_MODEL.md` (STRIDE, OWASP Top 10, OWASP LLM, MITRE ATT&CK) |
| Detection engineering | **Working** | FedShield-CTI and TRENCH-IDS IDS experiments; ACADIP detection engine |
| Cloud security | **Exposure** | ACADIP simulates cloud attacks; no cloud security role/certification |
| Privacy engineering | **Exposure / legacy** | FedShield PSI/SecAgg+ code exists, but the final paper excludes it |
| Blockchain audit | **Exposure / legacy** | FedShield `AuditChain.sol`/Foundry code exists, but the final paper excludes it |

### 5.3 AI / machine learning

| Skill | Level | Evidence / notes |
|---|---|---|
| PyTorch | **Strong** | FedShield-CTI, TRENCH-IDS, A3DL |
| PyTorch Geometric | **Strong** | FedShield-CTI (`HeteroData`, `to_hetero`, GATv2), TRENCH-IDS |
| Heterogeneous GNNs | **Strong** | FedShield-CTI 2-layer HeteroGATv2; TRENCH 5-node/11-relation HeteroGNN |
| Federated learning | **Working** | FedShield-CTI; final paper evaluates FedAvg only |
| Flower | **Working** | FedShield internship pipeline (Flower 1.31) |
| FedProx | **Exposure / legacy** | FedShield code/tests; excluded from final paper |
| SecAgg+ | **Exposure / legacy** | FedShield code; excluded from final paper |
| Differential privacy | **Exposure** | FedShield legacy/related work; excluded from final paper |
| Continual learning | **Strong** | TRENCH-IDS: 6 tasks, replay, EWC/TRD baselines |
| GNNExplainer / SHAP | **Exposure / legacy** | FedShield code; excluded from final paper |
| LLM agents / RAG | **Working** | Agentic Job Application Tool, Groundwork, SPIDER, High-Spec |
| Adversarial ML | **Working** | A3DL: FGSM/PGD, detection, defenses, CIFAR-10/MNIST |
| Evaluation and statistics | **Strong** | FedShield paired t-test/CIs/Wilcoxon; TRENCH 3-seed comparisons |

### 5.4 Systems, infrastructure, and tools

| Skill | Level | Evidence / notes |
|---|---|---|
| Docker | **Strong** | HT-Manager, MCP Sentinel, ACADIP, nezu, SPIDER |
| Docker Compose | **Strong** | HT-Manager, ACADIP, nezu |
| PostgreSQL | **Strong** | HT-Manager (source of truth), ACADIP, nezu |
| FastAPI | **Strong** | MCP Sentinel proxy metrics, ACADIP, A3DL, nezu |
| GitHub Actions | **Strong** | MCP Sentinel CI (lint/typecheck/test/SARIF/supply-chain/gitleaks); HT-Manager CI |
| Prometheus | **Working** | MCP Sentinel `/metrics` and dashboard |
| Neo4j | **Working** | nezu Phase 1 graph service; ACADIP graph adapter |
| Redis / Celery | **Working** | ACADIP async workflows; nezu healthchecks |
| SQLite | **Working** | Groundwork vector store; A3DL experiment history |
| Linux | **Working** | CTF tooling, WSL/Anvil, Docker containers; not sysadmin-level |
| Cloudflare Pages | **Working** | HackerTroupe website deployment |
| React / Vite | **Working** | HackerTroupe website, portfolio, ACADIP/A3DL dashboards |
| Git | **Strong** | All projects; commit-level evidence |
| Azure | **Exposure** | HT-Manager has Azure VM deployment notes; no confirmed live deployment |
| Kubernetes | **Unverified** | Resume only; no manifest/cluster evidence found |
| GCP | **Unverified** | Resume only; no project evidence found |
| Burp Suite | **Working** | Web/CTF work, PortSwigger Web LLM walkthrough; Udemy web automation/scraping + SQLMap certifications |
| SQLMap | **Working** | Udemy “SQLMap From Scratch for Ethical Hackers” certification (25-12-2024) |
| Nmap / Metasploit / Hydra | **Working** | Udemy certifications: Metasploit from Scratch (1-12-2024), Become a Hydra Expert (30-11-2024); CTF use |
| Ghidra | **Working** | SPIDER decompilation; reverse-engineering CTFs |
| IDA | **Working** | User-confirmed reverse engineering tool; CTF use |
| Autopsy | **Working** | Autopsy for beginners tutorial (blog); CTF forensics |
| GDB / pwntools | **Working** | CTF pwn solves; SPIDER dynamic analysis |
| Z3 | **Exposure** | SPIDER branch-feasibility checking |
| Foundry / Anvil / Web3.py | **Exposure / legacy** | FedShield audit code; excluded from final paper |

### Skills that should not be presented as strengths without confirmation

- Go
- Kubernetes
- GCP
- IDA / Metasploit / Hydra / Nmap **at a professional level** — Udemy certifications exist but no professional/artifact evidence beyond coursework/CTF
- Differential privacy, SecAgg+, PSI, on-chain audit, GNNExplainer/SHAP as **final FedShield results**
- “Production” cloud deployment experience

---

## 6. Achievements

### 6.1 Self-reported awards and placements

No certificate, scoreboard export, or event page was found for these. They may be true; treat them as **self-reported** until evidence is supplied.

| Claim | Scope | Status | Notes |
|---|---|---|---|
| Top 5 Finalist — OpenHack ’25, IISc Bangalore | Individual/team unknown | [SELF-REPORTED] | No artifact found |
| 1st — Eve Spark ’25, RGUKT Nuzvid AI Hackathon | Individual/team unknown | [SELF-REPORTED] | No artifact found |
| 2nd — CRACK-IN 1.0, CyberHive / GGITS | Individual/team unknown | [SELF-REPORTED] | No artifact found |
| 13th — CyberTEA 3.0, IIIT Sri City | Individual/team unknown | [SELF-REPORTED] | No artifact found |
| 20th — Hacker’s Gambit 2025 | Individual/team unknown | [SELF-REPORTED] | No artifact found |
| 37th — IIT Madras CTF | Individual/team unknown | [SELF-REPORTED] | Date range [12-25] |
| 98th out of 843 — Idek CTF 2025 | Individual/team unknown | [SELF-REPORTED] | Date 24-3-2025 |
| 58th — Blitz CTF 2025 | Individual/team unknown | [SELF-REPORTED] | Date 24-3-2025 |
| Participated — TsukuCTF 2025 | Individual/team unknown | [SELF-REPORTED] | Date 4-5-2025; no rank listed |
| 152nd — WolvSec CTF 2025 | Individual/team unknown | [SELF-REPORTED] | Date 24-3-2025 |
| 153rd — HackIM CTF 2024 | Individual/team unknown | [SELF-REPORTED] | Date 2-2-2025 |
| 61st (ALL) / 37th (Competitive) — USC CTF 2024 | Individual/team unknown | [SELF-REPORTED] | Date 7-11-2024 |
| 353rd — DEADFACE CTF 2024 | Individual/team unknown | [SELF-REPORTED] | Date 19-10-2024 |
| Participated — CyGenix CTF 2024 | Individual/team unknown | [SELF-REPORTED] | No rank listed |
| 254th out of 920 — TFC CTF 2024 | Individual/team unknown | [SELF-REPORTED] | No date listed |
| 261st out of 1457 — ImaginaryCTF 2024 | Individual/team unknown | [SELF-REPORTED] | No date listed |
| 149th — ShunyaCTF Aarambha 2024 by nCreeps | Individual/team unknown | [SELF-REPORTED] | Date 7-4-24 |
| 7th — gaslightCTF 2026 | Individual/team unknown | [SELF-REPORTED] | Blog confirms participation, not placement |

### 6.2 Verified team-level results

These are **HackerTroupe** results, not individual claims. Use them only with team attribution.

| Result | Evidence | Status |
|---|---|---|
| CTFtime 2025: 985 global / 79 India; 63.52 rating points | CTFtime API team 382929 | [VERIFIED] |
| CTFtime 2026: country place 100 (as of 1 Nov 2026) | CTFtime API team 382929 | [VERIFIED] |
| 54 CTFtime-listed team events across 2025–2026 | CTFtime team page (47 in 2025, 7 in 2026) | [VERIFIED] |
| ImaginaryCTF 2025: team 215th, 1500 points | HackerTroupe `team-summary.md` | [VERIFIED] |
| ImaginaryCTF 2025: Uday solved 8 challenges (misc, pwn, rev) | HackerTroupe `team-summary.md` | [VERIFIED] |
| picoCTF 2026: Top 7% worldwide (370/5000+ teams), 66/70 challenges | HackerTroupe website `operations.ts` | [PARTIAL — team-level; personal participation unconfirmed] |
| CryptoNite CTF 2026: 28th globally, 21/23 challenges | HackerTroupe website `operations.ts` | [PARTIAL — team-level; personal participation unconfirmed] |

### 6.3 Achievement claim guidance

- Use self-reported CTF placements only if you are comfortable defending them; they are currently self-reported.
- If asked for proof, be ready to provide certificates, scoreboard links, or team confirmation.
- Do not convert team results into individual placements. Say “HackerTroupe placed …” or “team result,” not “I placed …” unless you have individual evidence.
- Do not claim “50+ competitions” as a personal count. The verified team count is 54 CTFtime events across 2025–2026.

---

## 7. Certifications and Training

| Credential | Status | Evidence | Guidance |
|---|---|---|---|
| ISC2 Certified in Cybersecurity (CC) | [USER-CONFIRMED] | Uday confirmed completion 2026-11-01; credential ID, issue date, and verification URL still need to be recorded | List as certified; add the credential ID/date when available |
| TryHackMe — Top 6% | [USER-CONFIRMED] | Uday confirmed 2026-11-01; profile snapshot not recorded | This is a platform ranking, not a certification; phrase it as “TryHackMe Top 6% ranking” |
| Mastercard — Cybersecurity on Forage | [SELF-REPORTED] | Listed by user; date 31-3-24; no certificate file found | Forage-style simulation; list as “job simulation,” not employment |
| JPMorgan Chase & Co. — Cybersecurity Job Simulation | [USER-CONFIRMED] | Uday confirmed completion 2026-11-01; certificate file not recorded; date 28-9-24 | Forage-style simulation; list as “job simulation,” not employment |
| Security Blue Team — Introduction to OSINT | [USER-CONFIRMED] | Uday confirmed completion 2026-11-01; certificate file not recorded; date 1-8-24 | List as completed training |
| Security Blue Team — Introduction to Network Analysis | [USER-CONFIRMED] | Uday confirmed completion 2026-11-01; certificate file not recorded; date 1-8-24 | List as completed training |
| Security Blue Team — Introduction to Dark Web Operations | [USER-CONFIRMED] | Uday confirmed completion 2026-11-01; certificate file not recorded; date 1-8-24 | List as completed training |
| Udemy — SQLMap From Scratch for Ethical Hackers | [SELF-REPORTED] | Listed by user; date 25-12-2024; no certificate file found | List as course completion |
| Udemy — Metasploit from Scratch: Beginner to Professional | [SELF-REPORTED] | Listed by user; date 1-12-2024; no certificate file found | List as course completion |
| Udemy — Become a Hydra Expert: Advanced Brute Forcing Techniques | [SELF-REPORTED] | Listed by user; date 30-11-2024; no certificate file found | List as course completion |
| Udemy — Bash Shell Scripting Bootcamp: 10 Project-Based Learnings | [SELF-REPORTED] | Listed by user; date 23-7-2024; no certificate file found | List as course completion |
| Udemy — Web Automation and Scraping using Python | [SELF-REPORTED] | Listed by user; date 9-5-24; no certificate file found | List as course completion |
| EdX — Linux Commands & Shell Scripting | [SELF-REPORTED] | Listed by user; date 20-05-24; no certificate file found | List as course completion |
| NPTEL CS161 — Internet of Things | [PENDING] | Exam hall ticket dated 28 Oct 2026 | Do not list as completed until results are available |
| NPTEL CS171 — Large Language Models | [PENDING] | Exam hall ticket dated 28 Oct 2026 | Do not list as completed until results are available |

### Certification guidance

- ISC2 CC is confirmed completed; still record the credential ID and issue date in this file when convenient.
- Do not write “TryHackMe Top 6%” as a certification; it is a ranking.
- Do not write “JPMorgan Chase internship”; it is a job simulation.
- Do not write “Mastercard internship”; it is a Forage-style job simulation.
- Udemy and EdX items are course completions without verified certificate files; list as “coursework” or “training.”
- NPTEL CS161 and CS171 are pending; do not list them as completed.

---

## 8. Research, Writing, and Public Work

### Research projects

| Project | Role | Output | Status |
|---|---|---|---|
| FedShield-CTI | Integration Lead, CTI Graph (C1); team member | Internship report (July 2026); manuscript draft targeting ICDCN 2027; frozen `paper-finalization-v1` artifacts | [PARTIAL] — draft, not accepted/published |
| TRENCH-IDS | Sole author/developer | Benchmark, technical supplement, frozen `v1.0.0-experiments` code | [VERIFIED] — research project, not peer-reviewed |
| MCP Sentinel | Sole developer | Open-source security tool, v0.1.0, 176 tests | [VERIFIED] |
| HT-Manager | Sole developer | v1.0 Discord operations platform | [VERIFIED] |

### Writing

- **Security blog:** https://cyb3r-bo1.github.io
  - 17 posts total (March 2025 – October 2026).
  - 14 CTF/security writeups, including WolvCTF 2025, TsukuCTF 2025, picoGym Forensics, ImaginaryCTF 2025, PortSwigger Web LLM, SWIMMER OSINT 2026, KnightCTF 2026, 0xL4ugh CTF v5 2026, BITSCTF 2026, picoCTF 2026, CloudSEK CTF 2026, scriptCTF 2026, gaslightCTF 2026, and RSTCON CTF 2026.
  - 2 tutorials: Autopsy for beginners; Kali Linux on VirtualBox.
  - 1 welcome post.
- **HackerTroupe CTF writeups:** ImaginaryCTF 2025 team summary and challenge writeups; Uday contributed 8 solves (misc, pwn, rev).

### Talks / publications

- No conference talks, peer-reviewed publications, or journal articles were found.
- FedShield-CTI manuscript is a draft package; do not claim acceptance or publication.
- TRENCH-IDS has a technical supplement (`TRENCH-IDS_Technical_Supplement_FINAL.tex`) but is not a peer-reviewed publication.

### Others / Extracurricular

| Activity | Role | Details | Status |
|---|---|---|---|
| CRACCON 2025 | Graphic Designer | Cybersecurity conference by CRAC-Learning | [SELF-REPORTED] — listed by user |
| Hackers Meetup Hyderabad | Attendee | January 25th 2025 | [SELF-REPORTED] — listed by user |
| Null Meetup Hyderabad | Attendee | January 24th 2025 | [SELF-REPORTED] — listed by user |
| Automated Web Scraper | Builder | Python script using Beautiful Soup and Selenium; scrapes daily newspaper from New York Times E-Paper | [SELF-REPORTED] — listed by user |
| Bug Bounty | Independent | Specialization not yet chosen; domains include Forensics, Reverse Engineering, AI Security, Web Exploitation | [SELF-REPORTED] — listed by user |

---

## 9. Links and Profiles

| Profile | URL | Use |
|---|---|---|
| Personal GitHub | https://github.com/UdayCherri | Portfolio, web projects, general profile |
| Security GitHub | https://github.com/CYB3R-BO1 | MCP Sentinel, TRENCH-IDS, security projects |
| Team GitHub | https://github.com/HackerTroupe | HT-Manager, website, CTF writeups |
| LinkedIn | https://linkedin.com/in/uday-kiran-cherri | Professional profile |
| Portfolio | https://udaycherri.github.io | Case studies, profile |
| Security blog | https://cyb3r-bo1.github.io | CTF/security writing |
| CTFtime team | https://ctftime.org/team/382929 | Team results/ranking |

---

## 10. Missing or Conflicting Information

### Resolved on 2026-11-02 (user confirmation)

| Item | Resolution |
|---|---|
| Location | **India — open to relocation.** The master template still says Hyderabad; change this only in tailored copies. |
| HackerTroupe title/dates | **Founder & 2025 CTF Team Lead.** No formal title beyond 2025 is claimed. |
| Team size | **20+ at its peak**; current public listings show 9 (website) and 13 (CTFtime). |
| 50+ competitions | **Team-level claim only**; 54 CTFtime-listed events across 2025–2026. Do not claim personal participation in all of them. |
| 50% setup-time reduction | **Removed** — no measurement exists. Describe the automation only. |
| Certifications completed | ISC2 CC, TryHackMe Top 6%, JPMorgan Chase simulation, Security Blue Team (OSINT/Network Analysis/Dark Web Operations), Mastercard Forage Cybersecurity — confirmed by user. Credential IDs and issue dates still need to be recorded. |
| Udemy/EdX coursework | SQLMap, Metasploit, Hydra, Bash Scripting, Web Automation/Scraping, Linux Commands — listed by user; certificate files not found. List as coursework/training. |
| Domains | Forensics, Reverse Engineering, AI Security, Web Exploitation — user-confirmed focus areas. |
| Tools | Burp Suite, Ghidra, IDA, Nmap, Autopsy, Hydra, Metasploit, SQLMap — user-confirmed toolkit. |
| Experience domains | Forensics (E1S2), Cybersecurity focus finalized (E1S2), HackerTroupe founder + RE/pwn role (E2), AI Security focus from E3, bug bounty ongoing. |
| Extracurriculars | CRACCON 2025 graphic designer; Hackers Meetup Hyderabad (25 Jan 2025); Null Meetup Hyderabad (24 Jan 2025); Automated Web Scraper (Beautiful Soup + Selenium, NYT E-Paper). |

### Still open — high priority

1. **CGPA/GPA** — Not found. Include only if strong and verifiable.
2. **Go / Kubernetes / GCP** — Where were these used? If only coursework/exposure, remove them from “skills” or label them as exposure.
3. **FedShield manuscript status** — Was it submitted? To which venue? Is “manuscript in preparation” accurate?
4. **Achievement evidence** — Can you provide certificates, scoreboard links, or team confirmation for the CTF placements? (Now includes CRACK-IN 2nd, CyberTEA 13th, Hacker’s Gambit 20th, IIT Madras CTF 37th, Idek CTF 98th/843, Blitz CTF 58th, WolvSec CTF 152nd, HackIM CTF 153rd, USC CTF 61st ALL/37th Competitive, DEADFACE CTF 353rd, TFC CTF 254th/920, ImaginaryCTF 2024 261st/1457, ShunyaCTF Aarambha 149th, plus OpenHack Top 5 Finalist, Eve Spark 1st, gaslightCTF 2026 7th.)

### Still open — medium priority

5. **FedShield legacy results** — Keep any internship-phase PSI/SecAgg+/audit work as “internship system work,” or omit it entirely? It is not part of the final paper.
6. **Secondary projects** — Which of SPIDER, BAT, ACADIP, A3DL, High-Spec, nezu, Groundwork, and the Agentic Job Application Tool should appear in tailored resumes?
7. **Credential details** — Issue dates and credential IDs for ISC2 CC, TryHackMe, JPMorgan Chase, Security Blue Team, Mastercard Forage, Udemy courses, EdX course.
8. **Bug bounty specialization** — User says “not yet chosen”; do not list a specialization on resumes.

### Still open — low priority

9. **Preferred name on resumes** — “Uday Kiran Cherri” vs “Uday Cherri.”
10. **Work authorization** — Not stated; confirm if applications ask. Relocation is confirmed.
11. **Current availability** — Internship vs full-time; exact start date.

---

## 11. Source Registry

| Source | Path / URL | What it supports |
|---|---|---|
| Resume template | `.opencode/skills/resume-tailor/resume-template.tex` | Existing claims, contact details, layout; not a source of truth |
| Existing project knowledge base | `.opencode/skills/resume-tailor/project.md` | Prior project claims; many placeholders/legacy claims |
| Skill instructions | `.opencode/skills/resume-tailor/SKILL.md` | Accuracy rules and output conventions |
| MCP Sentinel README | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\README.md` | Architecture, features, 176 tests, CI, limitations |
| MCP Sentinel WRITEUP | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\WRITEUP.md` | Design decisions, tradeoffs, real bugs |
| MCP Sentinel CHANGELOG | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\CHANGELOG.md` | v0.1.0 history, fixes, 169-test initial release |
| MCP Sentinel tests | `python -m pytest -q` (2026-11-01) | 176 passed, 2 skipped |
| FedShield README | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\README.md` | Final frozen protocol, results, exclusions, limitations |
| FedShield results | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\results\paper\comparison.json` | Exact paired statistics, per-seed values, provenance |
| FedShield paper README | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\paper\README.md` | Final status; superseded drafts list |
| FedShield internship summary | `C:\Users\cherr\Documents\PROJECTS\summer-internship\fedshield-cti\PROJECT_SUMMARY.md` | Team roles, internship dates, legacy claims |
| HT-Manager README | `C:\Users\cherr\Documents\PROJECTS\HT-Manager\README.md` | 19 commands, architecture, deployment notes, license |
| HT-Manager git history | `git log` in repo | 33 commits, Aug 4–21 2026, two identities |
| TRENCH README | `C:\Users\cherr\Documents\PROJECTS\TRENCH-IDS_research\old\README.md` | Headline results, 373-test claim, status |
| TRENCH metrics | `C:\Users\cherr\Documents\PROJECTS\TRENCH-IDS_research\old\project-metrics.md` | Dataset scale, task design, results, 372-test record |
| HackerTroupe members | `C:\Users\cherr\Documents\HackerTroupe\Website\src\data\members.ts` | Uday alias, 2025 leader, 9 listed members |
| HackerTroupe operations | `C:\Users\cherr\Documents\HackerTroupe\Website\src\data\operations.ts` | picoCTF/CryptoNite team results |
| HackerTroupe website | `C:\Users\cherr\Documents\HackerTroupe\Website\README.md` | Stack, deployment |
| HackerTroupe CTF writeups | `C:\Users\cherr\Documents\HackerTroupe\CTF-Writeups\ImaginaryCTF-2025\team-summary.md` | ImaginaryCTF 2025 team rank and Uday’s 8 solves |
| Portfolio identity | `C:\Users\cherr\Documents\UdayCherri\udaycherri.github.io\src\app\data\core.ts` | Location, education, availability, aliases |
| Blog posts | `C:\Users\cherr\Documents\CYB3R_BO1\cyb3r-bo1.github.io\_posts\` | 17 posts, CTF writeups and tutorials |
| CTFtime team API | `https://ctftime.org/api/v1/teams/382929/` | 2025/2026 ratings |
| CTFtime team page | `https://ctftime.org/team/382929` | 54 events, current members |
| GitHub org API | `https://api.github.com/orgs/HackerTroupe` | Org created 2025-04-30 |
| GitHub repos API | `https://api.github.com/users/CYB3R-BO1/repos` | Secondary project descriptions/dates |
| Public repo READMEs | SPIDER, BAT, ACADIP, A3DL, High-Spec, nezu | Secondary project tech stacks |
| Groundwork README | `C:\Users\cherr\Documents\UdayCherri\groundwork\README.md` | Local-first RAG, citation enforcement |
| NPTEL hall tickets | `C:\Users\cherr\Downloads\NOC26CS161S1783608024.pdf`, `NOC26CS171S1883608024.pdf` | Pending exams, not completed certificates |
| User confirmation (2026-11-01) | Conversation | Location/relocation, HackerTroupe founding and 2025 leadership, 20+ peak team size, team-level competition count, removal of the 50% setup claim, completed certifications |
| User confirmation (2026-11-02) | Conversation | Domains (Forensics, RE, AI Security, Web Exploitation), tools (Burp, Ghidra, IDA, Nmap, Autopsy, Hydra, Metasploit, SQLMap), THE RED USERS internship, Udemy/EdX/Mastercard coursework, CRACCON graphic design, meetups, web scraper, bug bounty, CTF placements list |

---

## 12. Change Log

| Date | Change |
|---|---|
| 2026-11-01 | Rebuilt profile from repositories, internship report, portfolio, CTFtime, GitHub, and live test runs. Added confidence labels, skills evidence matrix, verified vs self-reported achievements, certification gaps, and source registry. |
| 2026-11-01 | Applied user confirmations: location/relocation, HackerTroupe founder + 2025 lead, 20+ peak team size, team-level competition count, removed the 50% setup-time claim, confirmed ISC2 CC / TryHackMe / JPMorgan / Security Blue Team completions. |
| 2026-11-02 | Integrated detailed user background: domains (Forensics, RE, AI Security, Web Exploitation), toolkit (Burp, Ghidra, IDA, Nmap, Autopsy, Hydra, Metasploit, SQLMap), THE RED USERS internship, Udemy/EdX/Mastercard coursework, CRACCON 2025 graphic design, meetups, web scraper project, bug bounty, full CTF placement list, Others/Extracurricular section. |
