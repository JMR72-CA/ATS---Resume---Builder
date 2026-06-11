# ATS Resume Builder — a Claude Agent Skill

*A production-ready AI skill that rewrites a resume in the exact language of a target job posting — engineered to pass automated ATS filters **and** win a recruiter's 6-second scan. Built on senior-headhunter methodology and calibrated for the Canadian job market.*

**What this project demonstrates:** AI agent/skill design · structured methodology · domain expertise in recruiting & ATS systems · Canadian-market knowledge · turning a fuzzy goal ("get hired") into a repeatable, documented process.

---

## The problem it solves

Most resumes die in one of two places: an **ATS filter** that never surfaces them to a human, or a **recruiter** who skims for six seconds and moves on. This skill is built to open both gates at once — keyword-matched and structurally clean for the machine, results-first and scannable for the person.

> One goal: get the interview. Everything else — formatting, keywords, structure, tone — is in service of that.

## How it works — a 9-step framework

Intake → deconstruct the job posting (extract ATS keywords + must-haves) → audit the candidate's real background against those requirements → build a Canadian-standard resume architecture → write every bullet with an **X + Y = Z** (action + metric + result) formula → optimize for ATS keyword density and formatting compliance → final human + machine passes.

Each engagement produces: an **ATS-clean version**, a **human-readable version**, a **keyword-gap report**, and **tailoring notes** explaining the positioning decisions.

## Canadian-first by design

- No photo, DOB, or marital status (Canadian Human Rights Act compliance)
- City + Province format, Canadian English spelling
- Recruiter-tone calibration (evidence over assertion; understated confidence)
- Government-application guidance + credential cross-referencing (PMP, CPA, P.Eng., Red Seal, CHRP…)

## Built on the Agent Skills standard

A portable Claude skill: a core `SKILL.md` plus a `references/` library — ATS platform rules (Workday, Taleo, Greenhouse, Lever, iCIMS), a transferable-skills matrix, action verbs by sector, Canadian market standards, and per-sector guides. Installable on Claude.ai, Claude Code, or via the API.

## Repo contents

```
ats-resume-builder/
├── SKILL.md                          ← core skill instructions
└── references/
    ├── ats-systems.md                ← platform rules (Workday, Taleo, Greenhouse, Lever, iCIMS…)
    ├── transferable-skills-matrix.md ← cross-sector translation tables
    ├── action-verbs.md               ← verbs by sector and function
    ├── canadian-market-standards.md  ← legal, tone, regional, government norms
    └── sectors/                       ← per-sector guides (project management, property operations…)
```

Full installation and usage guide: see [`ats-resume-builder/README.md`](ats-resume-builder/README.md).

---

*Built by Jorge Montenegro. Connect: [LinkedIn](https://www.linkedin.com/in/jorge-montenegro-pmp-828b99135).*
