# teachme

A teaching skill for [Hermes Agent](https://github.com/NousResearch/hermes-agent) —
and a plain `SKILL.md`, so it drops into any agent that accepts one.

You type `/teachme <topic>` and get a complete lesson instead of a wall of text: a
short summary, the order the ideas have to be learned in, one worked example before
any theory, the subtopics with their failure modes, a picture chosen to match the
shape of the idea, and a quiz whose answers you only see after you've tried.

The skill's job is to decide *how* to teach before it starts writing. Two inputs
drive that: what the request is actually asking for, and what the idea is made of.

| the request says...                | lesson shape           | picture        |
|------------------------------------|------------------------|----------------|
| "what is X" / curious              | example early          | ladder         |
| "how does X work"                  | mechanism + numbers    | contrast pair  |
| "why does X fail"                  | failure modes first    | contrast pair  |
| "should I use X or Y"              | decision rule last     | fork           |
| "how did X happen"                 | chronological          | timeline       |
| "what is this code doing"          | per section            | annotated code |
| "teach me from zero"               | analogy first          | ladder         |

Depth scales with the person: four subtopics and no derivation for a curious
beginner, six with a derivation for someone who has to use it, six or seven with
tradeoffs and edge cases for someone who has to break it. Language and vocabulary
follow the request — Hinglish in, Hinglish out.

## Why the pictures look like that

The visual is picked by the shape of the idea, not by a learning "style" — matching
instruction to visual/auditory learners has no supporting evidence
([Pashler et al., 2008](https://doi.org/10.1111/j.1539-6053.2009.01038.x)). Ten
devices are available (flow, loop, nest, fork, contrast pair, quantity strip,
node-link map, concreteness ladder, annotated specimen, timeline), with drawing
laws taken from Mayer's multimedia principles: cut decoration, label the element
rather than a legend, one idea per picture.

Three findings shaped the rest:

- **Contrasting cases before the explanation** beat explanation-first for transfer
  ([Schwartz & Bransford, 1998](https://aaalab.stanford.edu/papers/time_for_telling.pdf)).
- **Concept maps** average g = 0.58 across 142 effect sizes, and *creating* one
  (g = 0.72) beats *studying* one (g = 0.43)
  ([Nesbit & Adesope, 2017](https://doi.org/10.1007/s10648-017-9403-9)) — so the
  map leaves one relationship blank.
- **Retrieval practice** beats rereading at a delay even though learners feel less
  confident: 61% vs 40% recall after one week
  ([Roediger & Karpicke, 2006](https://pubmed.ncbi.nlm.nih.gov/16507066/)). Hence a
  quiz, answers hidden until after the attempt.

## Install

Hermes Agent:

```bash
git clone https://github.com/<you>/hermes-teachme.git /tmp/teachme
mkdir -p ~/.hermes/skills/research
cp -R /tmp/teachme ~/.hermes/skills/research/teachme
rm -rf ~/.hermes/skills/research/teachme/.git
```

Then `/reload-skills` in the CLI (bots pick it up after a gateway restart) and use it:

```
/teachme basics of reinforcement learning
```

Other agents: `SKILL.md` is self-contained prose. Drop it into your skills directory,
or paste it into a project rules file, and point the model at it.

## What a lesson contains

```
1  SUMMARY     2-5 lines, plainest register
2  PATH        subtopics in dependency order, each saying what the previous bought
3  EXAMPLE     one real instance with real numbers, before any theory
4  SUBTOPICS   what / how / why it matters / how it fails, one short section each
5  VISUAL      the same labels as the sections, in one picture
6  QUIZ        3-5 escalating items + answers, then one unanswered challenge
```

Numbers in a lesson are computed or fetched during the session, not recalled — the
skill's own rule, and the reason the examples read like `N=8192 → 1,073.7 MB` rather
than "quite large".

## Limits

- The two devices with the strongest evidence are contrast pairs and concept maps.
  Nest, fork, timeline and quantity strip are justified by the multimedia principles
  and by what the content needs — selection heuristics, not individually trialled
  interventions.
- Choosing the lesson shape is judgement, not code. The derivation table makes it
  consistent; it cannot make it inspired.
- Visuals are ASCII by design, so they survive a terminal and a Telegram message.
  They are not a substitute for a real diagram when you need one.
- The quiz tests what the lesson taught. It is not an assessment.

## Licence

MIT. See `LICENSE`.
