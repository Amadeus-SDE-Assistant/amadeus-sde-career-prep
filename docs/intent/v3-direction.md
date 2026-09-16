# v3 direction — confirmed intent

Date: 2026-08-25 · Status: **confirmed** (explicit yes, with two amendments folded in)
· Method: `agent-skills:interview-me`, 7 questions, confidence 35% → ~92%

This document records *intent*, not scope. It is the input to a SPEC §17 amendment, not
a substitute for one. Nothing here says which pillar gets built first or what it costs —
see [Scope warning](#scope-warning) at the bottom.

Supersedes the open v3 question posed at the end of [v2-summary.md](../v2-summary.md)
("does v3 do the restructuring, or keep deepening job-hunting?"). Neither, as it turns
out. Both framings assumed the product was a job-search tool.

## The intent

**Outcome.** Turn a role into a **warm path** — surface who is reachable and why, help
the candidate see what they would genuinely contribute, and get them to the moment of
contact prepared. Then keep them going.

**User.** The author. n=1, real use, no hypothetical users assumed. The bar is not
"defensible in an interview" but "I reach for this instead of JobRight."

**Why now.** The cold application path has **never once** been a good experience. The
only condition under which applications actually go out is a referral or a connection
carrying urgency. Every tool in the category (JobRight, Simplify, Teal) optimizes the
cold path — the exact path that does not work here.

**Success.** Applications go out without forcing; each has a real path and real odds;
and finishing one returns something the user *stored themselves* about why they are
doing this.

### Three pillars — all first-class

| # | Pillar | What it does |
|---|---|---|
| 1 | **Warm path** | Connection detection, outreach preparation, contribution case |
| 2 | **Momentum** | Lower activation cost, make real odds legible, close each application by returning stored meaning |
| 3 | **Emotional wellbeing for job seekers** | A pillar, not a byproduct of the other two |

Pillar 3 is explicitly a **must-have**, confirmed as an amendment to the first restate.
It was nearly written out of scope as "therapy-register support" and put back in.

### The ethics line — the product's identity

> **It coaches. It does not ghostwrite.**

It may say *that* a move is worth making and *why* two people genuinely overlap. The
words sent to a human being are the user's. It **prepares** the user for the
interaction; it never **performs** the interaction.

This is not a compliance constraint bolted on. It is the same constraint as the
motivation thesis, arrived at independently: the user functions when **in control of
their own growth**. A ghostwriter removes the growth — you get replies you cannot
reproduce, and you stay bad at the thing you said you were bad at. Coaching leaves the
skill with the user.

### Constraints

- Nothing reaches a real person without explicit approval.
- Encouragement is **retrieved** from what the user stored, **never generated**. The
  moment it becomes LLM-generated cheer it is a fortune cookie and the whole layer loses
  trust — which is why this is a retrieval problem, not a prompting problem.
- Human-in-the-loop is a **means**, not the thesis. (Corrected mid-interview.)

### Out of scope — deliberately

Mass auto-apply · resume polish as the headline feature · job-board aggregation ·
therapy-register emotional support (the register, not the pillar) · anything that sends
on the user's behalf.

That list is roughly the entire JobRight surface. That is the point.

## The diagnosis this rests on

The stated blockers were LeetCode randomness, interview stress, and application
rejection. All three share one structure: **a noisy process that reads back as a verdict
on personal worth.** The stated motivation source is the exact inverse — *"realizing I
am at a favorable position, doing what I am good at, in control of the growth and the
learning."*

The procrastination is **activation energy, not endurance**. The equation being run is
`2 hours of cost × almost no chance of winning = do not start`, and that math is correct
given its inputs. Only two honest attacks exist: make the cost much smaller, or make the
odds legible enough that they stop reading as zero. Everything else is nagging.

**Why the referral is the whole diagnosis.** A referral supplies four things at once,
and each one removes a named blocker:

| Referral supplies | Blocker it removes |
|---|---|
| A deadline | Procrastination |
| Someone has vouched | "I cannot be the favorite candidate" |
| Real, non-lottery odds | The cost/benefit math |
| A person on the other end | The void |

A cold application supplies none of them, and structurally cannot — you submit a
document into a pile and ask to be selected. There is no way to contribute anything.
Hence the stated value: *an application should be a positive process of demonstrating
fit and the ability to contribute.*

**The real skill gap** is not resume writing and not finding postings. It is **detecting
connections, opening conversations that catch interest, and keeping them ongoing.** That
is where a retrieval-plus-agent system earns its place, and no volume tool addresses it
because volume is the opposite of what it needs.

## Hypotheses that were wrong

Recorded because the corrections are the content, and because a future session will
otherwise re-derive the wrong ones.

| Hypothesis | Correction |
|---|---|
| The thesis is authenticity — defending against AI resumes that read as fake | No. The thesis is **motivation maintenance**. HITL is a means. |
| Fix the cold application by making it 25 minutes instead of 2 hours | **"Actually never."** No cold application has ever been a good experience. Speed does not repair a broken unit of work. |
| Emotional support should be evidence-based reframing *instead of* sympathy | Partially. Wellbeing stays a first-class pillar and includes *faith and positivity* — stored meaning played back — not analysis alone. |
| Differentiation is about having an interview-proof answer | Both. It must also be the thing actually reached for over JobRight. |
| Network half **or** contribution-case half | **Both.** Even a cold application should couple with real outreach rather than being a resume dropped into a pile. |

## What this means for the existing architecture

1. **The approval gate becomes product-load-bearing.** When the write is "contact a real
   person in my network," human-in-the-loop stops being a security feature and becomes
   the only defensible design. The gate hardened three times over
   ([ADR-0002](../adr/0002-approval-design.md), T11.0, T13.0) turns out to be the right
   architecture for this product — which was not planned, and is worth saying plainly
   rather than retrofitting as foresight.
2. **The RAG corpus is now defined**, and it is not "RAG over docs." It is the user's own
   accumulating search: stored credentials, captured postings, profile facts, past
   conversations, outcomes, contact history. Retrieval finds the *intersection* between
   what the user has done and what a specific person or team would find interesting.
   pgvector (deferral item 4, open since §2) finally has a corpus with a reason to exist.
3. **`emotional_support` stops being a stub with no promotion path.** Pillar 3 gives it
   one, and the "retrieved, never generated" constraint tells it what to be.
4. **`profile_fact` was kept domain-agnostic on purpose** (§15) and that decision now
   pays: "things I care about, played back when I finish something" needs no schema
   change.

## Scope warning

Three first-class pillars is **not** a 25h build. Honest read: 25h buys **one pillar
built properly plus honest stubs for the other two** on the existing promotion ladder —
the pattern this codebase was designed for, and a defensible story by itself.

Half-building all three is precisely how the Phase 12 8h box became a 20h one, a failure
this project has already documented against itself ([v2-summary.md](../v2-summary.md):
"picking both is how an 8h box becomes a 20h one").

## What this document does not decide

- Which pillar is built first.
- Whether outreach targets a real network graph (LinkedIn, contacts) or a manually
  curated one — a materially different data model, with real ToS and privacy
  consequences.
- What "connection detection" retrieves over before any contact data exists (the
  cold-start problem for pillar 1).
- Whether momentum has a proactive cadence (it pings) or is purely reactive (you open
  it). Q6 was answered "actually never," which invalidated the proposed loop without
  replacing it.

Next artifact: **SPEC §17 amendment** — pick the pillar, price the stubs, pin the box.
