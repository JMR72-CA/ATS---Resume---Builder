# ATS Systems Reference Guide
### Platform-Specific Rules for Resume Optimization

---

## How ATS Systems Work (Overview)

Applicant Tracking Systems parse resumes by:
1. **Extracting text** — stripping formatting, reading raw content
2. **Matching keywords** — comparing against job description and required criteria
3. **Scoring candidates** — ranking by match percentage
4. **Filtering** — auto-rejecting below a threshold (typically set by the employer, often 70–80%)

The recruiter only sees resumes that survive this filter. Your resume must be machine-readable *first*, human-compelling *second*.

---

## Major ATS Platforms & Specific Rules

### Workday
**Used by:** Major corporations, enterprise companies, large Canadian banks, government contractors
**Parsing behavior:**
- Strips ALL formatting — no columns, no tables, no text boxes
- Reads headers sequentially — section order matters
- Date parsing: prefers "Month Year" format (e.g., "January 2022")
- PDF support is inconsistent — **.docx recommended for upload**
- Skills section heavily weighted — keyword matching prioritized here
**Tips:**
- Use a single-column layout for Workday submissions
- Spell out acronyms on first use: "Project Management Professional (PMP)"
- Avoid headers inside text boxes — Workday ignores them

### Taleo (Oracle)
**Used by:** Large Canadian employers, government, healthcare, financial services
**Parsing behavior:**
- One of the oldest and most literal parsers — exact keyword matching
- Column layouts cause serious parsing errors — everything gets scrambled
- Does NOT read text inside tables
- Strong preference for .docx over PDF
- Employment history must have clean, parseable date ranges
**Tips:**
- Single-column only, always
- Repeat key terms in multiple sections (summary + skills + bullets) — Taleo scores frequency
- Use standard job titles — Taleo cross-references against a title database

### Greenhouse
**Used by:** Tech companies, startups, scale-ups, some mid-market firms
**Parsing behavior:**
- More modern parser — handles PDF and .docx well
- Better at reading two-column layouts than legacy systems
- LinkedIn import supported — keep LinkedIn consistent
- Skills sections parsed with semantic matching (not just exact keywords)
**Tips:**
- PDF acceptable here
- Can use slightly more modern formatting (subtle dividers, bold headers)
- Still avoid text boxes and graphics
- GitHub, portfolio links are parsed and displayed — include them

### Lever
**Used by:** Tech, SaaS, marketing agencies, creative firms
**Parsing behavior:**
- Very modern — handles most formatting
- Strong semantic matching — synonyms and related terms recognized
- Social profiles prominently parsed
**Tips:**
- PDF works fine
- Mild formatting (bold, italic) acceptable
- Include LinkedIn and portfolio URLs — they display in candidate profile

### iCIMS
**Used by:** Healthcare, manufacturing, logistics, some Canadian municipalities
**Parsing behavior:**
- Moderate parser quality — somewhere between Taleo and Greenhouse
- Tables cause partial parsing issues — avoid them
- Skills and certifications sections weighted heavily
- Date parsing: consistent with Month Year format
**Tips:**
- Single column safest
- Certification section should be explicit and detailed
- Healthcare roles: include full credential names (e.g., "Registered Nurse (RN)" not just "RN")

### BambooHR
**Used by:** SMBs, mid-market companies, some non-profits
**Parsing behavior:**
- Lighter ATS functionality — more of an HRIS than a true ATS
- Less strict parsing — focus more on human readability
- Often used with a manual review process
**Tips:**
- Can use more visual formatting here
- PDF acceptable and common
- Focus more on human impact than keyword density

### Jobvite
**Used by:** Mid-size companies, some Canadian tech, retail
**Parsing behavior:**
- Social media integration — pulls LinkedIn data
- Moderate parsing quality
- Skills endorsements and LinkedIn activity sometimes factored
**Tips:**
- Ensure LinkedIn is consistent with resume
- Include social profiles in header

### SmartRecruiters
**Used by:** Global companies, enterprise, some Canadian subsidiaries
**Parsing behavior:**
- Modern, AI-enhanced parsing
- Good PDF and .docx support
- Semantic keyword matching
**Tips:**
- Less restrictive formatting
- Focus on content quality — semantic matching rewards natural language

---

## Universal ATS Rules (Apply to All Platforms)

### NEVER Include in ATS Submissions:
- ❌ Photos or headshots
- ❌ Logos or icons
- ❌ Charts or infographics
- ❌ Tables (use tab-separated or plain text lists instead)
- ❌ Text boxes (content invisible to parsers)
- ❌ Headers and footers with key information (often not parsed)
- ❌ Columns (single column is always safest)
- ❌ Special characters used as decorative bullets (✦ ★ ◆) — use • or simple dashes
- ❌ Fancy fonts — stick to Arial, Calibri, Times New Roman, Garamond
- ❌ Embedded hyperlinks as the only form of information (print the URL)

### ALWAYS Include:
- ✅ Clean section headers (bold, standard names)
- ✅ Consistent date formatting throughout
- ✅ Job titles that match or closely resemble industry-standard titles
- ✅ Spelled-out acronyms on first use
- ✅ Keywords from the job posting — verbatim where possible
- ✅ City and Province (Canadian standard — not full address)
- ✅ Professional email address

---

## ATS Keyword Scoring Strategy

### Tier 1 — Must-Have Keywords (Critical)
These appear in the job title, required qualifications, or are repeated 3+ times in the posting. **They must appear verbatim** in your resume, ideally in:
- Professional Summary
- Core Competencies section
- Job experience bullets (at least once)

### Tier 2 — High-Value Keywords
Appear once or twice in the posting, in preferred qualifications. **Include where natural** — don't force them.

### Tier 3 — Contextual Keywords
Industry jargon, adjacent skills, tools. **Include in skills section** even if not in the specific posting — builds match breadth.

### Keyword Placement Priority (Highest to Lowest)
1. Professional Summary — highest ATS weight
2. Core Competencies / Skills section
3. Most recent job title and bullets
4. Earlier experience bullets
5. Education section

---

## Testing Your Resume Against ATS

Before submitting, recommend the user test with:
- **Jobscan.co** — paste job description + resume, get match score and missing keywords
- **Resume Worded** — ATS scoring + LinkedIn alignment
- **SkillSyncer** — fast keyword gap analysis
- **RezScore** — basic readability and ATS score

Target score: **75%+ match** on Jobscan before submitting to any role.

---

## ATS vs. Human Version Strategy

| Version | Format | Optimized For | When to Use |
|---------|--------|--------------|-------------|
| ATS Version | .docx, single column, no graphics | Keyword matching, parsing accuracy | Online applications, job boards, company portals |
| Human Version | PDF, polished layout, subtle design | Visual hierarchy, 6-second scan, recruiter impression | Email directly to recruiter, LinkedIn, networking referrals, in-person |

**Always produce both.** Never submit the ATS version to a human directly — it looks unpolished. Never submit the human PDF version through an ATS portal — it may not parse correctly.
