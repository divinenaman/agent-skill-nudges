# Learned Patterns

Append-only memory. Read at session start. Check before sign-off. Never delete entries.

---

## Add Entry

Max 5 bullets. Append to bottom.

```
### <title>
- Context: <screen/component>
- Mistake: <what went wrong>
- Correction: <verified fix>
- Root cause: <token misread / framework quirk / assumption>
- Verified by: <pass or commit>
```

<!-- Examples:

### Button border-radius overridden by inline style
- Context: All screens with CTA buttons
- Mistake: Set border-radius via token, but inline 4px overrode it
- Correction: Removed inline border-radius from Button.tsx
- Root cause: Inline styles silently override theme tokens
- Verified by: pass 2, commit abc123

### Figma line-height "Auto" mapped to CSS normal
- Context: All text elements
- Mistake: Assumed "Auto" = CSS normal. Actual was 1.4x font-size.
- Correction: Extract line-height as number from Figma inspect panel
- Root cause: Figma "Auto" ≠ CSS "normal"
- Verified by: pass 1, commit def456

### Missed clipped text in screenshot sign-off
- Context: order-status banner
- Mistake: Signed off on screenshot where banner text overflowed right edge
- Correction: Added Visual Sanity Gate + Agent D overflow measurement; rejected any pass with clipping
- Root cause: Agent compared overall impression instead of measuring element rects
- Verified by: pass 2, no clipping detected in re-scan
-->

---

## Recurring Issues

| Pattern | Screens | Root Cause | Resolved? |
|---------|---------|------------|-----------|
|         |         |            |           |
