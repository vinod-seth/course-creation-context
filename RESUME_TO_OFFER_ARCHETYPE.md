---
description: Creation context for Resume-to-Offer courses — candidate-specific, company-targeted interview preparation generated from a resume and a target role
tags: [resume-to-offer, interview-prep, course-archetype, personalization]
last_verified: 2026-07-31
---

# Resume-to-Offer: Course Archetype Context

## 1. What Makes This Archetype Different

A technical course **teaches a subject**. A Resume-to-Offer course **reverse-engineers a specific hiring bar** from two inputs and closes the gap between them:

```
INPUT A: this candidate's resume  ─┐
                                   ├──►  gap analysis  ──►  derived syllabus
INPUT B: that company's loop      ─┘
```

Three consequences follow, and every rule in this archetype descends from them:

| Property | Technical course | Resume-to-Offer course |
|---|---|---|
| **Syllabus** | Fixed, authored in advance | **Derived** from the resume × company diff |
| **Audience** | Many learners, one curriculum | **One candidate.** Two people targeting the same company get different courses |
| **Success** | Learner understands the subject | Candidate **survives interrogation** on claims they already made in writing |
| **Content source** | The domain | The candidate's own artifacts + verifiable company facts |
| **Failure mode** | Learner is confused | Candidate is **caught overclaiming**, prepared for the wrong loop, or **left with a diagnosed gap and no way to close it** |

The defining constraint: **the candidate has already made written claims.** A resume is a set of assertions that an interviewer will audit. This archetype does not teach new material first — it first makes the candidate defensible on what they already wrote.

---

## 2. The Chapter Pipeline

Chapters are generated in this order because each consumes the previous one's output. Do not reorder; a study plan written before the gap map is a guess.

### Chapter 0 — Target Lock
Establishes what everything downstream is conditioned on. Without this, the course is generic and therefore worthless.

**Captures:** company · role title · level (e.g. L4/SDE-1/AS-I) · team or org if known · location/geo · JD text · recruiter-supplied process notes · timeline to interview.

**Rule:** every unknown is recorded as an explicit `[UNKNOWN: …]`, never silently assumed. Level in particular drives the entire bar — an unstated level makes the whole dossier untrustworthy.

### Chapter 1 — Company Dossier
The loop as it actually runs: round count and order, duration, format, what each round *scores*, who conducts it, and the published evaluation principles.

**Every fact carries a provenance tag** (see §4). This chapter is the one most likely to be quietly fabricated and the one a candidate will most trust — it therefore carries the strictest sourcing rules in this archetype.

### Chapter 2 — Resume Audit & Score
Every claim on the resume extracted into a table and scored against the rubric in the generation guidelines. Produces two distinct verdicts:

- **Resume-intrinsic score** — is this resume defensible on its own terms? (evidence, specificity, verifiability)
- **Company-relative score** — does it clear *this* company's bar at *this* level?

A resume can be strong intrinsically and still miss a specific bar. Reporting only one number hides that, so both are mandatory.

### Chapter 3 — Your Own Tech Stack, Defined
Every technical term appearing **on the candidate's resume**, defined. Not a general glossary — a mirror.

This is the deliberate entry point of the course. Its function is orienting shock: the candidate sees the full surface area they have volunteered for interrogation, often for the first time. Terms they cannot define on sight become the first study targets.

**Ordering rule:** by interrogation risk (how likely an interviewer opens there × how deep they can go), not alphabetically.

### Chapter 4 — The Introduction
"Tell me about yourself" — the one question guaranteed in every round of every loop, and the only one the candidate fully controls.

Produces a base narrative plus per-round variants, engineered against the target company's stated principles. Explicitly covers what to *omit*: an introduction is a menu, and every item on it invites a question.

### Chapter 5 — Gap Map → Study Plan
The diff between Chapter 2's audit and Chapter 1's bar, ordered into a plan with time estimates against the Chapter 0 timeline.

**Rule:** the plan is ordered by *risk-weighted gap*, not by what is pleasant to study. Strong candidates over-prepare their strengths; the plan must resist that.

### Chapter 6 — The Metric Vault: Recovery, Regeneration & Reproduction
Chapter 2 produces a ledger of unbacked numbers. This chapter closes it, and it is what keeps the archetype equitable.

Every unbacked number is routed to one of three tiers: **recover** it from an existing artifact, **regenerate** it by re-running the measurement, or **reframe** the claim honestly with a prepared spoken answer and a resume edit. A placeholder with no route is a defect.

Regeneration ships as **one reproduction notebook per resume project**, with a path for candidates whose artifacts survived and a reduced free-tier path for those whose did not. Every emitted number is stamped with what produced it — artifact, subset size, seed, hardware, date — and the notebook emits the spoken sentence with that scope inside it, so a smaller re-run is stated as the smaller claim it is.

**Why it exists:** the candidates this archetype should serve hardest are the ones whose project is real but whose evaluation never happened, because they had one consumer GPU, no supervisor, and a deadline. Handing them a placeholder diagnoses the problem and leaves them with it. Handing them a value would be worse — a candidate who cannot answer the decomposition follow-up converts a survivable *"my evaluation was incomplete"* into an unsurvivable *"this person stated a result that does not exist."* Regeneration gives them a real number **and** the evaluation skill whose absence caused the gap.

### Chapters 7…N — Round Prep
One module per round type in the dossier. This is where subject-matter depth lives, and where technical-course guidelines fully apply.

**Reference implementation:** `local-courses-repo/Applied-Scientist-Interview-Gauntlet` — the per-round model (plainly-stated mastery, depth-focused mock rounds, gap logging, armory notebooks). Note the distinction from Chapter 6: armory notebooks teach mechanisms on synthetic data, reproduction notebooks measure the candidate's own work.

### Final — Mock Loop & Readiness Call
Full simulated loop, re-score against Chapter 2's baseline, and an honest go/no-go with the delta made visible.

**Rule:** the readiness call must be permitted to say *not ready*. A course that always concludes "you're ready" has no information content.

---

## 3. Inputs, Outputs, Artifacts

### Required inputs
| Input | Required | Notes |
|---|---|---|
| Candidate resume | Yes | The claim set under audit |
| Target company | Yes | Drives the dossier |
| Target role + level | Yes | Level determines the bar |
| Job description | Strongly preferred | Resolves `⚠️ JD-DEPENDENT` branches |
| Candidate's run logs / project artifacts | Preferred | A legitimate source of project metrics. Where they are missing, Chapter 6 regenerates the number from the candidate's own re-run — the course never supplies one |
| Recruiter process notes | Preferred | Highest-authority process source |

### Produced artifacts
- `RESUME_AUDIT.md` — claim-by-claim table with scores and evidence links
- `COMPANY_DOSSIER.md` — the loop, sourced and dated
- `GAP_MAP.md` — ordered, risk-weighted
- `INTRODUCTION.md` — base + per-round variants
- `PROGRESS.md` — tracker, including a **Claim Vault** (the `[FILL: metric]` ledger)
- `dossier/06_metric_vault_*.md` — every unbacked number routed to recover / regenerate / reframe
- `projects/<nn>_<slug>/reproduce_*.ipynb` — one reproduction notebook per resume project, free-tier runnable, registered under `modes.notebook`
- Per-round modules following technical-course guidelines

---

## 4. Provenance Tagging (archetype-specific, mandatory)

Company process facts are volatile, vary by team and geography, and are the easiest thing in this archetype to hallucinate convincingly. Every process claim carries one tag:

| Tag | Meaning | Permitted use |
|---|---|---|
| `[OFFICIAL: <source>, <date>]` | Company's own published material | State as fact |
| `[REPORTED: <source>, <date>]` | Credible secondhand (press, published interviews) | State as reported, not doctrine |
| `[COMMON: unverified]` | Widely circulated, no authoritative source | Must read "commonly reported — confirm with your recruiter" |
| `[RECRUITER: <date>]` | Candidate's own recruiter told them | Highest authority; overrides all above |
| `[UNKNOWN]` | Not established | Never fill with a plausible guess |

**Hard rule:** an untagged process claim is a defect. If no tag applies, the claim does not go in the course.

---

## 5. Non-Negotiables

Inherited from the standard packs, unchanged:
1. **Never fabricate candidate metrics — and never leave a placeholder unrouted.** Every number comes from the candidate's own artifact or their own re-run. The course supplies no value, not as an example, an estimate, or a plausible default. But a bare `[FILL: metric]` is also not an acceptable end state: each one is routed to *recover*, *regenerate* (Chapter 6's reproduction notebooks), or *reframe* honestly. Synthetic values may be used for drills only, visibly fenced as a fictional run, and never enter the vault, the introduction, a story, or a resume line.
2. Originality/attribution, structural taxonomy, pedagogical clarity, hover glossary (guideline 04), quiz volume (guideline 05).
3. `⚠️ JD-DEPENDENT` flags wherever the answer changes with role, level, or team.

New to this archetype:
4. **Never fabricate company facts.** Round counts, rubric names, internal terminology, and interviewer titles are either tagged per §4 or omitted.
5. **Never impersonate the company.** The course is a candidate's preparation aid, never a representation of official policy. No invented internal documents, rubrics, or scorecards presented as the company's own.
6. **The score must be auditable.** Every point traces to a stated criterion the candidate can recompute (see the scoring guideline). No black-box figure.
7. **PII stays out of published artifacts.** Phone, email, address, and government IDs are stripped from anything committed or shared. Default to a private repo for a real candidate's course.
8. **Honest verdicts.** The audit and readiness call must be able to deliver bad news. Inflated scores are the archetype's characteristic failure and destroy the course's only real value.

---

## 6. Registration

Register under the interview-prep category, consistent with the existing config hierarchy (`courses.json` → `categories.json` → category config → course config):

```json
{
  "id": "<candidate-slug>-<company>-<role>",
  "title": "Resume-to-Offer: <Role> at <Company>",
  "type": "course",
  "archetype": "resume-to-offer",
  "visibility": "private",
  "repository": { "owner": "<owner>", "name": "<repo>", "branch": "main" }
}
```

`visibility: private` is the default for any course built on a real person's resume. Overriding it is a deliberate act requiring the candidate's consent.

---

## 7. Related Guidelines

- Generation: `course-generation-guidelines/interview_prep/` — 01 pipeline · 02 dossier sourcing · 03 resume audit & scoring · 04 candidate data & PII
- Review: `course-review-guidelines/resume_to_offer_review_guidelines.md`
- Reference implementation: `local-courses-repo/Applied-Scientist-Interview-Gauntlet` (Chapter 6 metric vault + `projects/` notebooks, and the Chapters 7…N round-prep model)
