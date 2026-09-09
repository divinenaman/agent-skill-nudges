# UI/UX from Reference

Turn visual references (Figma, screenshots) into faithful UI implementations through a strict, evidence-based review loop. Eliminate hallucinated "looks good" sign-offs by forcing measured comparison.

---

## When to Use

- User provides a Figma link or screenshot and asks to build or match a UI.
- User asks to review/audit an existing UI against a reference.
- User says: "build this screen", "match this design", "review this UI", "fix the visual bugs".

## What This Skill Solves

1. **Agent hallucination** — claiming the UI matches when it doesn't.
2. **Missed details** — subtle differences (font weight, spacing, opacity) get skipped.
3. **Ambiguous handoffs** — review agent gives vague instructions; fix agent guesses wrong.
4. **False sign-off** — agent says "looks good" on clearly broken output.

---

## Reference Types

The skill runs in one of two modes, detected at session start from the reference the user provides. **Set the mode explicitly in the first message and never mix modes mid-review.**

| | Inspectable mode | Visual-only mode |
|---|---|---|
| Reference | Figma link, design tokens, inspect panel | Screenshot(s), image exports |
| Expected values | Extracted exactly from the reference | **Derived**: estimated from pixels once, snapped to a standard scale, marked `estimated` |
| "Match" means | Exact value equality (DOM vs reference) | Visual equivalence within tolerance (implementation screenshot vs reference screenshot) AND DOM matches the derived spec |
| Sign-off evidence | DOM measurement == reference value | Side-by-side comparison + within-tolerance DOM check |

**Inspectable mode** is the default workflow described below.

**Visual-only mode** follows the same workflow with the modifications in [Visual-Only Mode](#visual-only-mode-screenshot-reference). The loop is unchanged — capture, scan, consolidate, fix, verify — only the source of expected values and the acceptance bar change.

---

## Core Principles

1. **Never eyeball the implementation.** Every implementation value must be measured (DOM, computed styles, bounding rects) — never judged from a screenshot of the built UI. This rules out guessing from pixels; it does NOT make screenshots optional (see Evidence Rules).
2. **Never guess silently.** In inspectable mode, if a value can't be extracted from the reference, flag it — don't assume. In visual-only mode, estimation is allowed but must happen once, be snapped to a standard scale, and be marked `estimated` (see Visual-Only Mode).
3. **Never sign off without evidence.** "Looks good" is invalid. Cite the measurement.
4. **One issue per TODO.** Combined issues cause ambiguity and partial fixes.
5. **Every finding needs a target.** No element selector = no action.
6. **Fixes are bounded.** A fix touches only listed files — nothing else.
7. **Review in small batches.** Never scan more than 3 screens, sections, or components in one pass. Less surface area = fewer missed details.
8. **No TODO is ignored by default.** Every open TODO must be fixed, rejected with reason, or explicitly waived. There is no "low priority" bucket that lets the agent look away.
9. **Human review is a last resort.** Only escalate after a TODO has survived 3 regression attempts or the reference is genuinely ambiguous.

---

## Evidence Rules: Screenshots vs DOM

Both artifacts are **mandatory** for every captured state. A pass with only screenshots is invalid. A pass with only DOM snapshots is invalid. Never skip one because the other exists.

| Artifact | Captured from | Required for | Never used for |
|---|---|---|---|
| Screenshot (PNG) | The implementation | Visual Sanity Gate, designer review, TODO `evidence`, side-by-side reference comparison, before/after regression check | Absolute numeric claims (px, hex, weight) about the implementation |
| DOM snapshot (JSON: computed styles + bounding rects) | The implementation | All `measured` blocks, implementation `actual` values, consistency-scan coordinates, fix-verifier value checks | Judging visible defects (clipping, overlap) without screenshot confirmation |

Rules:

1. **Implementation values come from DOM.** Every TODO `actual` value must come from the DOM snapshot. A value read off a screenshot is a guess, not a measurement.
2. **Expected values come from the reference** — exact in inspectable mode, derived (estimated + snapped) in visual-only mode. The reference's own pixels are never treated as measurements.
3. **Every TODO's `evidence` must reference both** a screenshot and a DOM snapshot of the implementation. Visual-only mode adds the reference screenshot for side-by-side comparison.
4. **The Visual Sanity Gate and designer review run on screenshots only** — DOM data must not be substituted.
5. **Sign-off requires both layers:** DOM-verified values AND screenshots passing the Sanity Gate.

---

## Project Directory

Create at the project root:

```
ui-review/
├── specs/               # ui-spec-<screen>.md
├── system-spec.md       # cross-screen consistency spec
├── todos/               # ui-todo-<screen>.md
├── logs/                # ui-fix-log-<screen>.md
├── screenshots/         # pass{N}/
├── tracker.md
├── patterns.md
└── dashboard.html       # copy from template once — never edit, never write data
```

The dashboard is a static HTML file. It parses the markdown files directly — no JS data file, no JSON, no injection. The agent only writes markdown. To view: open `dashboard.html` in a browser, click "Choose Folder", select the `ui-review/` directory.

---

## Workflow

```
0. READ patterns.md                ← grounding
1. EXTRACT SYSTEM SPEC             ← cross-screen: safe areas, nav, spacing scale, typography
2. EXTRACT SCREEN SPEC             ← per-screen: reference → ui-spec-*.md
3. CAPTURE STATES                  ← matrix → screenshots/pass{N}/
4. RENDER VALIDATION               ← DOM matches code? (before any comparison)
5. VISUAL SANITY GATE              ← raw screenshot audit for obvious defects
6. SCAN (6 parallel agents)        ← A: elements, B: spacing, C: alignment,
                                     D: overflow/clipping, E: spacing enforcement,
                                     F: alignment grid
7. CONSISTENCY SCAN                ← cross-screen: compare screens against system spec + each other
8. DESIGNER REVIEW                 ← subjective designer agent, validated against reference
9. CONSOLIDATE                     ← raw findings → ui-todo-*.md (includes consistency + designer TODOs)
10. FIX                            ← bounded code changes (fix shared tokens first for consistency issues)
11. FIX VERIFIER                   ← self-review + fix log
    └─ fail → back to FIX
12. FULL RE-SCAN                   ← re-capture + re-scan everything + re-check consistency
     └─ not converged → increment regression_attempts, back to CONSOLIDATE
13. HUMAN (last resort only)       ← TODO stuck after 3 regression attempts, or ambiguous reference
14. UPDATE patterns.md             ← record learnings
15. COPY DASHBOARD                 ← copy template once, HTML parses markdown
```

**Mode check before step 0:** detect the reference type. Visual-only references (screenshots, no inspectable values) follow this same sequence with the modifications in [Visual-Only Mode](#visual-only-mode-screenshot-reference) — which affect steps 1, 2, 6, 9, 11, 12, and the exit conditions.

---

## Step 0: Read patterns.md

Read `ui-review/patterns.md` before doing anything else. It records mistakes from prior sessions. Check every entry against the current screen before sign-off. If it doesn't exist, create it from `templates/patterns-template.md`.

---

## Step 1: Extract System Spec (Cross-Screen)

**Input:** Reference (Figma, screenshots) — review 3+ screens  
**Output:** `ui-review/system-spec.md`  
**Cannot do:** No code. No silent guessing. Inspectable mode: Figma is the source of truth — extract, don't assume. Visual-only mode: infer the scale from the reference screenshots and snap to standard steps (see [Visual-Only Mode](#visual-only-mode-screenshot-reference)).

**Why:** Individual screens may be pixel-perfect against Figma, but when stitched together, inconsistencies emerge — back button in different positions, content starting at different y-positions, inconsistent padding. The system spec captures shared patterns that must hold across all screens.

Extract from the reference (check at least 3 screens):

- **Safe areas:** How does Figma handle top/bottom insets? Same on all screens?
- **Navigation:** Back button position, size, icon, tint — same across screens? Any intentional deviations?
- **Content start position:** Where does main content begin? Same y-position on comparable screens?
- **Spacing scale:** What spacing tokens does Figma use? (4/8/16/24/32/48px?) Are they consistent?
- **Typography scale:** Same font family, sizes, weights, line-heights across screens?
- **Color tokens:** Same background, text, border, accent colors for same element types?
- **Component patterns:** Buttons, inputs, cards — same height, radius, padding everywhere?

**Intentional deviations:** If Figma intentionally varies something (e.g., modal has no back button), document it as `intentional` with the reason. The implementation must match the Figma intent, not force false uniformity.

**Template:** `templates/system-spec-template.md`

---

## Step 2: Extract Screen Spec

**Input:** Reference (Figma, screenshot)  
**Output:** `ui-review/specs/ui-spec-<screen>.md`  
**Cannot do:** No code. Inspectable mode: extract values, never guess. Visual-only mode: estimate once, snap to scale, mark `estimated` — then the derived spec is frozen (see [Visual-Only Mode](#visual-only-mode-screenshot-reference)).

Walk through every comparison layer. For each, list every visible element with its measured value.

**Layers:** Layout, Typography, Colors, Spacing, Borders & Radius, Icons & Assets, States, Motion, Edge cases.

**Blind spots (must check explicitly):**
- Font weight (500 vs 600 vs 700)
- Line-height (Figma "Auto" is not CSS default)
- Letter-spacing (Figma often sets non-zero tracking)
- Opacity (80% vs 100%, overlays, disabled states)
- Padding asymmetry (top != bottom)
- Border color vs background color (#E0E0E0 vs #EEEEEE)
- Icon size vs touch target (24px visual, 44px tappable)
- Placeholder text color/weight vs input text
- Scroll shadows, empty states, safe areas

**Capture matrix:** Decide which states to capture upfront. A screen is not one screenshot — it's a matrix of states (default, focused, populated, error, disabled, scrolled, keyboard open).

**Template:** `templates/spec-template.md`

---

## Visual-Only Mode (Screenshot Reference)

When the reference is a screenshot — no Figma, no inspect panel, no tokens — there are no expected DOM values to extract. The workflow still runs, but expected values are **derived** and acceptance is **visual equivalence within tolerance**, not exact match. This section modifies steps 1, 2, 6, 9, 11, 12, and the exit conditions. Everything else — capture, sanity gate, scan agents, consolidation, bounded fixes, verification, re-scan — is unchanged.

**The reframe:** in visual-only mode the ground truth is visual, not numeric. DOM verification keeps fixes deterministic and regressions detectable; the reference match itself is judged by comparing the implementation screenshot against the reference screenshot.

### Deriving the spec (Steps 1–2)

1. **Estimate once.** Eyeball the reference screenshot a single time, during spec extraction. Estimate spacing, sizes, weights, and colors from pixels as best you can.
2. **Snap to a standard scale — never keep raw eyeballed numbers:**
   - Spacing → nearest step on a 4px grid (4/8/12/16/24/32/48)
   - Font sizes → standard ramp (12/14/16/18/20/24/30/37)
   - Line-height → measured ratio rounded to the nearest 0.05 (or standard 1.2/1.4)
   - Colors → nearest clean token (#FFFFFF, #F5F5F5, #E0E0E0, #999999, #333333, #000000…)
   - Radii → 4/8/12/16, or pill (9999)
   - Font weight → standard steps (400/500/600/700)
3. **Mark every value `estimated` with confidence** (high/medium/low). Low-resolution or ambiguous regions get `confidence: low` — flag them as candidates for human input rather than guessing confidently.
4. **Freeze the derived spec.** Once written, the derived spec is the target for the rest of the review. Never re-eyeball the reference mid-loop to invent new expected values — that moves the goalposts and prevents convergence. If a visual comparison later proves the derived spec wrong, update it **explicitly in one edit with a changelog note**, then continue against the updated spec.
5. **System spec by inference.** With 3+ reference screenshots, infer shared patterns (consistent margins, same type hierarchy) and snap them to the scale above. With a single screenshot, derive the scale from the snapping rules and mark the whole system spec `confidence: low`.

### Two-layer verification (Steps 6, 9, 11)

**Layer 1 — DOM (unchanged):** the implementation must match the *derived* spec exactly. Measured from DOM, never eyeballed. This is what keeps fixes deterministic and regressions detectable.

**Layer 2 — Visual (the reference check):** place the implementation screenshot next to the reference screenshot — side-by-side or overlay — and judge:

| Property | Tolerance |
|---|---|
| Spacing | ±4px |
| Font size | ±1px |
| Font weight | ±100 (one step) |
| Color | perceptually close — small hue/brightness distance; exact hex not required |
| Alignment | same edge relationships (left/center/right, baseline pairs) |
| Overall | hierarchy, rhythm, density, and feel match at a glance |

The visual layer is judged by the designer agent (Step 8) and the Visual Sanity Gate, using both images. It answers: *"would a stakeholder call this the same screen?"* — not *"are these pixels identical?"*

### Tolerant TODOs (Step 9)

In visual-only mode, the TODO `expected` value carries its estimate and tolerance:

```
expected: ~16px (estimated, ±4px)
```

- The verdict is **within tolerance**, not exact delta.
- File a TODO only when the implementation is **outside tolerance** or the visual layer flags a real difference (hierarchy, density, feel). Chasing ±1px against an estimate is wasted work — reject it.
- The `measured` block still comes from DOM — implementation values are always measured.

### Acceptance (Step 12 + Exit Conditions)

- Pixel-perfect is neither achievable nor meaningful against a screenshot reference. The bar is: **visually equivalent at a glance, within tolerance everywhere measurable, stable across passes.**
- Sign-off requires: all TODOs resolved within tolerance, Visual Sanity Gate pass, and designer-agent confirmation of side-by-side equivalence with the reference.
- Never claim "pixel-perfect match" in a report. Claim "visual equivalence within tolerance" and attach the side-by-side evidence.

### What still never changes

- Implementation values are always measured from DOM, never eyeballed.
- Every fix is verified by the fix verifier via DOM, independently.
- Every pass re-captures screenshots and re-runs the Sanity Gate.
- No "looks good" without side-by-side evidence.

---

## Step 3: Capture States

**Input:** Spec (capture matrix)  
**Output:** `screenshots/pass{N}/<screen>-<state>-<viewport>.png` + DOM snapshots  
**Cannot do:** No judgment. No comparison. Pure capture.

1. Check for Playwright/Puppeteer. If available: launch headless browser, navigate, resize, screenshot each state, save DOM snapshot (computed styles + bounding rects).
2. If no tooling, ask user for screenshots or guide them.
3. Capture at least 2 viewports (e.g., 375x812 mobile, 1440x900 desktop).
4. Save DOM snapshot as JSON alongside screenshots: `<screen>-<state>-dom.json`

**Both artifacts are required per state, per viewport.** A state missing either its screenshot or its DOM snapshot must be re-captured — do not proceed with partial evidence (see Evidence Rules).

---

## Step 4: Render Validation

**Before comparing to the reference**, confirm the code renders what it claims to.

For every element in the DOM snapshot:
1. Does the computed style match what the code specifies?
2. Are props being applied? (Check for silently ignored values)
3. Are theme/token values resolving?

If a prop is silently ignored → **framework bug**. Fix before any visual comparison.

**Rule:** Never compare to the reference until render validation passes.

---

## Step 5: Visual Sanity Gate

**Input:** Screenshots only — no Figma, no spec, no DOM yet  
**Output:** Red-flag findings that bypass normal severity scoring  
**Cannot do:** No measurements yet. No code. Pure visible defect detection.

Before reading the spec or measuring values, each agent must independently scan every screenshot for obvious mechanical defects. The goal is to catch the things humans spot in half a second and agents frequently miss.

### Mandatory red-flag checklist

For every screenshot, answer yes/no:

- [ ] Any text truncated, clipped, or overflowing its container?
- [ ] Any element touching another element when there should be clear space?
- [ ] Any large unexpected empty space inside a container?
- [ ] Any element visibly misaligned (title center but subtitle left, icon baseline off, etc.)?
- [ ] Any missing expected chrome (back button, header, footer, safe-area inset)?
- [ ] Any icon/logo placeholder still visible where a real asset belongs?
- [ ] Any duplicated or overlapping elements?
- [ ] Any horizontal scrollbar, cut-off card, or overflow indicator?
- [ ] Any button/input that is too small, too wide, or not respecting its container edges?

### Rule

Any "yes" = **automatic fail of the current pass**. Do not assign severity. Convert each red flag into a TODO and route straight to FIX. The detailed SCAN may run in parallel, but red flags take precedence.

**Why:** If the agent asks "does this look right?" on a screenshot with clipped text, it has failed. This gate forces the issue to be fixed before any nuanced comparison.

---

## Step 6: SCAN (6 Parallel Agents)

**Input:** Spec + captures + DOM snapshots (max 3 screens/sections/components in this pass)  
**Output:** Raw findings per agent  
**Cannot do:** No code suggestions. No severity/type assignment. Pure measurement.

### Agent A — Elements
Font family, size, weight, color, line-height, letter-spacing. Icons: asset, size, tint. Buttons: color, radius, text. Borders, shadows, separators. Backgrounds, gradients, opacity. **Do NOT assess layout/spacing.**

### Agent B — Spacing & Proportions
Every gap as % of screen height/width. Whitespace distribution (header %, content %, spacer %, footer %). Flag imbalances. **Do NOT assess typography/colors.**

### Agent C — Alignment & Centering
Horizontal (left/center/right). Vertical (top/center/bottom). Container centering (cx child vs cx parent). Text centering. Dialog/modal centering. Button label centering. **Flag any mismatch.**

### Agent D — Overflow & Clipping
Measure every text node and positioned element against its parent/container. Flag any rect that exceeds parent bounds, any `overflow: hidden` cutting visible content, any fixed-width truncation, any element rendered off-canvas. Use `getBoundingClientRect()` and compare to parent. **Do NOT assess color/style — only geometry and overflow.**

### Agent E — Spacing Enforcement
Audit every adjacent pair and every container. Flag:
- Zero or near-zero gap where the spec or system scale requires > 0
- Double gaps (margin + gap, padding + margin covering the same space)
- Off-scale spacing values (e.g., 13px when scale is 4/8/12/16/24)
- Missing internal padding on cards/buttons/inputs
- Equal-looking elements using different spacing values

**Do NOT assess typography/colors.**

### Agent F — Alignment Grid
Build an implicit grid per screen and across screens. Flag:
- Left edges that should align but don’t (headers, cards, section labels, content)
- Right edges that should align but don’t (trailing pills, values, CTAs)
- Baseline drift between text siblings
- Elements centering differently than peers
- Cross-screen positional drift of shared chrome (back button, title, content start)

Use bounding-rect coordinates, not visual impression. **Do NOT assess color/style.**

### Rules
1. Feed agents extracted DOM values — don't let them guess from screenshots. Screenshots still accompany the input; only the *values* come from DOM. In visual-only mode, DOM values are compared against the frozen derived spec with tolerances — never against re-eyeballed reference pixels.
2. State framework conventions (padding order, prop names).
3. **Require numeric measurements — "text looks small" or "looks off" is not a finding.**
4. Every finding must include a `measured` block: `{ element, property, value, expected, delta }`.
5. Call out state differences (populated vs placeholder).
6. Prefer relative comparison for screenshots; absolute only from DOM. In visual-only mode, absolute comparison is implementation DOM vs the derived spec; the reference itself is only ever compared visually (side-by-side).
7. Agent D/E/F findings bypass the "side-by-side visibility" severity rule: clipping, missing spacing, and misalignment are mechanical defects even when subtle, because they are objective and measurable.

### Known false positives to avoid

| False positive | Prevention |
|---|---|
| "Padding is wrong!" | State framework's padding order |
| "Text is left-aligned!" | Include `text-align`, not just bounding rect |
| "Input color wrong!" | Check if it's placeholder vs populated state |
| "Separator missing!" | Re-verify — may be JPEG artifact |
| "Shadow missing!" | Use `getComputedStyle().boxShadow` |
| "Blue tint on white!" | Compare hex from DOM, not visual impression |
| "Not pill-shaped!" | Check `borderRadius` from DOM |

---

## Step 7: Consistency Scan (Cross-Screen)

**Input:** System spec + per-screen specs + DOM snapshots from the current batch (max 3 screens)  
**Output:** Consistency findings (added to the consolidation in Step 9)  
**Cannot do:** No code. No guessing. Figma is the source of truth.

**This step runs after per-screen SCAN but before consolidation.** It compares screens against each other and against the system spec.

### What to check

1. **Safe area consistency:** Do all full-screen pages have the same top/bottom inset? Extract from DOM.
2. **Back button consistency:** Same position (x, y), same icon, same size, same tint across all screens that have one? Extract from DOM.
3. **Content start position:** Does main content start at the same y-position on comparable screens? Extract bounding rects from DOM.
4. **Horizontal padding:** Is the left/right padding the same on all full-screen content? Extract from DOM.
5. **Spacing scale adherence:** Are all spacing values on the scale defined in the system spec? Any off-scale values (e.g., 17px when scale is 4/8/16/24)?
6. **Typography scale adherence:** Same font sizes/weights for same hierarchy levels across screens?
7. **Color token consistency:** Same colors for same element types (e.g., all primary buttons same bg color)?
8. **Component pattern consistency:** Same component renders with same dimensions/radius/padding everywhere it appears?

### How to handle Figma variation

- If Figma intentionally varies an element between screens (e.g., modal has no back button, a tab screen has different content start position), the system spec should document this as `intentional`.
- The consistency scan checks: does the implementation match Figma's intent? If Figma says screens A and B have back button at the same position but the implementation differs, that's a consistency bug → TODO.
- If Figma intentionally varies and the implementation matches Figma → pass. No false uniformity.

### Consistency TODO format

Same TODO format as per-screen findings, but with `type: consistency` and `element:` referencing the cross-screen comparison:

```
- [ ] consistency | alignment: Back button x-position differs across screens
  element: .back-button (Home vs Settings)
  expected: 16px from leading on both | actual: 16px on Home, 24px on Settings
  state: home-default, settings-default @ 375x812
  evidence: pass1/home-default-375.png, pass1/settings-default-375.png, DOM rect x=16 vs x=24
  fix: align Settings back button to 16px in Settings.tsx
  risk: may shift Settings nav title
  found: consistency-scan pass 1
  regression_attempts: 0
```

---

## Step 8: Designer Review (Subjective Agent)

**Input:** Screenshots from the current batch, no spec, no DOM, no grounding  
**Output:** Subjective findings sent to validation  
**Cannot do:** No code. No measurement. No reference lookup.

Prompt this agent as a senior product designer doing a quick visual sweep. It sees only the screenshots, as a human stakeholder would.

### What it flags

- Weak visual hierarchy (e.g., two headings compete)
- Dead or excessive whitespace
- Colors that feel wrong even if hex-matched (e.g., a disabled-looking primary button)
- Misread affordances (something looks tappable when it shouldn't)
- Tension between neighboring elements
- Overall rhythm imbalance

### Output format

Each finding must include:

- `what feels off` — one plain-language sentence
- `why it matters` — design rationale
- `measurable translation` — the concrete change to make (e.g., "increase font-weight from 500 to 600", "remove 8px extra top padding")
- `confidence` — high / medium / low

**Vague output is rejected.** "Feels off" without translation goes back.

### Validation

A second agent (or the consolidator) validates each subjective finding:

1. **Check the reference.** Does Figma actually support this? If the reference contradicts it, reject.
2. **Check system spec.** Is it an intentional deviation? If yes, document it; do not create a TODO.
3. **Check measurability.** Can the translation be verified via DOM? If not, reject and ask for specificity.

Valid findings become TODOs with `type: designer`. Invalid findings are discarded with a one-line reason.

---

## Step 9: Consolidate

**Input:** Raw findings from A/B/C/D/E/F + Visual Sanity Gate + Consistency Scan + Designer Review  
**Output:** `ui-review/todos/ui-todo-<screen>.md`  
**Cannot do:** No code changes.

1. Collect all reports.
2. Deduplicate (same element flagged by two agents).
3. Split combined issues — one per TODO.
4. Verify each finding has all required fields. **Reject if any missing.**
5. Assign `type` and `layer`.
6. Initialize `regression_attempts: 0`.

### TODO format

See `templates/todo-template.md`. Every TODO must have:

- `type` (mechanical | consistency | designer | waived | rejected)
  - `mechanical` — objective mismatch vs reference or system spec
  - `consistency` — cross-screen drift
  - `designer` — validated subjective finding
  - `waived` — user-approved exception
  - `rejected` — invalid/ambiguous, returned to SCAN
- `layer` (typography | spacing | layout | color | component | consistency | visual-sanity | overflow | alignment-grid | subjective)
- `what's wrong` (one sentence)
- `element` (CSS selector)
- `expected` / `actual` (values; visual-only mode: `expected: ~16px (estimated, ±4px)` — verdict is within tolerance, not exact delta)
- `measured` (numeric evidence: `{ element, property, value, expected, delta }`)
- `state` + `viewport`
- `evidence` (screenshot + DOM ref)
- `fix` (bounded suggestion)
- `risk` (what could regress)
- `found` (which agent, which pass)
- `regression_attempts` (number, incremented on each re-scan where still open)

**Missing any field = reject back to SCAN.** The fix agent never sees incomplete TODOs.

For mechanical defects (clipping, overflow, missing spacing, misalignment), the `measured` block is mandatory and must include exact pixel deltas. Findings without measurements are rejected automatically. In visual-only mode, deltas are judged against the TODO's tolerance — not against zero.

### No invisible backlog

Every TODO must land in one of these end states:
- **Fixed** → moved to Resolved
- **Rejected** → moved to Rejected with reason
- **Waived** → type changed to `waived`, with who waived it and why

There is no "low priority" pile. If it is open, it is expected to be addressed.

---

## Step 10: Fix

**Input:** `ui-todo-<screen>.md`  
**Output:** Code changes  
**Cannot do:** No re-scanning. No editing outside listed files.

### Fix order
1. System/token level (fix shared tokens — resolves consistency issues across all screens at once)
2. Theme/token level (fix the shared value, propagates everywhere)
3. Screen level (hardcoded values)
4. Component level (shared components)

### Rules
- **Fix by value, not by feel.** Use the exact expected value from the TODO.
- **Stay bounded.** Only touch files listed in the TODO. If the real fix is elsewhere, create a new TODO.
- **One TODO at a time.** Don't batch conflicting fixes.
- **No assumptions.** If ambiguous, reject it.

### Rejection

Valid reasons: cannot locate element, issue not reproducible, ambiguous scope, needs design intent.

Rejected TODOs get: `rejected: <reason>`, `needs: <what to re-submit>`, `by: <who rejected>`. Consolidator must re-verify and resubmit.

---

## Step 11: Fix Verifier (Self-Review)

**Input:** Fixed code + original TODO + before screenshots  
**Output:** Fix log entry + verdict  
**Cannot do:** No fixing. No reclassifying.

**The fix verifier does not trust the fix agent.** It independently confirms every fix.

### Checks
1. **Value:** Did the expected value land in the DOM? (Re-extract computed styles. Visual-only mode: within tolerance of the derived spec — and the side-by-side with the reference shows the difference resolved.)
2. **Element:** Is the target still present and correctly selected?
3. **Regression:** Screenshot the region. Compare to before. Flag shifts.
4. **Neighbors:** Are nearby elements still correct?

### Result
- **Pass** → close TODO, write fix log, proceed to full re-scan
- **Fail** → reject back to fix agent with evidence. No user handoff.
- **Needs design** → escalate to human (only if genuinely ambiguous)

Fix log format: see `templates/fix-log-template.md`. One table per screen, one row per fix. Verdict is a measurement, not opinion.

---

## Step 12: Full Re-Scan

After fix verifier passes, do a **full re-capture and re-scan** — not just the fixed element.

A fix that resolves one issue may shift something else. By re-scanning everything, regressions are caught.

1. Increment pass: `pass{N+1}/`
2. Re-capture all states
3. Re-run render validation
4. Re-run Visual Sanity Gate
5. Re-run SCAN A/B/C/D/E/F
6. Re-run consistency scan (Step 7) — compare current batch against system spec again
7. Re-run designer review (Step 8) on the current batch
8. Consolidate
9. Regression classifier:
   - **Resolved:** open TODO from previous pass is now fixed → move to Resolved
   - **Still open:** same TODO remains → increment `regression_attempts` by 1
   - **Regression:** previously fixed TODO reappears → create new TODO tagged `regression`, link to original
   - **New:** newly discovered TODO
10. Compare: old TODOs resolved? New TODOs (regressions)?

### Convergence

**Converging:** new items decreasing, no regressions, regression_attempts staying low.

**Not converging:** fixing one thing breaks another (refactor needed), same items reopen (wrong fix), TODOs accumulating regression_attempts.

---

## Step 13: Human Review (Last Resort)

**Never ask "does this look right?" on clearly broken UI.**

Human review is the escape hatch, not the default reviewer.

### Escalate to human only when:
- A TODO has `regression_attempts: 3` and still cannot be resolved or rejected.
- The reference is genuinely ambiguous (compression, cropped, missing state, contradictory frames).
- Fix and verifier disagree repeatedly on the same TODO.
- The user explicitly asks for judgment.

### Do NOT escalate for:
- Objective mismatches — fix automatically.
- Anything verifiable via DOM/screenshots.
- First-pass findings. Those go through FIX + FIX VERIFIER first.
- Vague designer-agent complaints that haven't been validated.

---

## Step 14: Update patterns.md

Record mistakes, framework quirks, and recurring issues. Append-only. Max 5 bullets per entry. Read at session start. Check before sign-off.

**Template:** `templates/patterns-template.md`

---

## Step 15: Copy Dashboard

**The agent does not generate any data for the dashboard.** The dashboard is a static HTML file that parses the markdown files directly.

1. Copy `templates/dashboard-template.html` → `ui-review/dashboard.html`. That's it.
2. The HTML parses all `.md` files and screenshots from the `ui-review/` folder at view time.
3. To view: open `dashboard.html` in a browser → "Choose Folder" → select `ui-review/`.

**Template:** `templates/dashboard-template.html`

### Dashboard views

| View | Shows |
|---|---|
| Overview | Status banner, summary cards, convergence chart, screen status table |
| Screens | Per-screen: fix log, TODOs with audit trail, before/after images, convergence |
| Gallery | All screenshots collectively — every screen, state, pass. Filter by pass. Click to enlarge. |
| Consistency | Cross-screen comparison: safe areas, nav, content start, padding, spacing scale adherence |
| Pass History | Timeline: new items, resolved, rejected, regressions, scan findings per pass |
| Agent Audit | Every TODO lifecycle (found by → status → verifier verdict), agent performance table |
| Patterns | Learned patterns + recurring issues |
| Performance | Fix success rate, rejection rate, stuck TODO resolution, items-per-pass trend |

### When to re-copy
- Only once at the start (or if the template changes). The HTML never needs updating — it reads the markdown files fresh every time you open it.

### Attestation flow
1. Open `dashboard.html` in browser → Choose Folder → select `ui-review/`.
2. Overview: converged? Open TODOs? Trend down?
3. Screens: fix log verdicts, before/after, open TODOs.
4. Gallery: scan all screenshots collectively — any visible regressions or mismatches?
5. Pass History: items decreasing? rejections reasonable? regressions caught?
6. Agent Audit: which agent found what? rejection reasons valid? verdicts evidence-based?
7. Stuck TODOs: any TODO with 3+ regression attempts? Human needed?
8. Patterns: recurring issues? prior mistakes avoided?
9. Attest or reject (specify which TODOs need re-work).

---

## Scope Limiter

**Rule:** Each pass reviews **no more than 3 screens, sections, or components** at a time.

- If the project has 6 screens, run two passes of 3 screens each.
- Within a screen, if there are many sections, pick the top 3 riskiest/most visible.
- A "component" means one reusable element (e.g., button, input, card) reviewed across states.

**Why:** Large batches encourage skim-and-sign-off. Small batches force the agent to look at every element and produce fewer hallucinated "looks fine" judgments.

**Ordering:** Start with the most visually complex or highest-traffic screens. Leave simple/empty states for later passes.

---

## Exit Conditions

Stop when ALL true:
1. Zero open TODOs across all screens (excluding `waived`)
2. Last pass found zero new items
3. No regressions in the last pass
4. No TODO has `regression_attempts >= 3` (those must be fixed, rejected, waived, or escalated)
5. All waived TODOs have an owner and reason

**Visual-only mode:** condition 1 reads as "all TODOs resolved within tolerance", and sign-off additionally requires the designer agent's visual-equivalence confirmation with side-by-side evidence attached. Never claim "pixel-perfect" against a screenshot reference — claim "visual equivalence within tolerance".

---

## Agent Roles

| Agent | Reads | Writes | Cannot do |
|---|---|---|---|
| System Spec Agent | Reference (3+ screens) | system-spec.md | No code, no silent guessing |
| Spec Agent | Reference | spec file | No code, no silent guessing (visual-only: estimate once, snap, mark `estimated`) |
| Capture Agent | Spec | Screenshots + DOM | No judgment |
| Visual Sanity Gate | Screenshots only | Red-flag findings | No spec, no DOM, no type assignment |
| SCAN A/B/C/D/E/F | Spec + captures + DOM | Raw findings | No code, no type assignment |
| Consistency Scanner | System spec + current batch DOMs | Consistency findings | No code, no type assignment |
| Designer Agent | Screenshots only | Subjective findings (validated) | No reference, no DOM, no code |
| Consolidator | Raw findings (incl. consistency + designer) | todo file | No code changes |
| Fix Agent | TODOs | Code | No re-scan, no out-of-scope edits |
| Fix Verifier | Fixed code + TODOs | Fix log + verdict | No fixing |
| Human | Dashboard + stuck TODOs | Approval/waivers | — |

Orchestrator never mixes roles. Dispatches based on current artifact.

---

## Anti-Patterns

| Anti-pattern | Do instead |
|---|---|
| "Looks good to me" | Measure with DOM/dev tools |
| Fixing by feel | Use exact expected value |
| Comparing on one device | Compare on 2+ screen sizes |
| Skipping states | Check all states in capture matrix |
| Bulk-fixing without re-capturing | Loop back to CAPTURE after every fix |
| No reference in TODO | Always link evidence |
| Human review on broken UI | Fix first; escalate only stuck TODOs |
| Agent assumes fix worked | Fix verifier confirms via DOM independently |
| Vague findings | Consolidator enforces schema; rejections allowed |
| Combined issues in one TODO | One issue per TODO, always |
| Per-screen perfect but inconsistent across screens | Run consistency scan against system spec before sign-off |
| Forcing uniformity when Figma varies intentionally | Document intentional deviations in system spec; match Figma intent, not false uniformity |
| Ignoring clipped/truncated text | Visual Sanity Gate + Agent D must measure overflow before any sign-off |
| Missing obvious spacing gaps or double gaps | Agent E measures every adjacent pair against the spacing scale |
| Signing off on misaligned elements | Agent F compares bounding-rect coordinates; opinion is not evidence |
| Skipping Visual Sanity Gate | Run the gate before detailed SCAN; any red flag fails the pass |
| Reviewing too much at once | Cap each pass at 3 screens/sections/components |
| Leaving TODOs open "because they're low priority" | Fix, reject, or waive every TODO; no invisible backlog |
| Skipping designer review | Run subjective agent after consistency scan, validate findings |
| Escalating early | Only escalate after 3 regression attempts or genuine ambiguity |
| Skipping screenshot capture because "DOM has the values" | Both artifacts are mandatory per state — screenshots anchor the Sanity Gate and evidence (see Evidence Rules) |
| Re-eyeballing the reference every pass to invent new expected values | Derive the spec once and freeze it; update explicitly with a changelog note if proven wrong |
| Chasing ±1px deltas against estimated values | Apply tolerances (±4px spacing); file TODOs only outside tolerance |
| Claiming "pixel-perfect match" against a screenshot reference | Claim visual equivalence within tolerance, with side-by-side evidence |

---

## Pass Cadence

Each pass reviews **max 3 screens/sections/components**.

| Pass | Focus | Human? |
|---|---|---|
| 1 | Scan first batch, capture all TODOs, fix mechanical blockers | No |
| 2 | Fresh capture, confirm fixes, catch regressions, tackle next batch | No |
| 3+ | Fresh capture, polish remaining items, monitor regression_attempts | Only if `regression_attempts >= 3` |

Each pass starts from CAPTURE and runs the Visual Sanity Gate — no exceptions.

**Human involvement is the exception, not the norm.** Most reviews should converge without escalation.
