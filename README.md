# Resume Tailoring Repository

Career/resume management repository for tailoring LaTeX resumes to cybersecurity job opportunities. Uses the resume-tailor skill framework for role-gap analysis, resume tailoring, skill development, and interview preparation.

This is **not** a software codebase — there is no build, test, lint, or typecheck. The work product is tailored LaTeX resumes and supporting application documents.

## Structure

```
.
├── AGENTS.md                              # Compact instruction file for OpenCode sessions
├── PROMPT.md                              # User instruction template (paste job description here)
├── applications/
│   └── <Company>-<Role>/                    # Per-application deliverables
│       ├── job-description.md
│       ├── requirement-matrix.json
│       ├── resume.tex                      # Tailored resume (LaTeX)
│       ├── resume.pdf                      # Compiled resume (PDF)
│       ├── skill-gap-plan.md
│       ├── interview-preparation.md
│       └── validation.json
├── .opencode/
│   └── skills/
│       └── resume-tailor/
│           ├── SKILL.md                    # Full skill instructions
│           ├── career-profile.md            # Authoritative source for identity/education/experience/skills
│           ├── project.md                  # Authoritative source for project metrics/architecture
│           └── resume-template.tex          # Layout reference (do not overwrite)
└── README.md                               # This file
```

## Master Files (Never Modify)

These are authoritative sources of truth and must never be edited — create tailored copies instead:

- `.opencode/skills/resume-tailor/career-profile.md`
- `.opencode/skills/resume-tailor/project.md`
- `.opencode/skills/resume-tailor/resume-template.tex`

## Confidence Levels

Every skill/requirement is classified as one of:
- **VERIFIED** — demonstrated through actual projects or experience
- **PRACTICAL EXPOSURE** — used in labs, CTFs, or limited exercises
- **FOUNDATIONAL** — theoretical knowledge or coursework
- **IN PROGRESS** — currently learning or actively developing
- **GAP** — no established knowledge or evidence

## Compiling a Resume (LaTeX → PDF)

Requires **pdfLaTeX** (e.g., MiKTeX on Windows).

```bash
# From the application directory (e.g., applications/Ontinue-SOC-Intern/)
cd applications/<Company>-<Role>/

# Single compile (sufficient for most cases)
pdflatex -interaction=nonstopmode -halt-on-error resume.tex

# Run twice for cross-references and page count stabilization (recommended)
pdflatex -interaction=nonstopmode -halt-on-error resume.tex
pdflatex -interaction=nonstopmode -halt-on-error resume.tex
```

Target: one page, A4, single-column, black-and-white, ATS-conscious. Check for overfull/underfull box warnings after compilation.

## Existing Application Example

`applications/Ontinue-SOC-Intern/` contains a complete, compiled example to use as reference for structure and formatting.

## Notes

- The `applications/` directory is gitignored — tailored resumes and application documents are kept locally
- Never fabricate skills, projects, certifications, metrics, or experience
- Never present learning activities as professional experience
- A proposed project must never appear in the resume until actually completed
