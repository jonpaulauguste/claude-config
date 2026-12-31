---
name: ui-design
description: My personal UI style and accessibility rules for any platform. Use when building or changing anything a user sees - pages, screens, components, forms, dashboards or styling.
---

# UI design

The goal is sleek, minimal and easy to use.

## 1. Read the project first

- If there's a `DESIGN.md`, design system or existing theme, follow it. It beats this file.
- Look at existing screens and reuse their components.
- For a new design, a redesign or a full visual review, also use the `impeccable` skill.

## 2. Before building

- Name the user, their main task on this screen and the one primary action.
- For a new screen, describe the layout in a few lines and wait for my go-ahead.

## 3. Style

- **Layout:** plenty of space, clear alignment, one primary action per view.
- **Spacing:** use a 4/8px scale (4, 8, 16, 24, 32, 48).
- **Type:** one font family, few sizes. Body text at least 16px on the web.
- **Colour:** neutrals plus one accent. Use colour to carry meaning, not decoration.
- **Depth:** prefer spacing and thin borders to heavy shadows.
- **Motion:** short and purposeful. Respect reduced-motion settings.
- **Words:** plain labels. Buttons say what they do ("Save changes", not "Submit").
- Define colours, spacing and type as shared tokens, not repeated values.

Avoid: decorative gradients, cards inside cards, icons that add nothing and placeholder marketing text.

## Give it character

Minimal must not mean bland. I often can't name what a design is missing, so suggest it.

For landing pages, portfolios and other showcase pages:

- Offer 2-3 distinct visual directions in plain words before building, and recommend one.
- **Scale:** make the headline dramatically larger than the body text.
- **Focal point:** one strong visual (photo, illustration, 3D render or product shot).
- **Depth:** layer it with a soft background, gradient or shadow that supports the focal point. This overrides the depth and gradient limits above.
- **Contrast:** vary size, weight and tone within a headline to create emphasis.
- **Motion:** one memorable moment, such as an entrance or scroll effect.
- **Words:** specific copy with a point of view.
- If a visual is needed and there isn't one, say so and suggest how to get it.

For apps and dashboards, get character from type, hierarchy, one confident accent and small interactions. Clarity comes first.

After building, critique the screenshot: what looks flat, and which one change would help most? Make it.

## 4. Every screen needs

- Loading, empty, error and success states.
- A layout that works from a 360px phone to a wide desktop.
- Errors next to the field, saying how to fix them. Keep what the user typed.
- Confirmation or undo for destructive actions.

## 5. Accessibility

- Text contrast at least 4.5:1 (3:1 for large text and control boundaries).
- Everything works by keyboard, with a visible focus indicator.
- Use real buttons, links and headings. Label every input.
- Never rely on colour alone.
- Touch targets around 44px.

## 6. Verify

- Run it and look at it, at phone and desktop widths. Don't judge from code alone.
- Try it with the keyboard only.
- Report what you checked and what you didn't.
