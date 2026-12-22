# history / design notes

material moved out of the README during the newcomer readme pass, preserved
for the design rationale and operational detail it carries. it may use
internal shorthand and dated references; the README is the newcomer-facing
description.

---

# retention-pond-page

static tunes-add page: `index.html` + `add.css` + `add.js`, talking
to the retention-pond service api at https://add.casuconsulto.click
(data-service in index.html). no build step.

dec 18 2026 (architecture sweep, orphans): this is the source the
deploy-budget registry entry `retention-pond-page` never pointed at
(source_dir was null, verify url was the blocked
retention-pond-page.vercel.app, 402). the `.vercel/` linkage is
deleted — vercel exit. the page is served preview-only at
https://retention-pond-page.preview.casuconsulto.click/ (200 verified
2026-12-21; add.casuconsulto.click/ itself is the service api only).
enrolled as its own repo casuconsulto/retention-pond-page 2026-12-21
(casu doctor not-in-git batch): source_dir unchanged, so the registry
and deploy set needed no move. tests: `node --test tests/site-smoke.test.mjs`.
