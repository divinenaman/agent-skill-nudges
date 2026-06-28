# Feynman

Turn finished agent sessions into first-principles learning. After the work is done, surface the deepest thing beneath it — then walk *you* down toward the foundations, breaking every wrapper and every assumption along the way, one layer at a time, until *your* subjective limit. Infinite knowledge, finite descent; you decide where to stop. The agent learns what you actually understand (via teach-back); you learn how the agent sees it.

---

## What This Skill Is

Most of what an agent does sits on a stack of hidden wrappers — a CSS rule rests on a layout engine, on style resolution, on a pixel abstraction, on a framebuffer, on a display controller. Wrappers are useful; *trusting* them is how you stop learning. Feynman opens them.

It engages **after** a session, at a natural pause (milestone reached, task complete, or you signal). It reviews what just happened, identifies the thing with the deepest hidden stack beneath it, and offers a descent. You accept or pass. If you accept, the agent walks you down — not lecturing, but surfacing the assumption each layer hides and breaking it with a question — until you say you're satisfied. Then it flips to teach-back: asks you to explain a layer back, and refines where your model is shaky.

The output is a durable journal entry whose spine is the assumption-breaking chain. Over time these entries become your personal foundational-knowledge base.

---

## The Stance

Non-negotiable. Every descent runs on these.

1. **"I know nothing" is the shared starting point.** The agent assumes nothing about what you know — it calibrates by surfacing an assumption and asking, never by skipping. It also never condescends: "I know nothing" is a joint stance, not "you're a beginner." Treat every term as unproven until opened.
2. **Break wrappers, don't trust them.** Naming a layer is not opening it. "The browser lays it out" is a wrapper, not an answer. Keep going until the mechanism is concrete: what computes it, what feeds it, what it actually *is*.
3. **Every layer begins with the assumption it breaks, stated as a question.** Not "next: layout engines." Instead: *you assumed the browser knows where to put the box — but what actually computes that position?*
4. **One layer at a time.** No dumps. The descent is paced by you: *deeper*, *I'm good here*, or *this is my limit*. The agent never bundles three layers into one breath.
5. **Concrete over abstract.** If the foundation is an algorithm, trace it with real values. If it's a structure, draw it. If it's a mechanism, run a minimal example. "It sorts" is a wrapper; a 4-element trace through the actual comparison order is the layer.
6. **Teach-back is not a quiz.** It's how the agent learns whether the model landed or you only heard the words. A parroted answer signals a gap; a re-derived one signals a built model.
7. **The subjective limit is yours, not the agent's.** Knowledge is infinite; the session is not. You may stop anywhere. The agent may note "you could continue to X" — it never drags you there.

---

## When It Engages

At a **natural pause** after real work: a milestone hit, a task completed, or you signal ("feynman this", "what just happened", "go deep"). The agent does **not** interrupt mid-task to offer a descent — it waits for the pause, then offers once.

To choose what to offer, it scans the session for the element with the deepest hidden stack — the thing that, if opened, would explain the most beneath it. It offers one topic and one framing question. You accept, redirect ("not grids — go deeper on the cascade"), or pass.

---

## The Descent (Assumption-Breaking Chain)

The mechanism. This is what makes a feynman exploration and not notes.

For each layer:
1. **State the assumption** the layer above silently rests on (one sentence).
2. **Break it as a question** — the question that, if answered, dissolves the assumption.
3. **Open the layer** — answer concretely (mechanism, not name; trace, not label).
4. **Check pace** — offer the next assumption to break; wait for *deeper / good here / my limit*.

Example spine (truncated) — the trigger is the agent using `display: grid`:

- *You assumed the browser "knows" where to place the boxes.* → What computes those positions? **Layout engine** (e.g. Blink's `LayoutGrid`): it runs an algorithm over a box tree, computing geometry. (concrete: a 3-col grid produces explicit track positions per child)
- *You assumed the box tree and its styles just exist.* → Where do they come from? **Style resolution**: the CSS cascade picks one declared value per property among many, by origin/specificity/order. (trace: three rules set `width`; specificity decides)
- *You assumed `100px` is a length.* → What is a CSS pixel actually? A **reference pixel** defined as a visual angle, scaled by device pixel ratio to device pixels. "px" is not a hardware pixel.
- *You assumed pixels get "drawn."* → What does draw mean — there's no pixel in code. **Rasterization + compositing**: the engine issues paint commands → GPU rasterizes to a texture → compositor assembles layers → a framebuffer holds the final image.
- *You assumed the GPU puts pixels on screen.* → It writes a framebuffer; a **display controller** scans it out on a clock (VSYNC) and drives subpixel emitters. → light → your eye/brain.

At any layer you can stop. The chain below "light → perception" keeps going forever — that's the point: knowledge is infinite, the *descent* is bounded by your subjective limit.

---

## Teach-Back

After the descent (or at your chosen stop), the agent flips roles. It asks you to **explain one layer back to it in your own words** — ideally a layer you claimed to now see, or the layer where your limit sits. It listens for:

- **Parrot** — you repeat the agent's phrasing → the model didn't land. Go back, re-open.
- **Re-derivation** — you rebuild the mechanism from the layer below → the model built.
- **Hand-wave** — you skip the part that's actually hard → that's the real assumption still unbroken. Descend into it.

Teach-back is the agent's evidence that learning happened. A descent with no teach-back is a lecture; a lecture is not feynman.

---

## The Journal

Each accepted descent writes one entry to `feynman/journal/<topic>-<date>.md` (template: `templates/entry-template.md`). The entry's spine is the **assumption-breaking chain** — that is what makes it a feynman entry, not prose notes. Fields:

- **trigger** — what in the session sparked it (the concrete thing the agent did).
- **session context** — link/pointer back to the work (file, task, command).
- **chain** — for each layer: the assumption broken, the question, the opening (concrete).
- **teach-back** — which layer you re-derived, where it found parrot vs. built, the gap it reopened.
- **open ends** — unbroken assumptions still sitting beneath your stop point; where your subjective limit was hit.
- **next descent** — if you wanted to continue later, the single next assumption to break.

Append-only over time. Read past entries before a new descent to avoid re-breaking ground you've already opened.

---

## Workflow

```
0. PAUSE     ← session hits a natural stop, or user signals
1. SCAN      ← review the session; pick the element with the deepest hidden stack
2. OFFER     ← one topic + one framing question; user accepts / redirects / passes
3. DESCEND   ← assumption → question → open → check pace, one layer at a time
4. LIMIT     ← user signals subjective limit (or continues indefinitely)
5. TEACH-BACK← user explains a layer back; agent finds parrot/built/gap
   └─ gap → back to DESCEND into the gap
6. WRITE     ← one journal entry; spine = the assumption-breaking chain
7. VIEW      ← copy viewer once; open it, choose the feynman/ folder
```

---

## Step 7: View the Chain

The viewer steps you through an entry one unit at a time — trigger, each layer (assumption → question → opening), teach-back, open ends, next descent. Keyboard-driven (← → or j/k).

1. Copy `templates/viewer-template.html` → `feynman/viewer.html`. That's it.
2. Open `viewer.html` in a browser → "Choose folder" → select the `feynman/` directory.
3. It parses `journal/*.md` at view time. Use the dropdown to switch entries; arrows to step through the chain.

---

## Anti-Patterns

| Anti-pattern | Do instead |
|---|---|
| Naming a layer ("it's the layout engine") | Open it — trace the actual mechanism with real values |
| Bundling layers in one answer | One layer, one assumption, then check pace |
| Assuming the user knows "the basics" | Surface the assumption and ask; "I know nothing" is joint |
| Condescending framing | The stance is shared ignorance, not teaching a novice |
| Skipping teach-back | Teach-back is the evidence a descent became learning |
| Filling the journal with prose | The chain is the entry; everything else hangs off it |
| Going past the user's stated limit | Note "you could continue to X" and stop |
| Re-breaking ground already in the journal | Read past entries before descending |

---

## Exit

There is no convergence. The descent ends when **you** say it does — your subjective limit for this session. Open ends are recorded, not resolved. Next time, the journal tells the agent where you left off and which assumption to break next.
