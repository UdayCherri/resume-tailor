# AGENTS.md — Resume Tailoring Repo

This is a career/resume management repository, NOT a software codebase. There is no build, test, lint, or typecheck. The work product is tailored LaTeX resumes and supporting application documents.

## Master files — NEVER modify

These are the authoritative sources of truth and must never be edited:
- `.opencode/skills/resume-tailor/career-profile.md` — identity, education, experience, skills, certifications, links
- `.opencode/skills/resume-tailor/project.md` — project architecture, contributions, numerical results (authoritative for metrics)
- `.opencode/skills/resume-tailor/resume-template.tex` — layout/reference only, not a source of truth

Create tailored copies under `applications/<Company>-<Role>/` instead.



## Confidence levels (used in career-profile.md / project.md)

Classify every claim before using it:
- **VERIFIED** — supported by a repository, report, live re-run, or public profile
- **PRACTICAL EXPOSURE** — used in labs, CTFs, exercises, or limited practical work
- **FOUNDATIONAL** — theoretical knowledge or coursework
- **IN PROGRESS** — currently learning
- **GAP** — no established evidence

Never promote a lower-confidence claim to a higher one. Never present exposure as proficiency. Never turn a team result into individual work without confirmed contribution.

## Honesty rules (non-negotiable)

- Never fabricate employment, projects, skills, certifications, metrics, or responsibilities
- Never present learning activities as professional experience
- Never add an unacquired skill to the resume as an established competency
- A proposed project must never appear in the resume until actually completed
- Self-reported items (e.g., THE RED USERS internship, individual CTF placements) must be phrased generically or attributed to verified team results only

## Tailoring workflow

1. Read `PROMPT.md` — it is the user's instruction template. Paste the job description into its `JOB DESCRIPTION` section.
2. Read `career-profile.md` and `project.md` thoroughly before writing anything.
3. Create `applications/<Company>-<Role>/` with these 7 files:
   - `job-description.md`
   - `requirement-matrix.json`
   - `resume.tex`
   - `resume.pdf`
   - `skill-gap-plan.md`
   - `interview-preparation.md`
   - `validation.json`
4. Classify every requirement into VERIFIED / PRACTICAL EXPOSURE / FOUNDATIONAL / IN PROGRESS / GAP.
5. Verify every resume claim against career records before finishing.

## LaTeX compilation

- Engine: `pdfLaTeX` (MiKTeX on Windows)
- Command: `pdflatex -interaction=nonstopmode -halt-on-error resume.tex`
- Run twice (cross-references / page count stabilization)
- Target: one page, A4, single-column, black-and-white, ATS-conscious
- Check for overfull/underfull warnings and confirm page count after compile

## Key files and locations

| File | Purpose |
|------|---------|
| `PROMPT.md` | User instruction template for tailoring a new application |
| `.opencode/skills/resume-tailor/SKILL.md` | Full skill instructions (gap analysis, tailoring rules) |
| `.opencode/skills/resume-tailor/career-profile.md` | Authoritative source for identity, education, experience, skills |
| `.opencode/skills/resume-tailor/project.md` | Authoritative source for project metrics and architecture |
| `.opencode/skills/resume-tailor/resume-template.tex` | Layout reference (do not overwrite) |
| `applications/<Company>-<Role>/` | Per-application deliverables |

## Existing application example

`applications/Ontinue-SOC-Intern/` contains a complete, compiled example (resume.tex + resume.pdf, 1 page, no warnings) to use as a reference for structure and formatting.
