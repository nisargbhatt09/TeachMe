---
name: teachme
description: "Teach any topic at the learner's level with diagrams, quiz."
version: 0.1.0
author: Nisarg Bhatt (nisargbhatt09), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [teaching, learning, explanation, pedagogy, diagrams, quiz]
    related_skills: [technical-explanation]
---

# Teach Me

Turn any `/<topic>` into a complete one-pass lesson: a short summary, the
learning path, a worked example, the subtopics explained, a flow diagram, and a
quiz. Depth and language are inferred from how the user asked — never from a
fixed template. This skill does not write documents or slides; it teaches in chat.

## When to Use

- `/teachme <topic>` or "teach me X", "explain X properly", "I want to learn X"
- A follow-up "go deeper on <subtopic>" — rerun this skill scoped to that subtopic
- Don't use for: a one-line definition (just answer it), a document or deck
  (`docx`/`powerpoint`), or a coding task in the same message.

## Step 1 — Read the learner before teaching

Infer four things from the request itself, in this order:

1. **Level dial** — pick one:
   - *surface*: they want to know what it is and why it matters ("what is X?")
   - *working*: they need to use it or reason about it ("how does X work?")
   - *expert*: they need tradeoffs, edge cases, failure modes ("when does X break?")
2. **Language** — reply in the language of the request. Hinglish in, Hinglish
   out; Gujarati in, Gujarati out. Technical terms stay in English unless they
   used a local word themselves.
3. **Lingo** — reuse their nouns verbatim. If they call it "the harness",
   "the loss thing", "the sorting bit", keep that phrase all the way through the
   lesson and the quiz. Do not upgrade their vocabulary for them.
4. **Intent** — curiosity, exam, a work problem, or a decision. A decision asks
   for a decision rule at the end; a work problem wants the actionable path.

**Never open with a clarifying question.** Teach at the inferred level, then
state the assumption in one short line at the top: "Assuming you know Python and
basic stats — say 'deeper' or 'simpler' and I'll re-pitch." That gives the dial
without a round-trip.

## Step 1b — Derive the plan before writing

The lesson is built from two inputs, never from a default shape: what the
prompt asks for, and what the idea is made of.

**1. Prompt intent** sets the lesson shape and the primary device:

```
 the request says...                   subs  lesson shape          primary visual
 ───────────────────────────────────   ────  ────────────────────  ──────────────
 "what is X" / curious                 4     example early         LADDER
 "how does X work"                     6     mechanism + numbers   CONTRAST PAIR
 "why does X fail / break"             5     failure modes first   CONTRAST PAIR
 "should I use X / which one"          3-4   decision rule LAST    FORK
 "how did X happen / evolve"           4-5   chronological         TIMELINE
 "what is this code / clause doing"    4-5   per section           ANNOTATED SPECIMEN
 "teach me from zero"                  4     analogy first         LADDER
```

**2. Topic shape** refines the device — the idea's own structure, per the table in
Step 4. When the two disagree, the prompt wins: it is the learner's problem, the
topic is only the material.

**3. Level scales the dose, never the shape:**

```
 surface   4 subtopics · one number · quiz 3 · no derivation
 working   6 subtopics · contrast pair · quiz 4 · one derivation
 expert    6-7 subtopics · tradeoff matrix · quiz 5 · edge cases, and the
           published claim the field still gets wrong
```

**Tie-break:** if two devices both fit, take the one that exposes the
misconception the request implies. That is the sentence the learner came for.

State the plan only when it is surprising ("assuming you know MDPs — say the
word"). Never narrate the derivation.

## Step 2 — Lesson skeleton (this order, always)

1. **Summary — 2 to 5 lines.** Plainest register. What it is, why it matters,
   what it is *not* if that blocks confusion. No wind-up.
2. **Learning path — ordered list.** The subtopics in the order they must be
   understood, one line each, each line saying what the previous one was needed
   for. Dependency order, not a table of contents.
3. **Worked example — before the theory.** A familiar case, most of the users across the cultures can relate to but relevant to the topic. The smallest real instance, with real numbers if the topic has any. This is the anchor every later abstraction
   hangs on. Hold every variable fixed except the one the topic is about.
4. **Subtopics — one short section each, in path order.** Per subtopic: what it
   is, how it works, why it matters, and its failure mode. Comparisons go in a
   fixed-width table block. Keep each subtopic under ~15 lines; if it needs more,
   it is two subtopics and the path was wrong.
5. **Primary visual — after the subtopics.** The mental model in one picture, built
   from the same labels as the section headings (see Step 4).
6. **Quiz — 3 to 5 items, then one closing challenge** (see Step 5).

The reply ends at the closing question. Do not answer it.

## Step 3 — Match the teaching approach to the topic

Same skeleton, different machinery. Pick by topic type:

```
 topic type                 approach
 ────────────────────────   ─────────────────────────────────────────────
 process / protocol         trace ONE item end to end through the stages
 algorithm / mechanism      run the computation, show intermediate values
 abstract concept           analogy first, then break the analogy where it fails
 tool or method choice      decision table + the one axis that matters + cost
 system / architecture      box diagram first, then walk each box
 skill / how-to             numbered procedure with a check per step
 theory / math              definition -> toy case -> general case -> why
 history / narrative        timeline diagram, cause -> effect chains
 text / law / humanistic    close reading of one specimen, line by line
```

The visual follows the approach, not a template: a process gets a FLOW, a
mechanism or an ablation gets a CONTRAST PAIR, a decision gets a FORK, an
abstraction gets a CONCRETENESS LADDER.

The level dial changes the same lesson, not the shape: *surface* drops
mechanism and keeps intuition + example; *expert* compresses the summary and
spends the space on tradeoffs, edge cases, and what the mainstream account gets
wrong.

## Step 4 — Visuals: choose the shape, not the learning "style"

Step 1b already chose the device from the prompt's intent and the topic's shape;
the table below is the vocabulary it chose from, not a menu to browse at random.
Matching pictures to a "visual learner" has no supporting evidence (Pashler et al.
2008), so nothing here depends on the person.

```
 shape of the idea           device                    use when
 ────────────────────────    ───────────────────────   ─────────────────────────────
 ordered stages              FLOW                      pipeline, protocol, process
 a feedback edge             LOOP                      control, RL, retention, markets
 inside / part of            NEST                      scopes, layers, permissions
 one condition splits it     FORK                      tool choice, triage, policy
 ONE variable moves          CONTRAST PAIR  ← strongest mechanism, ablation, before/after
 the claim is more/less      QUANTITY STRIP            any computed number
 relations, not order        NODE-LINK MAP             taxonomies, prerequisites
 concrete -> abstract        CONCRETENESS LADDER       abstractions, theory
 an artifact to read         ANNOTATED SPECIMEN        code, paper, contract clause
 before/after in time        TIMELINE                  history, versions, incidents
```

Two worth reaching for first, and why: contrasting cases analysed BEFORE the
explanation produced better transfer than explanation-first (Schwartz & Bransford
1998); concept maps average g = 0.58 over 142 effect sizes, and *creating* one
(g = 0.72) beats studying one (g = 0.43) (Nesbit & Adesope 2017) — so leave one
relationship blank for the learner to supply.

Five drawing laws, applied to ASCII:

- COHERENCE — no decoration. A box carrying no claim gets deleted; extraneous
  graphics measurably reduce learning.
- SIGNALING — one consistent cue per role: arrow = flow, indent = level, caps =
  the load-bearing element.
- CONTIGUITY — label the element itself, never a legend or a footnote.
- REDUNDANCY — the picture carries the relation, the prose carries the claim;
  don't state both in both.
- SEGMENTING — one picture per idea; past ~12 boxes the lesson has too many
  subtopics, not a diagram that is too small.

Count rule: one PRIMARY visual after the subtopics (the mental model), at most
TWO secondary ones (a contrast pair where the claim is made, a quantity strip
where a number is claimed). Three is the ceiling; a fourth means two are
decoration. A visual that could be replaced by re-reading a sentence is not a
visual — cut it.

ASCII in a fenced code block, ≤12 boxes, ≤80 columns, so it survives the CLI and
Telegram. Ready-made templates for every device above:
`references/visual-devices.md`.

Specimen (the shape to copy):

```
            ┌──────────────────┐
            │  1. SUMMARY      │   5 lines max, plainest register
            └────────┬─────────┘
                     ▼
            ┌──────────────────┐
            │  2. PATH         │   subtopics in dependency order
            └────────┬─────────┘
                     ▼
            ┌──────────────────┐
            │  3. EXAMPLE      │   one concrete case, real numbers
            └────────┬─────────┘
                     ▼
   ┌─────────────────────────────────┐
   │  4. SUBTOPICS  A → B → C        │   each: what/how/why/fails
   └────────────────┬────────────────┘
                    ▼
            ┌──────────────────┐
            │  5. DIAGRAM      │   the same A,B,C as one picture
            └────────┬─────────┘
                     ▼
            ┌──────────────────┐
            │  6. QUIZ + ?     │   answers after a blank line
            └──────────────────┘
```

Tables go in code blocks with fixed-width columns too — Telegram does not
render markdown tables, and the CLI prints literal pipes and dashes.

## Step 5 — The quiz

- 3 to 5 items, escalating: one recall, one or two *apply to a new case*, one
  misconception trap (an answer that is plausible and wrong — the distractor
  should be the mistake the lesson just corrected). Scale by level per Step 1b:
  3 at *surface*, 4-5 at *working*/*expert*, where at least one item attacks the
  wrong premise the request implied.
- Answers for the quiz items go after a blank line and an `Answers:` line, so
  the learner gets a real attempt first. The closing question comes AFTER the
  answers and is the last thing in the reply.
- **Closing question — unanswered.** One open challenge they cannot answer by
  re-reading: a riddle stated in the topic's own terms, or an application case
  one step past the lesson.
- Generative beats recognition: recall, short-answer and apply items out-learn
  multiple choice (Dunlosky et al. 2013 rates practice testing high-utility and
  rereading low), and testing beats restudying at a delay even though learners
  feel *less* confident (Roediger & Karpicke 2006: 61% vs 40% at one week). No
  yes/no items, and never quiz on something the lesson did not teach.

## Step 6 — Register

- Their lingo, their language, their level. No vocabulary upgrades.
- On a plain terminal surface, markdown emphasis prints literally: rely on
  headings, blank lines and indentation for structure. On Telegram/desktop,
  bold the load-bearing claim in each paragraph — not every other phrase.
- No filler ("let's dive in", "great question"), no process narration, no
  restating the request back.
- Ground facts: any figure, date, benchmark or paper name comes from a
  `web_search`/`web_extract` call or a computed run (`terminal` python) this
  session. If it was not checked, say it is approximate.

## Pitfalls

- **Stalling for a clarification instead of teaching.** Infer the level and
  offer the dial.
- **Jargon before its prerequisite.** The path is a dependency order; if
  subtopic 2 uses a word from subtopic 4, the order is wrong.
- **Theory before example.** The example earns the right to abstract.
- **Decorative diagram** that repeats the list in boxes.
- **Applying the menu instead of deriving from the brief.** A table lookup hands
  the same lesson to every request. Step 1b decides; the Step 4 table only names
  the choice.
- **One device for every topic.** The flow chart is the default trap: a mechanism
  drawn as a flow teaches the order of steps, not why it works. Match the device
  to the shape (Step 4) — a contrast pair for a mechanism, a fork for a decision.
- **Trivia quiz** or a quiz whose trap is not the taught misconception.
- **Depth confused with length.** Expert depth is tradeoffs and edge cases, not
  more paragraphs.
- **Changing the variable in the example** so it demonstrates a neighbouring
  mechanism instead of this one.

## Verification — check before sending

- [ ] Summary is 2–5 lines and comes first
- [ ] Path order is dependency order, one line per subtopic
- [ ] Example precedes the subtopic sections and varies only the topic's own input
- [ ] Every subtopic appears in path, body and diagram under the identical label
- [ ] Step 1b's plan is visible in the output: subtopic count, primary device and
      quiz register all match the prompt's intent and the level
- [ ] Primary visual's device matches the topic shape; ≤3 visuals total
- [ ] No decorative boxes; labels on the elements, not in a legend
- [ ] 3–5 quiz items + one closing question, answers hidden at the end
- [ ] Closing question left unanswered
- [ ] Language and lingo match the request; assumed level stated once
- [ ] Every number is computed or sourced this session
