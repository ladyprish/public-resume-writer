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

Works the same in Claude on the web ([claude.ai](https://claude.ai)) and in the Claude desktop app.

### Step 1: Install the skill

1. Open Claude (web or desktop app) and find **Customize** in the left sidebar. If your sidebar shows **Plugins** instead, use that.
2. Add the skill:
   - **If you see Customize → Skills:** click **+**, then **+ Create skill**, then **Upload a skill**.
   - **If you see Plugins:** click **Add**, then **Upload plugin**.
3. Upload `public-resume-writer.skill`. It's a ZIP file with the skill folder inside; if the uploader rejects the file, rename it to `public-resume-writer.zip` and try again.
4. Confirm **public-resume-writer** appears in your list and is toggled on.

Menu names change from time to time. If yours look different, see [Claude's guide to using skills](https://support.claude.com/en/articles/12512180-using-skills-on-claude-ai).

**Can't install skills?** You can skip Step 1 and upload `SKILL.md` along with your resume to a project or chat instead (see Option 2 below).

### Step 2, Option 1: Use a Claude Project (recommended)

1. Create a new Project (in the **Projects** section of the web app or desktop app)
2. Copy the instructions from [`project-instructions.md`](project-instructions.md) into the project's custom instructions, and fill in the bracketed spots
3. Upload your resume to the project files
4. Start a chat in the project and paste in a job description

The project instructions handle setup and how you like to work. The skill holds the workflow, formatting, and working rules, so each rule lives in one place.

### Step 2, Option 2: Use in any chat

1. Start a new chat
2. Attach your resume (and `SKILL.md` if you didn't install the skill)
3. Say: *"Load the public-resume-writer skill, then analyze my fit for this job description: [paste JD]"*

---

## Requirements

- A Claude account, using Claude on the web or the desktop app
- Skills available on your plan. Custom skills may be turned off by your organization if you're on a Team or Enterprise plan.
- Your resume as a PDF or text
- A job description to optimize against

PDF generation requires Claude to run Python (ReportLab) via code execution, so make sure code execution is enabled in your settings.

---

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | The skill's source: the instructions Claude loads before any resume work |
| `public-resume-writer.skill` | The same skill packaged for upload under Customize → Skills (or Plugins) |
| `project-instructions.md` | Copy-and-paste custom instructions for your Claude Project |
| `LICENSE` | MIT license |
| `README.md` | This file |

---

## License

MIT — free to use, fork, and adapt.
