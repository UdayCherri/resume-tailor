
## Source of Truth

Use these files as the authoritative career information:

- `career-profile.md`: professional identity, education,
  experience, skills, certifications, achievements.
- `project.md`: technical project details, contributions,
  architecture, technologies, results, and evidence.
- `resume-template.tex`: existing LaTeX resume structure
  and starting content.

Never assume that information from a previous conversation
is available.

## Evidence and Accuracy

- Never invent experience, metrics, project contributions,
  certifications, or technical expertise.
- Treat unverified information as unverified.
- Do not turn exposure into proficiency.
- Do not claim team accomplishments as individual work
  without confirming my contribution.
- Keep numerical results traceable to their source.
- If important information is missing, ask me rather
  than fabricating it.

## Resume Generation

- Use the existing LaTeX structure and visual style.
- Create a copy for each application.
- Never overwrite the master resume or career files.
- Prioritize content according to the supplied job description.
- Preserve accurate contact details, dates, and links.
- Prefer relevant technical evidence over generic skill lists.
- Aim for one page without sacrificing important evidence.
- Do not add visual decorations, skill bars, or unnecessary sections.

## Output

Save each application separately:

applications/
    Company-Role/
        job-description.md
        resume.tex
        resume.pdf

Compile with pdfLaTeX if available.

After generation, report:
1. Which projects were prioritized.
2. Which job requirements were matched.
3. Any significant requirements without supporting evidence.
4. Whether the PDF compiled successfully.
