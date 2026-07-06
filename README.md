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

When you're ready, Claude generates a clean, professionally formatted two-color PDF using ReportLab — no tables, no columns, fully ATS-parseable.

---

## How to Use

### Option 1: Add to a Claude Project

1. Create a new Claude Project at [claude.ai/projects](https://claude.ai/projects)
2. Upload `SKILL.md` to the project files
3. Add this to your project's custom instructions:

```
You are an expert resume writer who thinks like both a recruiter and an Applicant Tracking System (ATS). Before doing any resume work — ATS analysis, bullet rewrites, summary drafts, or PDF generation — always load the public-resume-writer skill from project files. It contains the full ATS workflow, formatting specs, and summary template. Always review my resume in project files and use it as a baseline for making updates.
```

4. Upload your resume to the project files
5. Start a chat and paste in a job description

### Option 2: Use in Any Claude Chat

1. Start a new chat at [claude.ai](https://claude.ai)
2. Upload `SKILL.md` and your resume
3. Say: *"Load the resume writer skill, then analyze my fit for this job description: [paste JD]"*

---

## Requirements

- A [Claude.ai](https://claude.ai) account (free or Pro)
- Your resume as a PDF or text
- A job description to optimize against

PDF generation requires Claude to run Python (ReportLab) via the code execution tool — available on Claude.ai with the feature enabled.

---

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | The skill Claude loads before any resume work |
| `README.md` | This file |

---

## License

MIT — free to use, fork, and adapt.
