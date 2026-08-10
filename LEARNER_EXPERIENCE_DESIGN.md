# Learner Experience Design — Making Courses Feel Doable

> **Status: proposal, not ratified.** Nothing in the delivered courses has been changed against this
> document yet. It exists so the direction survives the conversation it came from.
>
> **Raised:** 2026-08-06 · **Trigger:** *"the course design looks boring, i think we need to make it
> look easy and interesting"* · **Reference given:** <https://interviewbuddy.net/>

---

## 1 · The Problem Being Solved

The content is right and the presentation is losing. Chapters open with a metadata table and continue
as dense prose. Nothing looks completable, nothing shows movement, and the first thing a candidate
meets is a deficit count.

This is a **presentation and pacing** problem, not a substance problem. The fix must not cost
technical depth, honesty about evidence, or any of the archetype non-negotiables in
[RESUME_TO_OFFER_ARCHETYPE.md](RESUME_TO_OFFER_ARCHETYPE.md).

---

## 2 · What the Reference Actually Is

InterviewBuddy is a **booking marketplace** — live 1:1 mock interviews with human experts, plus AI
mocks and feedback scorecards. The page examined is a **marketing landing page**.

| | Landing page | Study chapter |
|---|---|---|
| **Job** | Convert a stranger in ~8 seconds | Be worked through for ~45 minutes |
| **Right text:visual ratio** | ~40:60 | Text-led, with diagrams that carry mechanism |
| **Right density** | Minimal — one claim per screen | High — but chunked and signposted |
| **Persuasion** | Central | Absent; the reader already decided |

⚠️ **Copying landing-page design into lesson bodies makes them worse.** The transferable material is
*navigation, chunking, and momentum* — not tone, ratio, or persuasion.

**Worth recording:** their core thesis is identical to ours — *"It's rarely about a lack of skills.
More often, it's about a lack of practice under real pressure."* That is exactly the
five-follow-ups-recorded design. We are not wrong on substance. We are losing on presentation and on
making the work feel doable.

---

## 3 · Where the Criticism Lands

| Problem | Evidence in what is built today |
|---|---|
| **No visual entry** | Candidate-course chapters open with a metadata table, then prose. Skill lessons have *The One Picture*; the candidate course has almost no diagrams at all |
| **No momentum** | The course opens with an audit and an 11-row `[FILL]` deficit. Strength-first framing was added to the README, but the *felt* experience is still "here is what is wrong" |
| **Nothing looks completable** | 1,700-word chapters with no visible unit of done and no stated time cost |
| **Prose density** | Drift from our own standard — lean drill cards, collapsed depth, mermaid diagrams, ≤~1,200 visible words per lesson. Session 9's lessons meet the word count but read heavy |

The last row is the important one: **this is regression against a standard we already set**, not a
gap in the standard.

---

## 4 · Adopt / Refuse

### Adopt

| Move | Their version | Ours |
|---|---|---|
| **A blunt three-step journey** | Choose role → Session → Feedback | **Recover your evidence → Defend your claims → Face the loop** |
| **Time cost on every block** | "30–90 minute sessions" | "8 min" · "45 min" · "one Colab session" on every unit |
| **Comparison framing** | *Generic Platforms vs Our Approach* | *The version everyone gives vs the version that scores* — we have the better version and use it in ~2 places where it belongs in ~20 |
| **Visible progress** | "200K+ success stories" | The candidate's **own** counters: claims defended, vault rows routed, depth reached |

### Refuse

| Refused | Why |
|---|---|
| **Social proof we do not have** | Inventing an outcome statistic is the same failure mode as inventing a macro-F1 — and the archetype makes supplied metrics an automatic rejection |
| **Sales urgency** ("Monsoon Sale, 6% off") | No place in a study product |
| **Imagery for its own sake** | A diagram that carries no mechanism is decoration, and it costs reading time |
| **The service model** | Live human experts is their *product*, not a design choice we can copy |

---

## 5 · The Seven Design Moves

Ordered by value per hour.

**1 · Course home becomes a dashboard, not a README.**
Where you are · the one thing to do today · what is blocking · progress from real data. The current
README is an essay; the first screen should answer *"what do I do right now?"* in one glance.

**2 · Every chapter opens with a visual.**
The skill lessons already do this. Port *The One Picture* into the candidate course: one mermaid
diagram before any prose, carrying the chapter's actual mechanism.

**3 · Time-cost every block.**
Each section header carries a duration. A candidate must be able to look at a chapter and find the
piece that fits the 20 minutes they have.

**4 · Chunk into cards with a visible unit of done.**
A card = one idea + one action + one check. Long prose passages collapse into `<details>` as depth,
not as the default reading path.

**5 · Front-load a real win.**
The recovery notebook finding a number the candidate thought was lost **is** a win, and it currently
sits behind two chapters of audit. Move the win earlier; keep the audit, demote its position.

**6 · Progress made of the candidate's own numbers.**
`PROGRESS.md` holds the data already — defensibility ledger, metric vault routing, résumé checklist.
It is a static table. Render it as counters with a target: *"4 of 11 rows routed"*, *"depth 3 of 5"*.

**7 · Reduce prose density to the standard we already set.**
Shorter paragraphs. More tables. Bold anchors so scanning works. ≤~1,200 visible words per lesson,
with depth pushed into collapsed blocks rather than cut.

---

## 6 · The Split: Content vs Renderer

```mermaid
flowchart LR
    A["Boring / dense<br/>impression"] --> B["Content-side<br/>available now"]
    A --> C["Portal-side<br/>needs a decision"]
    B --> B1["Dashboard home"]
    B --> B2["One Picture per chapter"]
    B --> B3["Time costs + cards"]
    B --> B4["Journey framing"]
    C --> C1["Callout / card components"]
    C --> C2["Progress rings, counters"]
    C --> C3["Persistent checkboxes"]
    C --> C4["Tabs: learn / revise / rehearse"]
```

⚠️ **There is a ceiling on how designed markdown-in-a-portal can look.** Moves 1–7 are all reachable
in markdown, but *polish* — cards, progress rings, tabs, checkboxes that remember — is a renderer
change in [coaching-portal](../../vinod/coaching-portal). The two tracks are independent; content-side
work is not blocked on the portal decision.

---

## 7 · Open Decisions

| # | Question | Status |
|---|---|---|
| 1 | Is the portal in scope for changes, or do we optimise entirely within markdown for now? | **Open** — asked, unanswered |
| 2 | Does the redesign apply retroactively to the Applied-Scientist Gauntlet (Sessions 1–9), or only forward? | **Open** |
| 3 | Do the generation guidelines get amended once a rebuilt chapter is accepted? | **Yes, once proven** — not before |

---

## 8 · Agreed Next Step

Rebuild **two artifacts only**, so the direction can be judged rather than debated:

1. The candidate course **home page as a dashboard**
2. **One chapter** in the lighter format, side by side with the current version

If it is rejected, the cost is about an hour. If it is accepted, it becomes a template and then a
guideline amendment — in that order, never the reverse.

---

## 9 · Constraints That Do Not Move

Whatever the redesign does, these hold:

1. **No fabricated numbers, no fabricated social proof.** Every value is the candidate's own,
   recovered or regenerated. Supplied values are an automatic rejection in the review pack.
2. **Every diagnosis ships a route.** Lighter presentation must not turn a routed gap back into a
   bare placeholder.
3. **Depth is preserved, relocated.** Collapsed is not cut. A chapter that reads lighter must still
   survive the fifth follow-up.
4. **Single-sourced revision content.** Cards and digests stay generated from one source; a prettier
   layout must not become a second copy that drifts.
