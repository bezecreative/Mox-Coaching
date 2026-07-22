# MOX — Season Proposal Site

A single-page, client-facing proposal site for MOX Collective's 6-month consulting packages. Fully self-contained static HTML — no build step, no external dependencies, no CDNs.

**Concept:** *"Some agencies keep you in the dark. We hand you the lights."* A dark cursor-spotlight hero hands off to a light, editorial proposal — premise, one-season-three-phases methodology, three pricing tiers — and closes back in the dark with the CTA in a pool of light.

## Run locally

Any static server works:

```bash
python -m http.server 4177
```

Then open `http://localhost:4177`. (Opening `index.html` directly via `file://` also works.)

## Structure

```
index.html      — the proposal site (all CSS/JS inline)
lab.html        — the header design lab (6 divergent hero concepts; spotlight won)
assets/         — MOX logos + client logos (pulled from wearemox.com)
fonts/          — Indivisible (Regular/Bold woff2) + Gyst (accent serif)
```

## Customizing per client

The page is client-agnostic. The client name appears in exactly three places in `index.html`:

1. `<title>` and `<meta name="description">`
2. The hero meta line — `Proposal № 001 — prepared for …`
3. The CTA `mailto:` subject line

Also per-proposal: the proposal number / issue date / validity in the hero meta and closing section.

**Nonprofit clients:** the pricing section has a 15%-off nonprofit toggle (defaults off). To send a proposal with the discount pre-applied, add `aria-checked="true"` handling or simply instruct the client to flip the switch — or ask Claude to pre-flip it.

**Client logos:** the "In good company" strip lives in the `.trusted` section — each logo is one `<img>` line; add or remove freely.

## Interaction notes

All motion respects `prefers-reduced-motion` (page renders fully lit and static) and hover capability (touch devices get an autonomous light sweep; hover-only effects are skipped).

## ⚠️ Font licensing

`fonts/` contains commercially licensed typefaces (Indivisible, Gyst) covered by MOX's licenses. **Do not make this repository public** without confirming redistribution rights — keep it private.

---
Built by MOX Collective · wearemox.com
