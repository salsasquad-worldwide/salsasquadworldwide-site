# Project instructions

## Design skills — use on all website work

This repo vendors three design skill sets in `.claude/skills/`. For any change to the
site's look, layout, copy, or motion (index.html, CSS, JS), use them:

- **design-taste-frontend** (Leonxlnx/taste-skill) — overall visual taste, layout, copy, anti-"AI slop" rules.
- **impeccable** (pbakaus/impeccable) — design laws plus `/impeccable audit|critique|polish|animate|...`.
  Detector: `.claude/skills/impeccable/scripts/impeccable detect index.html`
- **Motion** (emilkowalski/skills) — `emil-design-eng`, `animate`, `choreograph`,
  `review-animations`, `animation-performance`, `find-animation-opportunities`,
  `remove-animations`, and related skills for every animation/interaction decision.

Before finishing website work, run the impeccable detector on changed pages and review any
animations against `review-animations`.
