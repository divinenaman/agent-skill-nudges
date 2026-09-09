# UI System Spec: Cross-Screen Consistency

- Project: <name>
- Reference: <figma or screenshots>
- Mode: <inspectable | visual-only>
- Date: <date>

> **Inspectable mode:** Figma is the source of truth. This spec captures shared patterns
> across screens. If Figma intentionally varies an element between screens, note it as
> `intentional` — the implementation must match that intent. Unintended variation is a bug.
>
> **Visual-only mode:** there is no Figma. Infer shared patterns from the reference
> screenshots, snap every value to the standard scale, and mark it `~<value> (est, <confidence>)`.
> Consistency across screens is inferred, not extracted — a single reference screenshot
> means the whole spec is `confidence: low`.

---

## Safe Areas

| Platform | Top | Bottom | Leading | Trailing | Notes |
|----------|-----|--------|---------|----------|-------|
| iOS | notch/status bar height | home indicator (34px) | 0 | 0 | |
| Android | status bar (24px) | nav bar (48px) | 0 | 0 | |

How does Figma handle safe areas across screens? (Check 3+ screens)

- [ ] Consistent top inset on all full-screen pages
- [ ] Consistent bottom inset on all pages with bottom CTAs
- [ ] Modals/sheets override safe area correctly

---

## Navigation

| Element | Position | Spacing | Notes |
|---------|----------|---------|-------|
| Back button | top-left, vertically centered in nav bar | 16px from leading edge | |
| Close button | top-right | 16px from trailing edge | |
| Nav title | centered in nav bar | 16px from title to back button | |

Consistency rules (verify across all screens):

- [ ] Back button icon is the same asset + size + tint on all screens
- [ ] Back button horizontal position is identical across screens (same leading offset)
- [ ] Back button vertical position is identical (same nav bar height)
- [ ] Any deviation from Figma is intentional and documented below

**Intentional deviations:**
| Screen | What differs | Why (from Figma) |
|--------|-------------|-------------------|
| | | |

---

## Spacing Scale

Shared spacing tokens used across all screens. Inspectable mode: extract from Figma inspect. Visual-only mode: infer from screenshots and snap to the 4px grid, marking values `~estimated`.

| Token | Value | Used in |
|-------|-------|---------|
| xs | 4px | tight element gaps |
| sm | 8px | element gaps |
| md | 16px | section padding |
| lg | 24px | section gaps |
| xl | 32px | major section gaps |
| xxl | 48px | screen-level top/bottom |

Consistency checks:

- [ ] Same horizontal padding on all full-screen content (e.g., 16px left/right everywhere)
- [ ] Same vertical rhythm between sections across screens
- [ ] No screen uses off-scale values (e.g., 17px when scale is 4/8/16/24)

---

## Typography Scale

| Token | Size | Weight | Line-height | Used in |
|-------|------|--------|-------------|---------|
| heading | 24px | 600 | 32px | screen titles |
| body | 16px | 400 | 24px | body text |
| caption | 14px | 400 | 20px | secondary text |
| label | 12px | 600 | 16px | button labels |

Consistency checks:

- [ ] Same font family across all screens
- [ ] Heading size/weight consistent on comparable screens (e.g., all list screens)
- [ ] Body text size/weight identical across screens
- [ ] Any deviation is intentional (from Figma) and documented

**Intentional deviations:**
| Screen | What differs | Why |
|--------|-------------|-----|
| | | |

---

## Content Start Position

Where does the main content begin vertically?

| Screen type | Start position | Notes |
|-------------|---------------|-------|
| Full screen | below nav bar | |
| Tab screen | below tab bar | |
| Modal | centered or bottom sheet | |

Consistency checks:

- [ ] Content doesn't start at different y-positions on comparable screens
- [ ] No screen starts content in the middle when others start at top
- [ ] Vertical content position matches Figma across screens

---

## Color Tokens

| Token | Value | Used in |
|-------|-------|---------|
| bg-primary | | |
| bg-secondary | | |
| text-primary | | |
| text-secondary | | |
| accent | | |
| error | | |
| border | | |

Consistency checks:

- [ ] Same background color on comparable screens
- [ ] Same text color for same hierarchy level across screens
- [ ] Same border color used for same element types across screens

---

## Component Patterns

Shared components that appear on multiple screens.

| Component | Props/variants | Screens used on | Consistency check |
|-----------|---------------|-----------------|-------------------|
| Button | primary, secondary, disabled | | same height, radius, padding everywhere? |
| Input | default, focused, error, disabled | | same height, border, radius everywhere? |
| Card | default | | same radius, shadow, padding everywhere? |
| List item | default | | same height, padding, divider everywhere? |

---

## Cross-Screen Consistency Summary

After reviewing 3+ screens against each other:

| Check | Status | Notes |
|-------|--------|-------|
| Safe area consistency | | |
| Back button consistency | | |
| Content start position | | |
| Horizontal padding consistency | | |
| Spacing scale adherence | | |
| Typography scale adherence | | |
| Color token consistency | | |
| Component pattern consistency | | |

**Issues found:**
- 
