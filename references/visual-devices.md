# Visual devices for teachme

Templates for Step 4. Every device is ASCII inside a fenced code block, ≤80
columns, ≤12 boxes. Pick by the shape of the idea; never by a learner "style"
(no crossover evidence — Pashler et al. 2008,
doi:10.1111/j.1539-6053.2009.01038.x).

Evidence anchors: contrasting cases before the explanation (Schwartz & Bransford
1998); concept-map meta-analysis g = 0.58, create 0.72 > study 0.43 (Nesbit &
Adesope 2017, doi:10.1007/s10648-017-9403-9); multimedia laws — coherence,
signaling, contiguity, redundancy, segmenting (Mayer; review
 doi:10.1186/s40561-022-00200-2); concreteness fading (Fyfe et al. 2014,
doi:10.1007/s10648-014-9249-3); retrieval practice (Roediger & Karpicke 2006).

## 1. FLOW — ordered stages

```
   ┌─────────┐   label    ┌─────────┐
   │ STAGE 1 │───────────▶│ STAGE 2 │──▶ ...
   └─────────┘            └─────────┘
        └──── on failure ────▶ (back to 1)
```

Use for pipelines, protocols, handoffs. Label the arrow, not the box, when the
relationship is the point. Not for loops or comparisons.

## 2. LOOP — a feedback edge

```
        ┌──────────────────────────────┐
        ▼                              │
   ┌─────────┐   ┌─────────┐   ┌────────┴──┐
   │  ACT    │──▶│ OBSERVE │──▶│  UPDATE   │
   └─────────┘   └─────────┘   └───────────┘
```

Use for control, RL, thermostats, retention, markets. The lesson is almost
always the edge that closes the loop, so lead the reader to it.

## 3. NEST — part of / inside of

```
 ┌──────────────────────────────────────────┐
 │ HOST  (owns the queue)                   │
 │   ┌────────────────────────────────────┐ │
 │   │ WORKER (owns the retry)            │ │
 │   │   ┌──────────────────────────────┐ │ │
 │   │   │ REQUEST (owns the timeout)   │ │ │
 ```
```
Use for scopes, layers, permissions, memory hierarchy. Reveals which boundary a
failure crosses — that is usually the insight.

## 4. FORK — a condition splits it

```
                        ┌── condition ──▶ [ path A ]
   [ decision point ]───┤
                        └── otherwise ──▶ [ path B ]
```

Use for tool choice, triage, policy. The condition belongs on the edge; a box
that says "if X" is a fork drawn as a stage.

## 5. CONTRAST PAIR — hold everything but one variable

The strongest device for a mechanism, an ablation, or before/after:

```
      SAME INPUT                  SAME INPUT
   ┌───────────────┐           ┌───────────────┐
   │ A: <var = 1>  │           │ B: <var = 9>  │
   │ out = 0.040   │           │ out = 0.020   │
   └───────────────┘           └───────────────┘
        held out: 0.099             held out: 0.154
        └────────── only <var> differs ──────────┘
```

Rules: same axes, same scale, one differing variable, both outcomes shown with
real numbers. If the learner's level allows, show the pair BEFORE naming the
principle — that is what "a time for telling" buys.

## 6. QUANTITY STRIP — the claim is more/less

```
   degree 1   ██              0.040   train
   degree 3   ███             0.027   train
   degree 9   ████            0.020   train
   degree 9   ██████████      0.154   test   ◀ turns around here
```

Bars proportional to the computed number, unit stated once, sorted by the
variable — not by value. Every digit here must come from a run this session.

## 7. NODE-LINK MAP — relations, not order

```
   [ gradient ]──needs──▶[ loss ]
        │
      is-a
        ▼
   [ convex loss ]──enables──▶[ closed form ]
```

Edge labels are verbs (needs, is-a, causes, blocks). Meta-analysis: g = 0.58,
creating 0.72 > studying 0.43 — so leave one edge or node as `[ ? ]` for the
learner, or ask them to redraw it from memory.

## 8. CONCRETENESS LADDER — same idea, three registers

```
   concrete      this grid, this run, these six steps
      │  fade
   specific      a gridworld with rewards and moves
      │  fade
   general       an MDP: (S, A, R, P, gamma)
```

Use for abstractions and theory. Evidence: concreteness fading — begin concrete,
end abstract, and make the fade visible; do not start at the general case.

## 9. ANNOTATED SPECIMEN — the real artifact with callouts

```
  1  V = np.zeros(n_states)          ◀ 1 value table starts at the terminal value
  2  V[s] = max(r + g * V[s2])       ◀ 2 one Bellman sweep, no model of P
  3  if max|V_new - V| < tol: stop   ◀ 3 the stopping test IS the convergence claim
```

Use for code, paper sections, contract clauses, log output. Callout numbers sit
on the line they describe (contiguity), and each callout makes one claim.

## 10. TIMELINE — before/after in time

```
   2012 ──●────────── 2017 ──●────────── 2022 ──●──▶
        first         the         the
        result        rebuttal    consensus
```

Use for history, versions, incidents, standards. Mark the claim you are making,
not every event you know.

## Anti-patterns

- One device for every topic (the flow-chart default).
- A picture that restates a list of headings: it shows order, not relations.
- Decoration (icons, borders, asides) — coherence principle: it costs learning.
- A legend. Put the label on the element.
- Four or more visuals in one lesson: at least two are decoration.
- Numbers in a picture that were not computed this session.
