# Project Knowledge Base

> Primary evidence source for project-related resume claims.
> Last updated: 2026-11-01
>
> **How to use this file**
> - Every numerical claim below is tied to a repository, report, or live re-run. Do not round, relabel, or transfer a metric to a different project.
> - `career-profile.md` holds identity, education, experience, skills, achievements, and certifications.
> - `resume-template.tex` is a layout/reference file, not a source of truth. Do not overwrite it.
> - Confidence labels:
>   - **[VERIFIED]** — direct artifact or live re-run.
>   - **[PARTIAL]** — artifact exists, but scope/attribution needs care.
>   - **[LEGACY]** — real earlier-phase work, but superseded or outside the final paper.
>   - **[SELF-REPORTED]** — resume/portfolio only.
>   - **[DO NOT USE]** — contradicted, unsupported, or misleading.
> - Never turn exposure into proficiency. Never claim a team result as individual work without confirmed contribution.

---

## Quick Index

| # | Project | Type | Dates | Role | Status | Strongest verified result |
|---|---|---|---|---|---|---|
| 1 | MCP Sentinel | Independent security tool | Aug – Oct 2026 | Sole developer | v0.1.0 + hardening | 176 tests pass, 2 skipped; 5 components; 9 vulnerability classes |
| 2 | FedShield-CTI | Team research / internship | May – Nov 2026 | Integration Lead, CTI Graph (C1) | Frozen `paper-finalization-v1` | Org-mean F1 0.6619 → 0.8020 (+0.1401, p = 0.00446) |
| 3 | HT-Manager | Team project, effectively solo | Aug 2026 | Sole developer | v1.0; Docker Compose package | 19 slash commands; 33 commits; layered Python/Postgres architecture |
| 4 | TRENCH-IDS | Independent research | Jul – Sep 2026 | Sole author/developer | Frozen `v1.0.0-experiments` | Forgetting 0.081 ± 0.008; accuracy 0.902 ± 0.005 (3 seeds) |
| 5 | Secondary projects | Independent / team | 2025 – 2026 | Various | Prototypes / tools | SPIDER, BAT, ACADIP, A3DL, nezu, Groundwork, Agentic tool, websites |

---

# 1. MCP Sentinel — Security Scanner & Runtime Guardrail

## Metadata

| Field | Value |
|---|---|
| Type | Independent project |
| Role | Sole developer/designer |
| Repository | https://github.com/CYB3R-BO1/MCP-Sentinel |
| Old URL | https://github.com/CYB3R-BO1/AppSec-Project-1 (301 redirects to MCP-Sentinel) |
| Language | Python 3.10+ |
| License | MIT |
| Dates | 2 August – 2 October 2026 |
| Commits | 38 (all `CYB3R-BO1`) |
| Status | v0.1.0 released 3 August 2026; V1 hardening in progress |
| Verification | `python -m pytest -q` on 1 November 2026: **176 passed, 2 skipped** |

## Problem

MCP servers give an LLM agent a set of tools — read a file, run a query, fetch a URL, execute a command — and then trust the model’s judgment about when to call them. That trust boundary creates three connected problems:

1. **Classic injection bugs with a new caller.** A tool that builds SQL with an f-string or shells out with `shell=True` is exploitable when the argument is attacker-influenced — and for a tool-calling agent, “attacker-influenced” includes anything the model read from the internet.
2. **Prompt injection as a delivery mechanism.** Fetched content is fed back into the model’s context. A naive agent loop can follow embedded instructions and chain a read-only tool into exfiltration through a second tool call.
3. **Excessive agency.** A tool scoped to `fs:read:*` or `net:http:*` turns a contained bug into an unbounded one.

MCP Sentinel treats this as one problem: find vulnerabilities statically (scanner), understand them as a system (threat model), and contain them at runtime (proxy).

## Architecture

Five independently runnable sub-projects:

| # | Component | What it does |
|---|---|---|
| 1 | `vulnerable_target` | Deliberately vulnerable 4-tool MCP server + scripted (non-LLM) agent; the fixture used by scanner/proxy tests |
| 2 | `scanner` + `taxonomy` | AST-based interprocedural taint analysis (source → cross-file propagation → sink) + structural rules; terminal/JSON/SARIF output |
| 3 | `supply_chain` | Hand-rolled CycloneDX 1.5 SBOM, `pip-audit`-backed dependency scan, license classification |
| 4 | `proxy` | Runtime guardrail: fail-closed YAML policy, per-tool containment, output-side prompt-injection detection, rate limiting, audit logging, Prometheus metrics/dashboard, dry-run/replay |
| 5 | `.github/workflows/ci.yml` | Lint, typecheck, test, scanner self-scan (SARIF → code scanning), supply-chain, secret scan |

Data flow:

```text
MCP server source ──▶ scanner (taint engine + structural rules + supply chain) ──▶ findings ──▶ SARIF ──▶ GitHub code scanning

AI agent ──tool call──▶ mcp-sentinel-proxy
                         ├─ resolve policy for this tool
                         ├─ rate limit
                         ├─ containment (host allowlist / path prefix / readonly-SQL)
                         ├─ execute the real tool ──▶ real MCP server
                         ├─ scan output for prompt injection
                         └─ audit log + Prometheus metrics
```

## What I Built

### Static analysis

- AST-based interprocedural taint engine that traces a tainted value from a tool parameter through a helper function in a **different file** to a sink.
- Four taint classes with full call-chain traces:
  - Command injection (`MCP-SENT-005`)
  - SQL injection (`MCP-SENT-004`)
  - Path traversal (`MCP-SENT-003`)
  - SSRF (`MCP-SENT-002`)
- Structural checks:
  - Excessive tool permission scopes (`MCP-SENT-001`)
  - Missing rate limiting/auth (`MCP-SENT-006`)
  - Prompt-injection-prone tool descriptions (`MCP-SENT-007`)
- Runtime prompt-injection detector (`MCP-SENT-008/009`).
- Nine vulnerability classes mapped to STRIDE, OWASP Top 10, OWASP LLM Top 10, and MITRE ATT&CK in `THREAT_MODEL.md`.
- Terminal, JSON, and SARIF output.

### Runtime security

- Fail-closed YAML policy-as-code: any tool not listed is denied.
- Per-tool containment keyed off argument values:
  - host allowlist (SSRF)
  - path-prefix allowlist with segment-aware traversal blocking
  - readonly-SQL heuristic
- Output-side prompt-injection detection (not just input).
- Sliding-window rate limiting.
- Structured JSONL audit log.
- Prometheus `/metrics` and an HTML `/dashboard`.
- Dry-run mode (report what would be blocked without withholding output).
- Replay mode (re-evaluate captured traffic against a changed policy using real historical timestamps, without re-executing tools).
- Real stdio MCP server (`mcp-sentinel-proxy run`) in front of the vulnerable target’s four tools.

### Supply chain

- CycloneDX 1.5 SBOM generation.
- `pip-audit`-backed dependency vulnerability scan.
- License classification with word-boundary matching (permissive/copyleft/unknown).
- Deliberate scope boundary: audits the **current interpreter environment**, not an arbitrary target’s resolved dependency graph.

### CI/CD

- `ruff` lint, `mypy` typecheck, `pytest`.
- Scanner self-scan with SARIF upload to GitHub code scanning; merge gate on `--fail-on critical`.
- Supply-chain job with `--fail-on-vulnerabilities`.
- `gitleaks` secret scan.
- Per-job timeouts; no advisory allowlist silencing the gate.

## Results

| Result | Value | Source |
|---|---|---|
| Test suite | **176 passed, 2 skipped** (178 collected) | Live re-run, 1 Nov 2026; README |
| Vulnerable fixture findings | 10 findings: 2 critical, 2 high, 6 medium | README example output |
| SBOM | 78 components | README example output |
| License classification | 36 permissive, 2 copyleft, 40 unknown | README example output |
| Dependency audit example | 15 vulnerabilities across 2 of 78 dependencies (bootstrap `pip`/`setuptools`, not runtime deps) | README example output |
| Commits | 38 | `git rev-list --count HEAD` |
| Vulnerability classes | 9 | CHANGELOG, taxonomy registry |

### Real bugs found and fixed

These are useful interview evidence because they show adversarial review, not just feature work:

1. **Path-prefix bypass** — `str.startswith("sandbox/files")` allowed `sandbox/files-evil/`; fixed with segment-aware comparison.
2. **Protocol-relative SSRF bypass** — host check gated on `"://" in value`, so `//evil.com/x` skipped containment; fixed.
3. **Stored XSS in dashboard** — tool names were interpolated into HTML unescaped; fixed.
4. **Wrong-environment pip-audit** — `shutil.which("pip-audit")` could audit a different Python installation; fixed to `sys.executable -m pip_audit`.
5. **Fail-open on unregistered executor** — policy-allowed tool with no executor raised a bare `KeyError` with no audit record; now denied fail-closed as `MCP-SENT-001`.
6. **Dry-run metric miscount** — dry-run denials were counted as policy denials though nothing was blocked; fixed.
7. **Replay abort on malformed line** — one bad audit-log line aborted the whole replay; now skipped with a warning.
8. **Metrics-port type bug** — `--metrics-port` parsed as `str` while the stdio parser expected `int`; fixed.

## Technical Decisions and Tradeoffs

- **Scripted agent instead of a live LLM.** Makes prompt-injection chaining deterministic and CI-safe with no API key. Limitation: does not prove a real LLM would fall for the planted instruction.
- **Name-matching cross-file resolution instead of a full import graph.** Proves interprocedural tracing without building relative/absolute import resolution, re-exports, star imports, and `__init__.py` aggregation. Limitation: same-named functions in two files can confuse it.
- **Regex heuristics for prompt injection and readonly SQL.** Deliberate choice to prove the end-to-end pipeline; a sufficiently adversarial payload can evade either. Swapping in a stronger detector would not change the architecture.
- **In-process tool execution instead of raw JSON-RPC passthrough.** Still a real stdio MCP server with real enforcement, without re-implementing MCP’s wire protocol a second time.
- **Supply-chain checks reflect the current environment.** Auditing an arbitrary target would require installing its dependencies into an isolated environment; out of scope.
- **`--fail-on critical`, not `--fail-on high`, for the self-scan.** The scanner flags operator-controlled CLI paths as high findings because it has no trust-boundary model for local CLI flags versus remote tool arguments. Reviewed, not suppressed; narrower gate plus full SARIF visibility.

## Limitations

- Taint resolution is name-based, not import-graph-based.
- Prompt-injection and readonly-SQL checks are regex heuristics, not parsers/classifiers.
- The demo agent is scripted, not a live LLM.
- Supply-chain audit covers the current interpreter environment, not an arbitrary target.
- Self-scan gate is critical-only; HIGH findings are reviewed, not automatically blocking.
- No measured detection accuracy or false-positive rate on a benchmark corpus. The 10-finding fixture output is a demo, not an accuracy benchmark.
- `169 tests` refers to the v0.1.0 release; the current suite is 176 passed, 2 skipped.

## Resume-Ready Bullets

Use only the bullets that fit the target role.

- “Built **MCP Sentinel**, a five-component security scanner and runtime guardrail for MCP servers and tool-calling AI agents; **176 tests pass, 2 skipped**.”
- “Implemented AST-based **interprocedural taint analysis** across files and call chains for command injection, SQL injection, path traversal, and SSRF; mapped **9 vulnerability classes** to STRIDE, OWASP Top 10, OWASP LLM Top 10, and MITRE ATT&CK.”
- “Built a **fail-closed runtime proxy** with YAML policy-as-code, host/path/SQL containment, output-side prompt-injection detection, rate limiting, JSONL audit logging, Prometheus metrics, and dry-run/replay modes.”
- “Wired **SARIF self-scanning, SBOM generation, pip-audit, mypy, ruff, and gitleaks** into GitHub Actions; found and fixed real path-prefix, protocol-relative SSRF, and stored-XSS bugs with regression tests.”
- “Designed a deliberately vulnerable 4-tool MCP fixture and a scripted agent to reproduce a prompt-injection-to-exfiltration chain deterministically in CI.”

## Evidence Index

| Evidence | Path |
|---|---|
| README | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\README.md` |
| Design/writeup | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\WRITEUP.md` |
| Changelog | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\CHANGELOG.md` |
| Threat model | `C:\Users\cherr\Documents\PROJECTS\MCP-Sentinel\THREAT_MODEL.md` |
| Tests | `tests/` (proxy, scanner, supply_chain, taxonomy, vulnerable_target) |
| CI | `.github/workflows/ci.yml` |
| Live test run | `python -m pytest -q` → 176 passed, 2 skipped (2026-11-01) |

## Do Not Claim

- “Detects all prompt injection” — the detector is heuristic.
- “Production-deployed” — no deployment evidence.
- “Measured accuracy / false-positive rate” — no benchmark.
- “169 tests” as current — 169 was v0.1.0; current is 176.
- “Uses a real LLM in the demo” — the agent is scripted.

---

# 2. FedShield-CTI — Federated Intrusion Detection over Heterogeneous CTI Graphs

## Metadata

| Field | Value |
|---|---|
| Type | Team research project / summer internship |
| Role | **Integration Lead, CTI Graph (C1)**; team member |
| Organization | Department of CSE, RGUKT Nuzvid |
| Guide | Mr. Kumar Anurupam |
| Team size | 5 |
| Repository | https://github.com/jack0sparrow1/fedshield-cti |
| Branch | `paper-finalization` |
| Final experiment | commit `3972402`, tag `paper-finalization-v1` |
| License | MIT |
| Internship | May – June 2026; report July 2026 |
| Paper finalization | October – November 2026 |
| Status | Research pipeline frozen for handoff; manuscript separate; **not a deployment system** |

**Team and roles:**

| Member | ID | Role |
|---|---|---|
| Cherri Uday Kiran | N210665 | Integration Lead, CTI Graph (C1) |
| Baswa Harsha Vardhan | N210191 | R-GAT Model & Explainability (C3 model, xAI) |
| Devannagari Nandeesh | N210030 | Blockchain Audit Layer (C4) |
| Gutti Bhanu Teja | N210025 | Federated Learning Server (C3 training) |
| Reddyvari Umeshchandra Reddy | N210176 | Privacy-Preserving Set Intersection (C2) |

## Problem

Organizations defending large networks each see only a fragment of the global attack landscape, but cannot pool raw telemetry because of regulatory, competitive, and legal constraints. Federated learning is the obvious fix, but naive federated intrusion detection throws away the relational structure that makes cyber-threat intelligence useful: hosts, flows, services, and MITRE techniques.

The final frozen experiment asks one narrow question:

> Does in-process FedAvg improve detection across three synthetically partitioned organizations compared with each organization training alone?

## Final Frozen Protocol (What the Paper Actually Evaluates)

| Item | Value |
|---|---|
| Dataset | NF-ToN-IoT-v3, 3% stratified sample (**826,309 rows**) |
| Organizations | 3 synthetic attack-family partitions (A, B, C) |
| Org A | DoS, Scanning |
| Org B | DDoS, Backdoor, MITM |
| Org C | XSS, Injection, Password, Ransomware |
| Benign allocation | Allocated to balance total organization sizes |
| Split | Class-conditional sequential temporal split, 70/10/20 |
| Rows | Train 578,411; validation 82,626; test 165,272 |
| Graphs | 9 split-isolated PyG `HeteroData` graphs (3 orgs × train/val/test) |
| Model | 2-layer heterogeneous GATv2 (`to_hetero`, `aggr="sum"`) |
| Parameters | **256,130** |
| Hidden size | 64 |
| Heads | 4 in layer 1, 1 in layer 2 (`concat=False`) |
| Dropout | 0.5 |
| Activation | ELU after layer 1 |
| Classifier | `Linear(64, 2)` on `flow_session` |
| Local-only arm | 90 full-batch epochs per organization; one persistent Adam per organization |
| FedAvg arm | 30 rounds × 3 local epochs; size-weighted aggregation; fresh Adam per client per round |
| Optimizer | Adam, lr = 0.005, weight decay = 5e-4 |
| Loss | Per-organization class-weighted cross-entropy from train labels only |
| Seeds | 42, 43, 44, 45, 46 (five matched seeds) |
| Model selection | None; final state evaluated; validation diagnostic only |
| Primary metric | `organization_mean_f1` — unweighted mean of three per-org attack-positive F1 values |
| Secondary metrics | Pooled F1, two-class class-macro F1, per-org precision/recall/ROC-AUC/PR-AUC/accuracy/balanced accuracy |
| Inference | Offline batch detection on split-isolated test graphs; test-test edges permitted; no test nodes/edges/statistics enter training |

### Heterogeneous graph schema

| Element | Frozen schema |
|---|---|
| Node types | `flow_session` (46 features), `ip` (2), `service` (3), `mitre_technique` (1, feature-only, dropped before message passing) |
| Forward edges | `ip → ip` (`communicates_with`), `ip → flow_session` (`generates`), `flow_session → service` (`uses`) |
| Reverse edges | `rev_communicates_with`, `rev_generates`, `rev_uses` |
| Flow ID | Stable source row index of the organization partition CSV |
| Label leak | `flow_session → mitre_technique` (`maps_to`) excluded |

All preprocessing is fitted on the **train split only** and applied unchanged to validation and test.

## My Contribution — Integration Lead, CTI Graph (C1)

### C1 graph layer

- Built the heterogeneous graph schema: node types, features, forward/reverse edge types, and the label-leak exclusion.
- Built the attack-family organization partition: A (DoS, Scanning), B (DDoS, Backdoor, MITM), C (XSS, Injection, Password, Ransomware); benign rows allocated to balance organization sizes.
- Built the class-conditional sequential temporal split: within each `organization × attack category` unit (including Benign), sort by `FLOW_START_MILLISECONDS` ascending with stable source row index as tie-breaker; cut 70/10/20; no shuffling.
- Built split-isolated PyG `HeteroData` graphs: train graph contains only train flow IDs; validation/test features, edges, and statistics never enter training.
- Built/ran the split audit and nine graph fingerprints (`graph/verify_splits.py`, `eval/paper/verify_graphs.py`).
- Fitted all preprocessing on train only.

### Integration and evaluation

- Worked across team interface contracts and integrated M1/M2 modules into the end-to-end pipeline.
- Debugged the val/test split bug where the held-out future window was not shuffled before the val/test cut; this changed the “fair” backbone ranking and required regenerating downstream artifacts.
- Ran and checked evaluation outputs; contributed to the final frozen results, comparison table, and paper-finalization artifacts.
- Git evidence:
  - **34 commits** under `UdayCherri` (16 June – 1 September 2026): graph, partition, Dirichlet variants, M1/M2 evaluation, integration, web, results.
  - **7 commits** under `CYB3R-BO1` (30 October – 1 November 2026): Gate 1 protocol/harness freeze, CUDA migration, final statistics/manuscript freeze, handoff documentation.
- The paper draft uses a placeholder author block (`M1`–`M5`); do not claim a named authorship position or sole authorship.

## Final Verified Results

Five matched seeds, mean ± sample SD (ddof = 1). Paired differences are FedAvg minus local-only.

| Metric | Local-only | FedAvg | Paired difference |
|---|---:|---:|---:|
| **Organization-mean F1 (primary)** | **0.6619 ± 0.0174** | **0.8020 ± 0.0609** | **+0.1401 ± 0.0542** |
| Pooled F1 | 0.8803 ± 0.0105 | 0.8692 ± 0.0199 | −0.0111 ± 0.0181 |
| Class-macro F1 | 0.9032 ± 0.0091 | 0.8835 ± 0.0198 | −0.0197 ± 0.0191 |
| Org A F1 | 0.0761 ± 0.0452 | 0.4973 ± 0.1833 | +0.4212 ± 0.1743 |
| Org B F1 | 0.9636 ± 0.0063 | 0.9493 ± 0.0035 | −0.0143 ± 0.0049 |
| Org C F1 | 0.9462 ± 0.0125 | 0.9595 ± 0.0027 | +0.0133 ± 0.0125 |

Primary paired analysis:

- Paired difference **+0.1401**, 95% paired t-CI **[0.0727, 0.2074]**.
- **t = 5.78**, df = 4, two-sided **p = 0.00446**.
- Exact Wilcoxon signed-rank **W = 0**, two-sided **p = 0.0625**, n = 5.
- All five seeds favor FedAvg on organization-mean F1.

### Interpretation

- FedAvg raises the unweighted organization-mean F1.
- The gain is concentrated in **Org A**, whose local-only F1 is very low (0.0761 → 0.4973).
- Pooled F1 and class-macro F1 **slightly decrease** on average because those metrics are dominated by the larger attack populations in Orgs B and C.
- Five seeds provide exploratory evidence only. The exact Wilcoxon test has a minimum attainable two-sided p-value of 0.0625 at n = 5.
- No universal-superiority, fairness, or out-of-partition generalization claim is made.

### Environment and runtime

| Item | Value |
|---|---|
| OS | Windows 11 (`Windows-11-10.0.26300-SP0`) |
| Python | 3.13.5 |
| Conda environment | `base` |
| PyTorch | 2.14.0+cu130 |
| PyTorch Geometric | 2.8.0 |
| GPU | NVIDIA GeForce RTX 3050 A Laptop GPU (4,293,234,856 bytes ≈ 4,093.5 MiB) |
| Device | CUDA (never silently falls back to CPU) |
| Local-only total | 718.9 s |
| FedAvg total | 746.7 s |
| Combined | **1,465.6 s (~24.4 min)** |
| Peak allocated | 3,716.19 MiB |
| Peak reserved | 3,952.0 MiB |
| Reserved headroom | 141.5 MiB |

## What the Final Paper Excludes

The frozen `paper-finalization-v1` campaign does **not** evaluate:

- FedProx or any proximal federated optimizer
- PSI or cross-organization record linkage
- SecAgg+, secure aggregation, differential privacy, or gradient-inversion defenses
- Byzantine-robust aggregation or label-flipping defenses
- On-chain audit, smart contracts, or verifiable aggregation
- Explainability / GNNExplainer alerts
- Dirichlet partitions, additional datasets, additional models, or architecture ablations
- Additional seeds, hyperparameter tuning, or early stopping
- Causal streaming, strict inductive inference, or deployment simulation
- Manuscript writing beyond the draft package

Legacy code and historical notes for some of these directions remain in the tree, but they are not part of the final experiment. **Do not describe them as evaluated.**

## Superseded / Legacy Claims (Do Not Use as Final Results)

These come from the earlier internship-phase pipeline and report, not the frozen paper.

| Legacy claim | Source | Why it is not final | Correct final statement |
|---|---|---|---|
| “+0.19 macro F1” | Internship report / earlier drafts | The +0.19 was **pooled F1 uplift** in a different pipeline, not macro F1; the final paper’s primary result is +0.1401 organization-mean F1 | “Organization-mean F1 improved from 0.6619 to 0.8020 (+0.1401, p = 0.00446); pooled F1 changed by −0.0111.” |
| “PSI integrated; 426 hosts shared by all 3 orgs; ΔF1 ≈ 0” | Internship report | PSI is excluded from the final paper | Do not mention PSI as a final result. If discussing internship system work, label it “legacy/internship-phase, not part of the final paper.” |
| “SecAgg+ reduced gradient-inversion reconstruction from 100% to 0%” | Internship report | SecAgg+ is excluded from the final paper | Do not use as a final FedShield result or headline metric. |
| “20/20 audit rounds verified; +0.0156% communication overhead” | Internship report | On-chain audit is excluded from the final paper | Do not use as a final FedShield result. |
| “FedProx µ = 0.1 optimal” | Internship production pipeline | Final paper uses FedAvg only; FedProx is excluded | “Final paper evaluates FedAvg, not FedProx.” |
| “FLTrust 0.90–1.00 attacker attribution; defended F1 0.585 → 0.894” | Internship/ablation work | Byzantine defense is excluded from the final paper | Do not use as a final FedShield result. |
| “Deployed federated system” | Earlier framing | Final pipeline is an offline research experiment, not a deployment | “Frozen research pipeline; not a deployment system.” |
| “Sole author” | None | Five-person team; Uday is Integration Lead / C1 | “Team member and Integration Lead for the CTI graph layer.” |

## Technical Decisions

- **Heterogeneous typed graph instead of flat features.** Preserves host/flow/service relationships and enables relational message passing.
- **Attack-family organization partition instead of random Dirichlet.** Creates a controlled label-skew scenario where each organization owns different attack families; more interpretable than a Dirichlet severity sweep, but synthetic and not an exogenous sample of real organizations.
- **Class-conditional sequential temporal split instead of random split.** Preserves temporal order within each organization × attack category; does not imply global chronological ordering or strict streaming evaluation.
- **Split-isolated graphs instead of one transductive graph.** Prevents validation/test leakage into training; test-test edges are allowed inside the test graph because this is offline batch detection.
- **Train-only preprocessing.** Prevents normalization/encoding statistics from leaking across splits.
- **Matched initialization across arms.** Same seed-specific initial state for local-only and FedAvg, so the comparison isolates the federated algorithm and optimizer-state lifecycle.
- **No model selection.** Final state evaluated; validation diagnostic only. Avoids best-round selection leaking test information.
- **Exclude the MITRE edge from message passing.** `flow_session → mitre_technique` would leak the label through topology.
- **Report pooled and class-macro F1 alongside the primary metric.** Shows the gain is concentrated in Org A and that pooled performance slightly declines.

## Limitations

- Five seeds only; analysis is exploratory and low-powered. Exact Wilcoxon minimum two-sided p = 0.0625 at n = 5.
- 3% stratified sample of NF-ToN-IoT-v3, not the full dataset.
- Synthetic attack-family organization partition; absolute results are conditional on that construction.
- Benign allocation uses full-sample attack counts, a rounding-level future-label dependence.
- Class-conditional sequential split has global timestamp overlap between split units; it is not globally chronological.
- Offline batch detection on split-isolated test graphs; test-test edges are allowed.
- One model configuration and one dataset; no architecture or hyperparameter search.
- Validated GPU has ~4 GiB and only ~141.5 MiB reserved headroom at peak.
- `paper/PROTOCOL.md` §13 still says “CPU execution”; the frozen manifest and result JSONs record CUDA, and those artifacts are authoritative.
- `requirements.txt` is stale and does not pin the validated environment.
- The manuscript is a draft package; submission/acceptance is not verified.

## Resume-Ready Bullets

- “Contributed the **CTI graph layer and integration work** to **FedShield-CTI**, a five-person federated intrusion-detection project evaluated on a three-organization partition of NF-ToN-IoT-v3 (826,309 flows, nine split-isolated PyG graphs).”
- “Built the heterogeneous graph schema, attack-family organization partition, class-conditional temporal split, and train-only preprocessing; audited train/validation/test isolation and excluded a label-leaking MITRE edge.”
- “Integrated team modules and ran the five-seed evaluation; final frozen result: **organization-mean F1 0.6619 → 0.8020 (+0.1401, 95% CI [0.0727, 0.2074], p = 0.00446)**, with the gain concentrated in the hardest organization (0.0761 → 0.4973).”
- “Co-authored the internship report and paper-finalization artifacts as part of a five-person team; not sole author.”
- “Documented the negative tradeoff: pooled F1 changed by −0.0111 and class-macro F1 by −0.0197 even as organization-mean F1 improved.”

## Evidence Index

| Evidence | Path |
|---|---|
| Final README | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\README.md` |
| Frozen protocol | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\paper\PROTOCOL.md` |
| Exact statistics | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\results\paper\comparison.json` |
| Manuscript draft | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\paper\paper_draft.tex` |
| Paper status / superseded drafts | `C:\Users\cherr\Documents\PROJECTS\fedshield-cti\paper\README.md` |
| Internship summary / team roles | `C:\Users\cherr\Documents\PROJECTS\summer-internship\fedshield-cti\PROJECT_SUMMARY.md` |
| Frozen artifacts | `results/paper/` (`preflight.json`, `split_audit.json`, `gate1_report.json`, `local_only_5seed.json`, `fedavg_5seed.json`, `campaign_manifest.json`, `graph_provenance.json`) |
| Verification scripts | `eval/paper/verify_graphs.py`, `eval/paper/verify_paper_numbers.py` |
| Git history | `git log --all` (34 `UdayCherri` + 7 `CYB3R-BO1` commits) |

## Do Not Claim

- “+0.19 macro F1.”
- “PSI + SecAgg+ integrated” as a final paper result.
- “100% → 0% gradient-inversion reconstruction.”
- “20/20 audit rounds” or “+0.0156% overhead.”
- “FedProx” or “Byzantine defense” as part of the final experiment.
- “Sole author” or “project lead.”
- “Deployed” or “production federated system.”
- “Published at ICDCN 2027.”
- “Evaluated on multiple datasets/models.”

---

# 3. HT-Manager — CTF Team Operations Platform

## Metadata

| Field | Value |
|---|---|
| Type | Team project, effectively solo |
| Role | Sole developer |
| Organization | HackerTroupe, RGUKT Nuzvid |
| Repository | https://github.com/HackerTroupe/HT-Manager |
| Language | Python 3.13 |
| Stack | discord.py 2.x, PostgreSQL, Docker Compose, Azure VM deployment notes |
| License | **All Rights Reserved** — public for reading/reference, not open source |
| Dates | 4 – 21 August 2026 |
| Commits | 33 (21 `LUZ1LF3R`, 12 `CYB3R-BO1`) |
| Status | v1.0; M0–M6 and M8 complete; M7 out of scope |
| Deployment | Docker Compose package with migration gate; Azure VM notes; **no live URL or usage data found** |

## Problem

HackerTroupe’s CTF operations were manual:

- Find the next CTF on CTFTime.
- Run a team poll to pick one.
- Create a Discord role and a dedicated forum channel.
- Track who voted and who was added manually.
- Check CTFTime for results and announce changes.
- Clean up roles/threads after the event.
- Keep an audit trail of admin mutations.

HT-Manager automates this end to end for a single Discord guild, one active CTF at a time.

## Architecture

Layered design:

```text
Discord slash-command handlers (thin)
        ↓
Domain services (business logic; no direct discord.py imports outside one module)
        ↓
Repositories
        ↓
Models / PostgreSQL
```

- PostgreSQL is the source of truth.
- Discord roles and channels are treated as disposable and reconstructible.
- Single guild; commands rejected outside it.
- One active CTF at a time, by design.
- The bot and `hackertroupe.dev` are intentionally independent — no shared API or database.

## Features

- **CTF curation** — pulls upcoming events from CTFTime and runs a native Discord poll to pick the next one.
- **Automatic event setup** — the poll winner gets its own Discord role and a dedicated Forum channel, created and torn down automatically.
- **Participation tracking** — records who voted and who was added manually, independent of Discord roles that later get cleaned up.
- **Result sync** — checks CTFTime for results every 12 hours and announces genuinely new/changed results; manual corrections are never overwritten.
- **Audit log** — every admin mutation recorded with a before/after snapshot.
- **Automatic cleanup** — CTF roles/threads expire on a retention window; finished workspaces move to an archive category a few days after the event ends.
- **End-of-CTF summaries.**
- **Operational warnings** to a private bot-log channel.

## My Contribution

- Built the entire bot as sole developer: 33 commits across 4–21 August 2026.
- Implemented 19 slash commands (admin-gated or open depending on function).
- Implemented the layered architecture: thin command handlers → domain services → repositories → models.
- Built CTFTime ingestion, native polling, event setup, participation tracking, result sync, retention cleanup, and summaries.
- Added audit logging with before/after snapshots.
- Added CI gating and Docker Compose deployment with a one-shot migration job that gates the bot service.
- Added production hardening: unprivileged containers, Postgres bound to localhost, Azure VM deployment notes, backup procedure.
- Worked around CTFTime API quirks documented in `docs/ARCHITECTURE.md`.

## Results

| Result | Value |
|---|---|
| Slash commands | **19** |
| Project status | v1.0; M0–M6 and M8 complete; M7 (read-only website API) out of scope |
| Commits | 33 |
| Test suite | `pytest` exists; no test count recorded in README — do not invent one |
| Deployment | Docker Compose + migration gate; Azure VM notes; **no confirmed live deployment** |
| Users/events supported | No usage metrics found — do not claim “20+ users” |

## Technical Decisions

- **Postgres as source of truth.** Discord state is disposable; the database can reconstruct roles/channels after cleanup or failure.
- **Thin Discord handlers.** Business logic lives in domain services; discord.py is isolated to one module, making the core testable without Discord.
- **Single guild, one active CTF.** Deliberate scope reduction; avoids multi-tenant permission complexity.
- **Idempotent event setup.** Creating roles/forums is safe to retry; duplicates are avoided.
- **Manual corrections win over sync.** CTFTime sync announces new/changed results but never overwrites manually corrected results.
- **Retention window.** Roles/threads expire; finished workspaces move to an archive category.
- **Migration gate.** A one-shot migration job must complete before the bot service starts.
- **Unprivileged containers and localhost-bound Postgres.** Production hardening beyond the MVP.

## Limitations and Unknowns

- No live deployment URL or usage metrics were found. The README documents Azure VM deployment notes, not a confirmed running instance.
- No test count is recorded; run `pytest` before quoting a number.
- License is All Rights Reserved; do not describe the project as open source.
- M7 (read-only website API) is out of scope.
- The bot is single-guild by design; do not claim multi-tenant support.
- “20+ users/events” in the old project file is unsupported; remove it.

## Resume-Ready Bullets

- “Built **HT-Manager**, a Discord bot that automates CTF curation, event workspace setup, participation tracking, result sync, and retention cleanup for HackerTroupe.”
- “Implemented **19 slash commands** across a layered Python/discord.py/PostgreSQL architecture; added audit logging, CI, Docker Compose deployment with migration gating, and Azure VM deployment notes.”
- “Sole developer; 33 commits in August 2026.”

## Evidence Index

| Evidence | Path |
|---|---|
| README | `C:\Users\cherr\Documents\PROJECTS\HT-Manager\README.md` |
| Commands | `docs/COMMANDS.md` |
| Architecture | `docs/ARCHITECTURE.md` |
| Deployment | `docs/DEPLOYMENT.md` |
| Changelog | `CHANGELOG.md` |
| Git history | `git log` (33 commits; 21 `LUZ1LF3R`, 12 `CYB3R-BO1`) |
| CI | `.github/workflows/ci.yml` |

## Do Not Claim

- “Deployed on Azure” unless you can provide a live URL or deployment record.
- “20+ users” or “20+ events supported.”
- “Open source” — license is All Rights Reserved.
- “Multi-guild” or “multi-tenant.”
- A test count that is not from an actual run.

---

# 4. TRENCH-IDS — Continual Learning Benchmark for Heterogeneous Graph IDS

## Metadata

| Field | Value |
|---|---|
| Type | Independent research project |
| Role | Sole author/developer |
| Repository | https://github.com/CYB3R-BO1/TRENCH-IDS |
| Local path | `C:\Users\cherr\Documents\PROJECTS\TRENCH-IDS_research\old` |
| Language | Python |
| Dates | 10 July – 18 September 2026 |
| Commits | 97 (all `CYB3R-BO1`) |
| Status | Benchmark frozen 2026-09-07; tag `v1.0.0-experiments` |
| Output | Benchmark, evaluation code, technical supplement (`TRENCH-IDS_Technical_Supplement_FINAL.tex`) |

## Problem

Network intrusion detection systems increasingly use graph neural networks to model hosts, flows, services, and ports. In deployment, attack distributions shift over time, so a model must learn new attack classes without forgetting old ones. Existing continual-learning benchmarks are mostly image/text; there was no controlled benchmark for **task-incremental continual learning on heterogeneous, graph-structured NetFlow data**.

TRENCH-IDS builds that benchmark and evaluates forgetting-mitigation methods on it.

## Benchmark Design

| Item | Value |
|---|---|
| Source datasets | 3: NF-ToN-IoT-v2, NF-CSE-CIC-IDS2018-v2, NF-BoT-IoT-v2 |
| Attack classes | 10 |
| Continual-learning tasks | 6 |
| Total attack rows sampled | ~2,340,000 (quota 390K/task) |
| Total rows incl. benign | ~3,119,418 |
| Node types | 5: Flow, Host, Protocol, Service, Port |
| Relation types | 11 (6 original + 5 named reverse relations) |
| Graph size | 300 flows per mini-graph |
| Total mini-graphs (`benign_ratio=3.0`) | **69,737** |
| `benign_ratio` sweep | 2.0 / 3.0 / 4.0 |
| Default model params | 263,378 (1-layer, hidden 64, 11 relations, exact port embedding) |
| Test suite | README says **373/373**; `project-metrics.md` records **372 passing** — verify before quoting |

### Task design

Similarity-driven “isolate-and-bundle” grouping on the 10-class pool, with a size-aware tie-break. Threshold: 0.35, stable across a 0.21–0.55 band.

| Task | Attack classes | Dataset(s) |
|---|---|---|
| T1 | Scanning | ToN |
| T2 | Reconnaissance | BoT |
| T3 | DDoS + Infiltration | ToN, CSE |
| T4 | DoS + Injection | ToN, CSE |
| T5 | Password + Bot | ToN, CSE |
| T6 | XSS + BruteForce | ToN, CSE |

Benign is present in every task (fresh per-task subset). Task-size imbalance: 1.0× (each task ~520K rows).

## Model and Pipeline

- Relation-specific heterogeneous GNN with per-relation message passing and attention fusion.
- **Canonical model:** 3-layer residual HeteroGNN, hidden 64, 515,058 params.
- **Continual-learning method:** experience replay with a relation-specific memory bank.
- Baselines: fine-tuning, EWC, TRD variants, replay, Flat+Host, joint training.
- Pipeline: labels → task assignment → preprocessing (sample/dedup/corrupt-filter/split) → heterogeneous graph construction + mini-graph chunking → relation-specific encoding → sequential fine-tuning T1→T6 → transferability estimation → EWC/importance → evaluation.
- Technical supplement and frozen run directories under `runs/`.

## Results (3 Seeds: 42, 1, 2)

| Method | Forgetting ↓ | Accuracy ↑ | F1-macro |
|---|---:|---:|---:|
| **3-layer GNN + residual + replay (canonical)** | **0.081 ± 0.008** | **0.902 ± 0.005** | 0.867 |
| Flat+Host + replay | 0.105 ± 0.017 | 0.872 ± 0.016 | 0.832 |
| Original 1-layer GNN + replay | 0.202 ± 0.015 | 0.764 ± 0.014 | 0.734 |
| Fine-tuning (no replay) | 0.693 ± 0.005 | 0.364 ± 0.001 | 0.167 |
| Joint-training upper bound | — | 0.876 | — |

**Per-seed comparison (3-layer GNN vs Flat+Host):**

| Seed | GNN forgetting | Flat+Host forgetting | GNN accuracy | Flat+Host accuracy |
|---|---:|---:|---:|---:|
| 42 | 0.089 | 0.091 | 0.896 | 0.887 |
| 1 | 0.082 | 0.095 | 0.904 | 0.879 |
| 2 | 0.070 | 0.129 | 0.908 | 0.850 |
| **Mean** | **0.081** | **0.105** | **0.902** | **0.872** |

The 3-layer residual GNN beats Flat+Host on all three seeds (paired diff: −0.025 forgetting, +0.030 accuracy, same sign every seed).

## Mechanistic and Negative Findings

These are important for research interviews because they show honest evaluation, not just headline numbers.

### EWC Fisher audit

| Parameter group | Fisher mass | % of total |
|---|---:|---:|
| Shared (encoders + fusion + classifier) | 97.8% | 97.8% |
| Flow relations (5) | 2.2% | 2.2% |
| Other relations (6) | 0.0% | 0.0% |

Conclusion: relation-aware EWC could only modulate 2.2% of its own penalty. Structural limitation, not a tuning issue. A 5-order λ sweep and a 2-layer ablation both confirmed null.

### Transferability

| Relation | S_r(t) vs future forgetting correlation |
|---|---:|
| `targeted_by` | **−0.960** (strong: higher transferability → less forgetting) |
| `terminated_by` | −0.567 |
| `originates` | −0.381 |
| `protocol_of` | −0.320 |
| `service_of` | −0.069 |

### Stage A — transfer predictor (LOTO validation)

- 50 observations (5 transitions × 5 relations × 2 seeds).
- Boundary-available features did **not** generalize: mean Spearman ρ = 0.069, std 0.451, MAE 0.0061.
- Only post-hoc S_r improved prediction (ρ = 0.188, std 0.219, MAE 0.0064), but it requires training on the new task — circular for prediction.
- **Conclusion: NO-GO for a deployable transfer predictor.**

### Stage B — causal stability intervention

- Hypothesis: `targeted_by` transfers because its parameters are stable; enforcing stability should improve transfer.
- Result: forcing parameter stability did **not** improve functional transfer. Targeted_by stability was marginally positive on seed 42 but negative on seed 1; uniform/oracle stability consistently hurt.
- **Conclusion: the causal hypothesis that parameter stability mediates functional transfer is not supported.**

### Cross-dataset generalization

| Dataset | Classes | Accuracy | Note |
|---|---|---:|---|
| BoT-IoT DDoS/DoS (unseen source) | Seen classes | **0.0008** | Confident mis-mapping (e.g., DDoS → Recon 99.3%) |
| UNSW-NB15 Recon/DoS (unseen source) | Seen classes | ~0 | Similar |
| 5 novel classes (Backdoor, MITM, Ransomware, Web Attacks, Theft) | Novel | N/A | Collapses to 1–2 known classes with softmax ≥ 0.89 |

Conclusion: strong continual-learning performance does **not** imply cross-dataset generalization. The model keys on dataset-specific feature distributions, not transferable attack semantics.

## Technical Decisions

- **Heterogeneous graph instead of flat flow features.** Models host/flow/service/port relationships; Flat+Host is a strong baseline, so the graph must earn its keep.
- **3-layer residual GNN instead of 1-layer.** 1-layer loses to Flat+Host; 2-layer restores gradient flow but does not beat Flat+Host; 3-layer does consistently.
- **Experience replay instead of EWC.** Replay preserves behavior on old data and reaches full encoder gradients; EWC’s Fisher mass is 97.8% in shared parameters, so relation-aware EWC can only modulate 2.2% of its penalty.
- **Similarity-driven task design with size-aware tie-break.** Keeps tasks semantically coherent and balanced (1.0× imbalance).
- **Frozen benchmark and tag.** `v1.0.0-experiments` makes results reproducible from run directories.

## Limitations

- 3 seeds only; variance estimates are limited.
- Benchmark is built from three NetFlow datasets with dataset-specific preprocessing; cross-dataset generalization is poor.
- 3-layer GNN is chosen after ablation on this benchmark; do not claim universal architecture superiority.
- Some mechanisms (EWC, TRD) do not help; report this honestly.
- Test suite count discrepancy: README says 373/373, `project-metrics.md` says 372 passing. Re-run before quoting.
- Technical supplement is not a peer-reviewed publication.

## Resume-Ready Bullets

- “Built **TRENCH-IDS**, a six-task continual-learning benchmark for heterogeneous graph-based network intrusion detection across three NetFlow datasets (10 attack classes, 69,737 mini-graphs, 5 node types, 11 relations).”
- “Developed a **3-layer residual relation-specific HeteroGNN with experience replay**; reduced forgetting to **0.081 ± 0.008** and reached **0.902 ± 0.005** accuracy across three seeds, beating a Flat+Host baseline (0.105 ± 0.017 / 0.872 ± 0.016).”
- “Ran ablations and mechanistic analyses (EWC Fisher audit, transferability, causal stability interventions) and documented negative results; 97 commits, frozen at `v1.0.0-experiments`.”
- “Showed that strong continual-learning performance does not transfer across datasets (BoT-IoT unseen-source accuracy 0.0008), and reported it as a limitation.”

## Evidence Index

| Evidence | Path |
|---|---|
| README | `C:\Users\cherr\Documents\PROJECTS\TRENCH-IDS_research\old\README.md` |
| Metrics | `C:\Users\cherr\Documents\PROJECTS\TRENCH-IDS_research\old\project-metrics.md` |
| Methodology | `docs/methodology-2026-08-17.md` |
| Technical supplement | `TRENCH-IDS_Technical_Supplement_FINAL.tex` |
| Final results | `docs/results_final.md` |
| Git history | `git log` (97 commits, 10 Jul – 18 Sep 2026) |
| Tag | `v1.0.0-experiments` |

## Do Not Claim

- “Peer-reviewed publication” — it is a benchmark/research project, not a published paper.
- “373 tests” without re-running; sources disagree (372 vs 373).
- “Generalizes across datasets” — the opposite is measured.
- “State of the art” without a defined comparison scope.
- “Sole author” is accurate for the code/benchmark; do not extend it to collaborators or advisors without confirmation.

---

# 5. Secondary Projects

These are useful supporting evidence for specific roles. Keep them concise on resumes; lead with the four main projects.

| Project | Type / Dates | Stack | What it is | Evidence |
|---|---|---|---|---|
| **SPIDER** | Independent, Feb 2026 | Python, Ghidra/radare2, GNN, LLM, Z3, Docker | Multi-agent binary reverse-engineering framework: static/dynamic analysis, function naming, type recovery, pseudocode, vulnerability reports, plugin system, snapshots | https://github.com/CYB3R-BO1/SPIDER |
| **BAT** | Independent, Feb 2026 | Python | C memory-bug scanner: use-after-free, buffer overflows, integer overflows; evidence-backed reports and suggested patches; MIT | https://github.com/CYB3R-BO1/BAT |
| **ACADIP** | Independent, Mar 2026 | FastAPI, React, Neo4j, PostgreSQL, Redis, Celery, Docker | Autonomous cloud attack/defense intelligence platform: attack simulation → logging → detection → AI reasoning → remediation → feedback | https://github.com/CYB3R-BO1/ACADIP |
| **A3DL** | Independent, Mar 2026 | FastAPI, React, PyTorch, SQLite | Adversarial ML red-teaming lab for image classifiers: FGSM/PGD, confidence-drop detection, Gaussian noise/bit-depth defenses, adversarial training, reports | https://github.com/CYB3R-BO1/A3DL |
| **High-Spec** | Independent, Jul 2026 | Markdown/docs, prompts, playbooks | AI-native bug-bounty methodology workspace: framework, skills, playbooks, prompts, payloads, checklists, engagement notes; human-led, AI-accelerated | https://github.com/CYB3R-BO1/High-Spec |
| **nezu** | Independent, May – Sep 2026 | FastAPI, PostgreSQL, Neo4j, Redis, Docker | AI-native cybersecurity/AI-safety platform, Phase 1 foundation: modular monolith, health/readiness, correlation IDs, graph service, migrations | https://github.com/CYB3R-BO1/nezu |
| **Groundwork** | Independent, Aug 2026 | TypeScript, SQLite, Xenova/all-MiniLM-L6-v2, Anthropic API | Local-first RAG over Markdown notes with local embeddings and server-side citation enforcement; refuses ungrounded answers | `C:\Users\cherr\Documents\UdayCherri\groundwork\README.md` |
| **Agentic Job Application Tool** | Independent, 2026 | Next.js, TypeScript, LaTeX/PDF, optional Ollama | Local-first AI career agent: job search → research → tailored LaTeX resume/PDF → application prep → outreach → tracking | `C:\Users\cherr\Documents\PROJECTS\Agentic-Job-Application-Tool\README.md` |
| **HackerTroupe Website** | Team, Dec 2025 – Aug 2026 | React 18, TypeScript, Vite, Tailwind, Cloudflare Pages | Team website with member/operations/post data, search/filter, dark/light theme, SEO | `C:\Users\cherr\Documents\HackerTroupe\Website\README.md` |
| **Portfolio** | Personal, Jun – Sep 2026 | Next.js, TypeScript | Personal portfolio across design, development, and security identities | https://udaycherri.github.io |
| **Security blog** | Personal, Mar 2025 – Oct 2026 | Jekyll/HTML | 14 CTF/security writeups + 2 tutorials + welcome post | https://cyb3r-bo1.github.io |

## Secondary Project Guidance

- **SPIDER** is the strongest supporting project for reverse engineering / malware roles.
- **BAT** is the strongest supporting project for code review / vulnerability research roles.
- **ACADIP** and **nezu** support backend/platform and cloud-security interest, but they are prototypes, not production systems.
- **A3DL** supports AI security / adversarial ML roles.
- **Groundwork** supports RAG/LLM engineering roles and demonstrates citation enforcement.
- **Agentic Job Application Tool** supports LLM-agent/tooling roles; it is also the tool used to tailor resumes.
- **High-Spec** is a methodology workspace, not a scanner; describe it as a framework/playbook, not a tool that autonomously finds bugs.
- **HackerTroupe Website** supports frontend/team-operations evidence; not a security project.
- Do not claim production deployment or user metrics for any secondary project without evidence.

---

# 6. Project-to-Role Mapping

| Target role | Lead project | Supporting projects | Evidence to emphasize | Gap / caution |
|---|---|---|---|---|
| Application Security Engineer | MCP Sentinel | BAT, SPIDER, HT-Manager | Taint analysis, SAST/SCA, runtime policy, CI SARIF, real bug fixes | No professional pentest experience; prompt-injection detection is heuristic |
| AI Security Engineer | FedShield-CTI, MCP Sentinel | TRENCH-IDS, A3DL, Groundwork | Federated graph IDS, MCP/agent security, continual learning, adversarial ML, RAG citation enforcement | No production ML deployment; FedShield final paper is narrow |
| Security Research Engineer | TRENCH-IDS, FedShield-CTI | MCP Sentinel | Benchmark design, paired statistics, reproducibility, negative results | No peer-reviewed publication yet; FedShield manuscript status unverified |
| Product Security Engineer | MCP Sentinel | HT-Manager, BAT | Threat modeling, secure design, runtime containment, CI gates | No product-security internship; no large-scale product review |
| Cybersecurity Engineer | MCP Sentinel, HT-Manager | FedShield-CTI, TRENCH-IDS | Security tooling, automation, Python/Postgres/Docker/CI | No SOC/production security operations experience |
| Security-minded backend engineer | HT-Manager | MCP Sentinel, ACADIP, nezu | Layered architecture, Postgres, Docker Compose, audit logging, CI | Prototypes, not large-scale production systems |

---

# 7. Claims Not to Use Without Confirmation

This is the consolidated “do not accidentally reuse” list. Many of these appear in the existing resume/template or older project notes.

| Claim | Problem | Use Instead |
|---|---|---|
| “+0.19 macro F1” | Legacy internship pipeline; +0.19 was pooled F1 uplift in a different experiment, not macro F1 | “Organization-mean F1 +0.1401 (0.6619 → 0.8020, p = 0.00446); pooled F1 −0.0111” |
| “PSI + SecAgg+ integrated” | Legacy; excluded from final FedShield paper | “Internship-phase system work; not part of the final paper” (only if context allows) |
| “100% → 0% gradient-inversion reconstruction” | Legacy SecAgg+ result; excluded from final paper | Do not use as a FedShield final result |
| “20/20 audit rounds” | Legacy on-chain audit; excluded from final paper | Do not use as a FedShield final result |
| “+0.0156% communication overhead” | Legacy audit/SecAgg stack; excluded from final paper | Do not use |
| “FedProx” as final FedShield method | Final paper evaluates FedAvg only | “FedAvg; FedProx is outside the final protocol” |
| “FLTrust 0.90–1.00 attribution” | Legacy/ablation; excluded from final paper | Do not use as a final FedShield result |
| “FedShield deployed” | Offline research pipeline | “Frozen research pipeline; not a deployment system” |
| “FedShield sole author” | Five-person team; Uday is Integration Lead / C1 | “Team member and Integration Lead for the CTI graph layer” |
| “HT-Manager deployed on Azure” | Only Azure VM deployment notes; no live URL/record | “Docker Compose deployment package with Azure VM notes” |
| “HT-Manager 20+ users/events” | No usage metrics | “19 slash commands; single-guild design” |
| “HT-Manager open source” | License is All Rights Reserved | “Public repo for reading/reference; All Rights Reserved” |
| “HackerTroupe 20+ members” | User-confirmed historical peak; current public listings are 9 (website) and 13 (CTFtime) | “Grew HackerTroupe to 20+ members at its peak; current listings show 9–13” |
| “50+ competitions” as personal | User confirmed this is team-level only; 54 CTFtime events; personal participation in all not claimed | “HackerTroupe competed in 50+ competitions (54 CTFtime-listed events, 2025–2026)” |
| “Reduced setup time by 50%” | User confirmed there is no measurement or baseline; claim removed | “Automated CTF curation, workspace setup, participation tracking, and result sync” |
| “169 tests” for MCP Sentinel | v0.1.0 count; current suite is 176 passed, 2 skipped | “176 passed, 2 skipped” |
| “MCP Sentinel detects prompt injection reliably” | Regex heuristics; can be evaded | “Heuristic prompt-injection detection on tool output” |
| “TRENCH 373 tests” | README says 373; metrics says 372 | Re-run `pytest` before quoting a count |
| “TRENCH generalizes across datasets” | Measured collapse (0.0008 on unseen BoT-IoT) | “Strong in-benchmark CL; poor cross-dataset generalization (reported limitation)” |
| “ISC2 CC certified” | User confirmed completed 2026-11-01; credential ID/date still to be recorded | List as certified; add the credential ID/date when available |
| “TryHackMe Top 6%” as certification | It is a platform ranking, not a certification; user confirmed the ranking | “TryHackMe Top 6% ranking (user-confirmed)” |
| “Go / Kubernetes / GCP proficient” | Resume-only; no project evidence found | Remove or label “exposure” |
| “Published at ICDCN 2027” | Draft package only; no acceptance evidence | “Manuscript draft; submission/acceptance unverified” |

---

# 8. Verification Log

| Check | Result | Date |
|---|---|---|
| MCP Sentinel test suite | `python -m pytest -q` → **176 passed, 2 skipped** | 2026-11-01 |
| MCP Sentinel commits | 38; 2 Aug – 2 Oct 2026 | 2026-11-01 |
| MCP Sentinel repo URL | `AppSec-Project-1` → 301 → `MCP-Sentinel` | 2026-11-01 |
| FedShield final statistics | `comparison.json`: +0.1401, CI [0.0727, 0.2074], t=5.78, p=0.00446, Wilcoxon p=0.0625 | 2026-11-01 |
| FedShield final protocol | README: 826,309 rows; 9 graphs; 5 seeds; 256,130 params; exclusions | 2026-11-01 |
| FedShield commit/tag | commit `3972402`, tag `paper-finalization-v1` | 2026-11-01 |
| FedShield Uday commits | 34 `UdayCherri` + 7 `CYB3R-BO1` | 2026-11-01 |
| HT-Manager commits | 33 total: 21 `LUZ1LF3R`, 12 `CYB3R-BO1`; 4–21 Aug 2026 | 2026-11-01 |
| HT-Manager commands | 19 slash commands | 2026-11-01 |
| TRENCH commits/tag | 97 commits; 10 Jul – 18 Sep 2026; tag `v1.0.0-experiments` | 2026-11-01 |
| TRENCH headline | Forgetting 0.081 ± 0.008; accuracy 0.902 ± 0.005; 3 seeds | 2026-11-01 |
| TRENCH test count | README 373/373; metrics 372 — discrepancy unresolved | 2026-11-01 |
| HackerTroupe org | Created 2025-04-30 | 2026-11-01 |
| HackerTroupe role | User-confirmed founder and 2025 lead; 2026 leader is Harshith Bandari | 2026-11-01 |
| HackerTroupe CTFtime | 2025: 985 global / 79 India; 54 events 2025–2026 | 2026-11-01 |
| HackerTroupe members | Current listings: website 9, CTFtime 13; user-confirmed 20+ at peak | 2026-11-01 |
| Competition count | User-confirmed team-level only; 54 CTFtime-listed events | 2026-11-01 |
| HT-Manager setup-time claim | User-confirmed no measurement; 50% claim removed | 2026-11-01 |
| ImaginaryCTF 2025 | Team 215th; Uday 8 solves (misc/pwn/rev) | 2026-11-01 |
| Location | User-confirmed “India — open to relocation”; template still says Hyderabad | 2026-11-01 |
| Certifications | User-confirmed ISC2 CC, TryHackMe Top 6%, JPMorgan simulation, Security Blue Team; credential IDs/dates not recorded | 2026-11-01 |

---
