# UI Spec: <Screen>

- Source: `src/screens/<file>`
- Reference: `<figma or screenshot>`
- Mode: `<inspectable | visual-only>`
- Pass: 1

> **Visual-only mode:** every value below is derived — estimated from the reference
> screenshot once, snapped to the standard scale (4px spacing grid, standard type
> ramp, clean color tokens), and marked with confidence. Write derived values as
> `~24px (est, high)`. The derived spec is frozen after extraction — never re-eyeball
> the reference mid-loop; update the spec explicitly with a changelog note if proven wrong.

---

## Capture Matrix

| State | Viewport | Notes |
|-------|----------|-------|
| default | 375x812 | As loaded |
| focused | 375x812 | After tapping input |
| error | 375x812 | After validation fail |
| scrolled | 375x812 | If content > viewport |
| default | 1440x900 | Desktop |

---

## Layout

| Element | Position | Alignment | Scroll | Safe Area |
|---------|----------|-----------|--------|-----------|
| Header | top fixed | center | no | top safe |
| Content | below header | left | yes | — |
| Footer | bottom fixed | center | no | bottom safe |

---

## Typography

| Element | Family | Size | Weight | Line-h | Tracking | Color | Align |
|---------|--------|------|--------|--------|----------|-------|-------|
| Title | Inter | 24px | 600 | 32px | -0.5px | #1A1A1A | left |
| Body | Inter | 16px | 400 | 24px | 0 | #4A4A4A | left |

---

## Colors

| Element | Property | Value | Opacity |
|---------|----------|-------|---------|
| Header | bg | #FFFFFF | 100% |
| Button | bg | #0066FF | 100% |
| Overlay | bg | #000000 | 40% |

---

## Spacing

| Element | Property | Value |
|---------|----------|-------|
| Header | padding | 16px 24px |
| Content | padding | 24px |
| Title gap | margin-bottom | 8px |
| Section gap | margin-bottom | 32px |

---

## Borders & Radius

| Element | Border | Radius | Shadow |
|---------|--------|--------|--------|
| Card | 1px #E0E0E0 | 12px | 0 2px 8px rgba(0,0,0,0.08) |
| Button | none | 8px | none |
| Input focus | 2px #0066FF | 6px | none |

---

## Icons

| Element | Asset | Size | Tint |
|---------|-------|------|------|
| Back arrow | arrow-left.svg | 24x24 | #1A1A1A |
| Logo | logo.svg | 120x32 | original |

---

## States

| Element | State | Difference |
|---------|-------|------------|
| Button | default | bg #0066FF |
| Button | pressed | bg #0052CC |
| Button | disabled | bg #CCC, text #999 |
| Input | focused | border #0066FF 2px |
| Input | error | border #FF3B30 |
| Input | empty | placeholder #999 |

---

## Motion

| Element | Trigger | Duration | Easing | Property |
|---------|---------|----------|-------|----------|
| Modal | open | 200ms | ease-out | opacity + translateY |
| Button | press | 100ms | ease | scale(0.97) |

---

## Overflow & Clipping

| Element | Container | Expected Behavior | Max Width | Ellipsis |
|---------|-----------|-------------------|-----------|----------|
| Banner text | screen width | wrap or truncate with ellipsis | 100% | yes |
| Card title | card inner width | truncate if too long | — | yes |
| Row label | row width | wrap 2 lines max | — | no |

---

## Alignment Grid

| Element | Left Edge | Right Edge | Vertical Center | Baseline |
|---------|-----------|------------|-----------------|----------|
| Header title | 16px | — | center in 56px header | — |
| Section label | 16px | — | — | — |
| Card content | 16px | 16px | — | — |
| Trailing pill | — | 16px | center with title | — |
| CTA | 16px | 16px | — | — |

---

## Edge Cases

| Case | Expected |
|------|----------|
| Long text | 2 lines, ellipsis |
| Small screen 320px | Logo hidden, title 18px |
| Keyboard open | Content shifts up, no overlap |
| No data | Empty state illustration + message |

---

## Blind Spots

- [ ] Font weight exact (500 vs 600 vs 700)
- [ ] Line-height extracted (not "Auto")
- [ ] Letter-spacing captured
- [ ] Opacity verified (overlays, disabled)
- [ ] Padding symmetry (top != bottom?)
- [ ] Border vs background color distinguishable
- [ ] Icon size vs touch target (24px vs 44px)
- [ ] Placeholder vs input text color
- [ ] Scroll shadows present
- [ ] Empty states defined
- [ ] Safe areas handled
- [ ] Text truncation / overflow rules defined
- [ ] Zero-gap adjacencies checked
- [ ] Double-gap fixes not re-introduced
- [ ] Cross-screen alignment of shared chrome verified
