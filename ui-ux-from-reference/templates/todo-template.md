# UI TODO: <Screen>

- Source: `src/screens/<file>`
- Reference: `<figma or screenshot>`
- Mode: `<inspectable | visual-only>`
- Pass: <N>

---

## Open

```
- [ ] <type> | <layer>: <what's wrong>
  element: <selector>
  expected: <value> | actual: <value>
  measured: { element: <selector>, property: <prop>, value: <num>, expected: <num>, delta: <num> }
  state: <state> @ <viewport>
  evidence: <screenshot + DOM ref>
  fix: <what to change, where>
  risk: <what could break>
  found: <agentA|B|C|D|E|F|visual-sanity|consistency|designer> pass <N>
  regression_attempts: 0
```

`type`: `mechanical` | `consistency` | `designer` | `waived` | `rejected`

**Visual-only mode:** `expected` carries its estimate and tolerance — `expected: ~16px (estimated, ±4px)`. The verdict is within tolerance, not exact delta. File TODOs only outside tolerance; `actual` and `measured` still come from DOM.

<!-- Example:
- [ ] mechanical | typography: Heading weight is Medium
  element: .header h1
  expected: 600 | actual: 500
  measured: { element: .header h1, property: fontWeight, value: 500, expected: 600, delta: 100 }
  state: home-default @ 375x812
  evidence: pass1/home-default-375.png, DOM fontWeight=500
  fix: font-weight → 600 in home.module.css:8
  risk: none
  found: agentA pass 1
  regression_attempts: 0

- [ ] mechanical | icons: Back arrow missing
  element: .header .back-icon
  expected: arrow-left.svg 24x24 | actual: absent
  measured: { element: .header .back-icon, property: count, value: 0, expected: 1, delta: 1 }
  state: home-default @ 375x812
  evidence: pass1/home-default-375.png, no element in DOM
  fix: add back arrow to Header.tsx
  risk: may shift title position
  found: agentA pass 1
  regression_attempts: 0

- [ ] mechanical | overflow: Banner text clipped at right edge
  element: .status-banner .message
  expected: rect.right ≤ 343 | actual: rect.right = 357
  measured: { element: .status-banner .message, property: right, value: 357, expected: 343, delta: 14 }
  state: order-status-default @ 375x812
  evidence: pass1/order-status-default-375.png, DOM rect {right: 357}, container {right: 343}
  fix: remove fixed width or add flex-wrap in order-status.ts
  risk: may increase banner height
  found: agentD pass 1
  regression_attempts: 0

- [ ] designer | color: Primary button looks disabled
  element: .cta-button
  expected: dominant #0066FF with high contrast | actual: #6B8CFF, visually washed out
  measured: { element: .cta-button, property: backgroundColor, value: #6B8CFF, expected: #0066FF, delta: unknown }
  state: home-default @ 375x812
  evidence: pass1/home-default-375.png, reference frame CTA
  fix: set background-color to #0066FF in Button.tsx primary variant
  risk: none
  found: designer pass 1
  regression_attempts: 0

- [ ] mechanical | spacing: Section gap too tight (visual-only mode)
  element: .content section + section
  expected: ~24px (estimated, ±4px) | actual: 8px
  measured: { element: .content section+section, property: marginTop, value: 8, expected: 24, delta: -16 }
  state: home-default @ 375x812
  evidence: pass1/home-default-375.png side-by-side with reference (density clearly tighter), DOM marginTop=8
  fix: section margin → 24px in home.css
  risk: page height grows; re-check scrolled state
  found: agentB pass 1
  regression_attempts: 0
-->

---

## Resolved

```
- [x] <type> | <layer>: <what was wrong>
  expected: <value> | actual: <fixed value>
  fixed: pass <N> | commit <hash>
  verifier: pass | <evidence>
```

<!-- Example:
- [x] mechanical | typography: Heading weight is Medium
  expected: 600 | actual: 600
  fixed: pass 2 | commit abc123
  verifier: pass | DOM fontWeight=600
-->

---

## Rejected

```
- [ ] <type> | <layer>: <what's wrong>
  rejected: <reason>
  needs: <what to re-submit>
  by: <fix_agent|consolidator|fix_verifier>
```

<!-- Example:
- [ ] mechanical | spacing: Gap between subtitle and input
  rejected: cannot locate .subtitle, actual selector is .home-subtitle
  needs: re-verify selector and resubmit
  by: fix_agent
-->

---

## Waived

```
- [ ] waived | <layer>: <what was flagged>
  waiver_by: <user or reason>
  reason: <why it will not be fixed>
```

<!-- Example:
- [ ] waived | spacing: Extra 4px gap below header on iPhone SE
  waiver_by: user
  reason: Reference is ambiguous on 320pt wide screens; acceptable platform quirk
-->

---

## Pass Summary

| Pass | New | Fixed | Rejected | Still Open | Regressions | Mechanical | Consistency | Designer | Converging? |
|-----|-----|-------|----------|------------|-------------|------------|-------------|----------|-------------|
| 1   |     |       |          |            |             |            |             |          |             |
| 2   |     |       |          |            |             |            |             |          |             |
