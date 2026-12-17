# Resume Writer & ATS Optimizer — Claude Skill

A Claude skill that turns your resume into an ATS-optimized, job-specific document — and generates a polished PDF. Works for any discipline or career level.

---

## What It Does

Give Claude your resume and a job description. The skill runs a structured, block-by-block workflow that walks you through every layer of optimization before generating a final PDF.

**Workflow blocks:**
1. **Fit Score** — ATS fit rating (1–10) with strengths and gaps
2. **Keyword Gap Analysis** — missing/underrepresented JD keywords and where to add them
3. **Bullet Updates** — role-by-role rewrites with original vs. suggested side by side
4. **Summary** — tailored rewrite using a flexible summary template
5. **Core Skills** — updated skill list prioritized for the JD
6. **Job Titles** — optional title alignment to match JD language

Each block is presented one at a time. You confirm before moving on — nothing gets changed without your approval.

---

## PDF Output

When you're ready, Claude generates a clean, professionally formatted, black-and-white PDF using ReportLab — no tables, no columns, fully ATS-parseable.

---

## How to Use

### Option 1: Add to a Claude Project

1. Create a new Claude Project at [claude.ai/projects](https://claude.ai/projects)
2. Install the skill: in Claude, go to **Settings → Skills** and upload `public-resume-writer.skill`. (If your plan doesn't support skills, upload `SKILL.md` to the project files instead.)
3. Copy the instructions from [`project-instructions.md`](project-instructions.md) into your project's custom instructions, and fill in the bracketed spots
4. Upload your resume to the project files
5. Start a chat and paste in a job description

The project instructions handle setup and how you like to work. The skill holds the workflow, formatting, and working rules, so each rule lives in one place.

### Option 2: Use in Any Claude Chat

1. Start a new chat at [claude.ai](https://claude.ai)
2. Upload `SKILL.md` and your resume
3. Say: *"Load the public-resume-writer skill, then analyze my fit for this job description: [paste JD]"*

---

## Requirements

- A [Claude.ai](https://claude.ai) account
- Your resume as a PDF or text
- A job description to optimize against

PDF generation requires Claude to run Python (ReportLab) via the code execution tool — available on Claude.ai with the feature enabled.

---

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | The skill's source: the instructions Claude loads before any resume work |
| `public-resume-writer.skill` | The same skill packaged for upload in Settings → Skills |
| `project-instructions.md` | Copy-and-paste custom instructions for your Claude Project |
| `LICENSE` | MIT license |
| `README.md` | This file |

---

## License

MIT — free to use, fork, and adapt.
