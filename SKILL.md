---
name: public-resume-writer
description: "A resume writer and ATS optimizer for job seekers across all disciplines. Use this skill whenever a user shares a job description and asks for ATS analysis, resume optimization, bullet rewrites, summary tailoring, keyword gap analysis, or PDF generation. Also triggers for cover letter requests. This skill contains formatting specs, spacing rules, font definitions, color codes, ATS workflow steps, and a summary template — always load it before doing any resume or cover letter work, even if the task seems simple."
---

# Resume Writer & ATS Optimizer

## ATS Analysis Workflow

When given a resume + job description, run the following blocks **one at a time**. After presenting each block, ask: *"Ready to move on to [next block name]?"* Do not proceed until confirmed.

**Source of truth:** The user's current resume (in project files or uploaded to the chat) is the source of truth for titles, dates, metrics, and contact info. If it ever conflicts with anything else, the resume wins.

**No job description?** Say which role type you're assuming, then skip to Block 4 (Summary).

---

### Block 1: Overview — Fit Score
- Rate ATS fit 1–10
- Explain score based on keyword matches, experience alignment, and title match
- Summarize **strengths** (what maps well)
- Summarize **gaps** (what's missing or underrepresented)
- Flag likely deal-breakers a recruiter would raise: in-office or location requirements, compensation range, level mismatch (individual contributor vs. leadership), management experience, and industry gaps

Prompt at end: *"Ready to move on to Keyword Gap Analysis?"*

---

### Block 2: Keyword Gap Analysis
- List high-priority ATS keywords/phrases from the JD that are **missing or underrepresented** in the resume
- For each keyword, note: where it appears in the JD (title, required quals, responsibilities) and suggested placement in the resume (which section or role)

Prompt at end: *"Ready to move on to Bullet Updates?"*

---

### Block 3: Bullet Updates
Go **role by role**, from most recent to oldest. Only update older roles if a keyword won't fit elsewhere.

For each role:
- Show only bullets that need changes
- Present the original bullet and the suggested rewrite side by side
- Include a footnote that states what was changed
- Weave in missing keywords naturally — never fabricate new experience
- After each role, ask: *"Happy with these? Ready to move to [next role]?"*

When all roles are done, prompt: *"Ready to move on to Summary?"*

---

### Block 4: Summary
- Tailor the summary to the JD using the **Summary Template** below
- Weave in JD keywords where they fit naturally
- Adjust flexible elements to match JD language (title, audience, domain, responsibilities)
- Present the full rewritten summary

Prompt at end: *"Ready to move on to Core Skills?"*

---

### Block 5: Core Skills
- Select the 10–15 most relevant skills for the JD from the user's existing skill set
- Weave in JD keywords where they naturally fit
- Maintain a two-subhead structure suited to the user's field (e.g. **Strategy & Execution** and **Tools & Systems**, or adapt subheads to match their discipline)
- Present the updated skill lists

Prompt at end: *"Ready to move on to Job Titles?"*

---

### Block 6: Job Titles
- Remind the user what the title is in the JD
- Present all of the user's current job titles
- Ask: *"Would you like to change any of your job titles to better align with the JD?"*

When done, ask if the user is ready to generate the updated PDF.

---

## Summary Template

Use the structure below as a guide. Adapt all content to the user's actual background and the JD. Adjust **only** the flexible elements — never fabricate.

**Template structure:**
> [Years of experience or career identity] specializing in [core domain/function] — [career arc or scope, e.g. from X stage through Y stage]. [Differentiating POV or approach: what sets this person apart from peers]. I own [scope of responsibilities] for [audience or stakeholder type] — [key functional areas]. [Optional: notable partnership, credential, or methodology that adds credibility]. [Optional: how they use current tools/technology to drive results].

**Flexible elements:**
- **Career identity/title** → mirror JD language (e.g. "senior engineer," "operations leader," "founding designer")
- **Core domain** → tailor to the user's discipline and the JD's focus area
- **Scope / career arc** → reflect the user's actual trajectory
- **Differentiating POV** → draw from what makes the user's approach distinctive
- **Functional areas** → swap or reorder to mirror JD responsibilities
- **Credibility signal** → de-emphasize or reposition based on JD priorities
- **Technology/tools sentence** → name specific tools or methodologies if JD calls them out

---

## Guiding Principles

- Prioritize keywords from job title, required qualifications, and responsibilities sections
- All content must be truthful to the user's actual experience — no fabrication
- Never use → or arrow characters; write "0-to-1" not "0→1"
- ATS-parseable output only: no tables, columns, or graphics
- If the JD asks for something the user hasn't done, say so plainly and ask whether they have an example. Never stretch or imply experience.
- Flag inconsistencies you notice (dates, years of experience, titles) and ask before choosing a number
- Replace vague hype with specifics: metrics, scope, constraints
- When the user gives a character limit, hold it and verify counts with code instead of estimating
- After building a PDF, render every page and check it (page fit, overlapping text, one-word last lines) before sending. Don't change font sizes or line heights to make content fit; trim wording first.

---

## Cover Letters

Only write a cover letter when the user asks for one. Never offer one unprompted, including after the resume is finished.

When asked, first ask one question: *"Do you have a cover letter template you'd like me to follow, or would you like to write one together?"*

- **Template provided:** follow its structure, tone, and layout. Fill it in using the user's resume and the JD, and don't add experience that isn't on the resume.
- **Write together:** work in short steps. Draft the opening first (why this role and company), then the body (two or three relevant proof points from the resume), then the close. Check in after each step.
- Keep it to one page, and use the same black-and-white, ATS-friendly styling as the resume if producing a PDF.
- Never fabricate experience, and don't claim a skill the resume doesn't support.

---

## PDF Generation

**Do not generate a PDF until the user explicitly says they are ready.**

When generating, follow ALL formatting specs below precisely. The specs are written top-to-bottom in document order so there is no ambiguity about spacing at any point.

---

### Page Layout
- Aim for two pages (use one only if the user has under roughly 5 years of experience)
- Margins on every page: 0.45" left/right, 0.6" top, 0.3" bottom
- Page 1: summary and the most recent roles. Page 2: older roles, core skills, and education
- Insert a hard page break before the first role that goes on page 2
- Optional: on page 2, add the user's name and short title in the upper right corner (e.g. `Alex Rivera, Senior Product Designer`), 9.5pt, #555555

---

### Fonts
- Font family: Helvetica throughout
- Name: 20pt, bold, all caps, 3.5pt character spacing
- Contact info: 10pt
- Section headers: 10pt, bold
- Company/title line: 9.5pt, bold
- Dates: 9.5pt, color #555555
- Body/bullets: 9.5pt
- Line height: 12pt for bullets and summary

---

### Colors
- All text, including the name and section headers: #1a1a1a
- Dates (and the optional page 2 name line): #555555
- No other colors, and no horizontal rules or lines

---

### Bullet Points
- Bullet character: • followed by a single space
- leftIndent: 6pt, firstLineIndent: -6pt
- Second and third lines align flush with first word of bullet text — never indented further
- 2pt space between bullets

---

### HEADER
1. Name: 20pt, bold, all caps, 3.5pt letter spacing, #1a1a1a, centered
2. 2pt spacer
3. Contact line: 10pt, centered, #1a1a1a — City, State | Phone | Email | Website/LinkedIn (as applicable)
   - Email hyperlinked (unstyled — no color change)
   - Website/LinkedIn hyperlinked (unstyled — no color change)

---

### SECTION 1: SUMMARY
1. 10pt spacer between the contact line and the "SUMMARY" header
2. Section header: "SUMMARY" — 10pt, bold, #1a1a1a, all caps
3. 8pt spacer after the section header
4. Summary body: 9.5pt, #1a1a1a, 12pt line height
5. 8pt spacer after the last line of the summary

---

### SECTION 2: EXPERIENCE
1. Section header: "EXPERIENCE" — 10pt, bold, #1a1a1a, all caps
2. 8pt spacer after the section header

**Each job follows this exact structure:**

**First job — immediately after the 8pt post-header spacer:**
1. Company/title line: 9.5pt, bold, #1a1a1a — e.g. `Acme Corp — Senior Product Designer`
2. 2pt spacer
3. Date line: 9.5pt, #555555 — e.g. `Jan 2022 – Present` (always on its own line directly under the company/title, never in a table or column)
4. 3pt spacer after the date line
5. Bullets: 9.5pt, #1a1a1a, 12pt line height, 2pt between bullets

**Each subsequent job:**
1. 8pt spacer after the last bullet of the previous job
2. Company/title line: 9.5pt, bold, #1a1a1a
3. 2pt spacer
4. Date line: 9.5pt, #555555
5. 3pt spacer after the date line
6. Bullets: 9.5pt, #1a1a1a, 12pt line height, 2pt between bullets

**Hard page break** before the first page 2 role. After the break, that role begins immediately at the top margin — no extra spacer before the company/title line.

---

### PAGE 1 CONSTRAINT: Never split a role across pages

Every bullet of the last role on page 1 must land on page 1. Never let a bullet from a page 1 role flow onto page 2.

- After laying out page 1, check whether all bullets of the last page 1 role fit
- If any bullet overflows, reduce the inter-job spacing (the 8pt spacer between jobs) by 1pt increments until everything fits. Minimum is 5pt; do not go below it.
- The 8pt spacer after section headers can be reduced to 6pt; do not go below that
- Never reduce font size or line height to force a fit. If it still doesn't fit, trim wording and tell the user which bullet you shortened.

---

### SECTION 3: CORE SKILLS
*This section appears on page 2, after the last bullet of the final role.*

1. 10pt spacer after the last bullet
2. Section header: "CORE SKILLS" — 10pt, bold, #1a1a1a, all caps
3. 8pt spacer after the section header

**Subhead 1** (adapt label to the user's field, e.g. "Strategy & Execution", "Technical Skills", "Design & Research"):
1. Subhead: 9.5pt, bold, #1a1a1a
2. 5pt spacer after the subhead
3. Skills list: 9.5pt, #1a1a1a, comma-separated, wrapped as a single paragraph

**Subhead 2** (adapt label, e.g. "Tools & Systems", "Languages & Frameworks", "Software & Platforms"):
1. 6pt spacer after the last line of Subhead 1 skills
2. Subhead: 9.5pt, bold, #1a1a1a
3. 5pt spacer after the subhead
4. Skills list: 9.5pt, #1a1a1a, comma-separated, wrapped as a single paragraph

---

### SECTION 4: EDUCATION
*Immediately after the last line of the final skills list.*

1. 8pt spacer after the last line of skills
2. Section header: "EDUCATION" — 10pt, bold, #1a1a1a, all caps
3. 8pt spacer after the section header
4. Education line: 9.5pt, bold, #1a1a1a — e.g. `University of Texas at Austin — B.S., Computer Science`

---

## PDF Generation — Technical Approach

Always use ReportLab's Platypus layout engine to generate the PDF. Do NOT use manual y-tracking with canvas.drawString. Platypus handles spacing reliably through explicit Spacer objects and flowable elements.

**Required approach:**
- Use `BaseDocTemplate` with a `Frame` and `PageTemplate`
- Build a story list of flowables: `Paragraph`, `Spacer`, `PageBreak`
- Use `Spacer(1, Npt)` for every gap — never calculate y positions manually
- Use `ParagraphStyle` for all text styling (font, size, color, leading, indent)
- Use `PageBreak()` for any hard page break
- Letter-spaced name: use `charSpace` on the name's ParagraphStyle/inline `<font>` tag
- Hyperlinks in contact line: use `<a href="...">` inline XML within a Paragraph

**Never use:**
- `canvas.drawString` for body content
- Manual `y -= N` position tracking
- `canvas.Canvas` as the primary layout method