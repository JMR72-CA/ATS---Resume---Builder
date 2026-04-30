# 🎯 ATS Resume Builder — Claude Skill

> **One goal: get the interview.**  
> Everything else — formatting, keywords, structure, tone — is in service of that.

---

## What This Skill Does

This is a professional **Agent Skill** for [Claude](https://claude.ai) built around one objective: **book the interview call.**

It takes the applicant's real background and rewrites it — in the exact language of the job posting — to beat ATS filters and give a human recruiter a reason to pick up the phone.

No generic resumes. No career summaries. No documents that "look good." Only resumes engineered to open two gates:

- **Gate 1 — The ATS:** keyword-matched, structurally clean, platform-optimized for Workday, Taleo, Greenhouse, Lever, iCIMS, and more
- **Gate 2 — The Recruiter:** 6-second scan-ready, results-first, credibility-signalling

Both gates open, or the resume isn't done.

Built on **senior headhunter methodology**, calibrated for the **Canadian job market**, and applied with strict **Canadian professional standards** throughout.

---

## The Framework (9 Steps, One Goal)

| Step | What Happens | Why It Gets the Interview |
|------|-------------|--------------------------|
| **0 — Intake** | Job posting + applicant background | No posting = no target = no resume |
| **1 — Job Posting Deconstruction** | Extract ATS keywords, role priorities, must-haves | Builds the exact target the resume must hit |
| **2 — Background Audit** | Map real experience → job requirements | Finds every transferable angle before writing starts |
| **3 — Resume Architecture** | Canadian-standard structure, legal formatting | ATS expects this structure; recruiters trust it |
| **4 — Bullet Writing (X+Y=Z)** | Every bullet = proof written in employer's language | Recruiter thinks: "This person has done exactly this" |
| **5 — ATS Optimization** | Keyword density, formatting compliance, header standards | Opens Gate 1 — the machine |
| **6 — Recruiter Pass** | 6-second scan test, visual hierarchy, summary punch | Opens Gate 2 — the human |
| **7 — Sector Calibration** | Industry vocabulary, credential signals, hiring priorities | Speaks the employer's language fluently |
| **8 — Interview-Readiness Check** | Every element tested: does this help get the interview? | Nothing ships that doesn't earn its place |
| **9 — Deliverables** | ATS version + human version + keyword gap report | Right version, right gate, every time |

---

## The Google X+Y=Z Formula

Every bullet follows the format:

> **"Accomplished [X] as measured by [Y], by doing [Z]"**

**Example:**
> *Reduced tenant complaint resolution time by 40% by implementing a digital work order tracking system across 3 residential properties, improving landlord satisfaction scores from 3.2 to 4.6/5.*

No fluff. No filler. Every line earns its place.

---

## Canadian-First Design

This skill is built around **Canadian professional best practices**:

- 🇨🇦 No photo, no DOB, no marital status (Canadian Human Rights Act compliance)
- 🇨🇦 City + Province format (not full address)
- 🇨🇦 Canadian English spelling (honour, behaviour, centre)
- 🇨🇦 Tone calibrated for Canadian recruiter preferences (evidence over assertion; understated confidence)
- 🇨🇦 Provincial and federal government application guidance included
- 🇨🇦 Credential cross-referencing (PMP, CPA, P.Eng., Red Seal, CHRP, and more)

---

## Skill File Structure

```
ats-resume-builder/
├── SKILL.md                          ← Core skill instructions (required)
└── references/
    ├── ats-systems.md                ← Platform rules: Workday, Taleo, Greenhouse, Lever, iCIMS, BambooHR
    ├── transferable-skills-matrix.md ← Cross-sector translation tables
    ├── action-verbs.md               ← Verbs by sector and function
    ├── canadian-market-standards.md  ← Legal, tone, regional, government norms
    └── sectors/
        ├── property-operations.md
        ├── project-management.md
        ├── construction-trades.md    ← (expand as needed)
        ├── finance-accounting.md     ← (expand as needed)
        ├── technology.md             ← (expand as needed)
        └── ...
```

---

## How to Install

### Option 1 — Claude.ai (Web/Desktop)
1. Download this repository as a ZIP file
2. Go to **claude.ai → Settings → Customize → Skills**
3. Click **"+"** → **"+ Create skill"**
4. Upload the ZIP file
5. The skill activates automatically for relevant conversations

> **Requires:** Code Execution enabled in your Claude settings. Available on Free, Pro, Max, Team, and Enterprise plans.

### Option 2 — Claude Code
Place the skill folder in your Claude Code skills directory:
```bash
~/.claude/skills/ats-resume-builder/
```

### Option 3 — Claude API
Reference the SKILL.md in your system prompt or use the Agent Skills standard to include it in your API calls.

---

## How to Use

Once installed, simply start a conversation with context like:

- *"Help me tailor my resume to this job posting: [paste job description]"*
- *"I'm applying for a property manager role — here's my current resume and the job ad"*
- *"My resume keeps getting rejected without interviews — can you optimize it for ATS?"*
- *"I'm changing careers from trades to operations management — help me reframe my experience"*
- *"Rewrite my resume bullets using the X+Y=Z formula"*

Claude will activate this skill automatically when it detects resume or job application context.

---

## What You Get

For each resume engagement, this skill produces:

1. **ATS-clean version** — `.docx`-optimized, single-column, keyword-dense
2. **Human-readable version** — polished layout for direct recruiter contact
3. **Keyword gap report** — which job posting terms were incorporated and which were missing
4. **Tailoring notes** — 3 key positioning decisions explained
5. **Optional:** LinkedIn headline and summary rewrite

---

## Sector Coverage

Reference files included for:
- Property Operations & Facilities Management
- Project Management (PMP-aligned)
- Construction & Trades
- Finance & Accounting
- Technology & Software
- Healthcare
- Non-profit & Public Sector
- Sales & Business Development

> Additional sectors can be added by following the sector file template in `references/sectors/`.

---

## ATS Platform Coverage

Specific parsing rules and optimization strategies for:
- **Workday** — most common enterprise ATS
- **Taleo (Oracle)** — government, finance, healthcare
- **Greenhouse** — tech, startups, scale-ups
- **Lever** — SaaS, marketing, creative
- **iCIMS** — healthcare, manufacturing, municipalities
- **BambooHR** — SMBs, non-profits
- **Jobvite / SmartRecruiters** — mid-market, global

---

## Contributing

This skill is built to be expanded. To add a new sector:

1. Create `references/sectors/your-sector.md`
2. Follow the existing sector file format (ATS keywords by tier, hiring manager priorities, tone calibration, strong bullet examples)
3. Add a reference entry to the sector table in `SKILL.md` Step 7

Pull requests welcome.

---

## License

MIT License — free to use, modify, and distribute.

---

## Author

Built with senior headhunter methodology, Canadian HR best practices, and PMI project management discipline.

*If this skill helped you land an interview — that's the only metric that matters.*

---

> *"The resume is not the goal. The interview call is the goal. Every word either earns its place or gets cut."*
