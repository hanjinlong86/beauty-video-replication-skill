# Beauty Video Replication — Full Workflow Skill

An integrated skill (not a single prompt) that turns a reference short video into a replication video with a fixed, locked character face:
**reverse-engineer prompt → lock face → character/outfit asset cards → prompt expansion & polishing → video generation → frame-level QA.**

## What this skill does
Given a reference video or photo, it extracts pose, action, expression, camera, lighting and outfit into a structured fact table, maps them onto your fixed character card, expands the prompt to pore-level realism, and generates a video that looks like a real person — same face every time, outfit swappable by picking asset cards instead of re-describing.

## What's inside
1. **Character card & proportions** — initial character card layout (full body + front/side/back + head angles + detail crops + 6 expressions), character set (three-view, seven-angle, expression sheet, macro, proportion annotations, data table), modeling-face 3 steps (reshape face with hairline exposed → lock sample image → sample as first frame), face-lock rules (card owns face/hair/body; reference lends only outfit/makeup/light; outfit card locks clothing, not face).
2. **Outfit card & asset library** — outfit card layout (left three views, right detail breakdown grid, bottom palette with HEX), four asset types (hairstyle/outfit/shoes/pose) as labeled white-background images fed to the model, shoes separately replaceable, conflict card (pre-assembly checklist of asset clashes), seasonal clothing, natural proportions, candid not posed, de-AI look.
3. **Video reverse prompt** — measure duration/fps, frame extraction + cut detection, fact table (limbs, weight foot, trajectory, expression/eye timing, camera/framing, light direction/color temperature, outfit state, prop ownership), differential description, migration stripping (borrow action/camera/light/rhythm only; strip original face/brand/lines).
4. **Prompt expansion & polishing** — pore-level detail (skin texture, post-makeup flaws, flyaway hair, fabric), de-AI defects in causal groups, UGC realism 5-block structure (already-in-progress opening, camera mistakes, two-part answers), abstract-word translation, hot-dance direction, expression extraction.
5. **Generation & QA** — first-frame check → generate → key-moment frame QA; priority face consistency > realism > action > polish; ~10s segments with last-frame continuation; audio layer re-attached with measured loudness; one variable per A/B.
6. **Background replacement (ask-first)** — before generating from a reference, ask the user whether to replace the background to avoid the original work. No: keep original background. Yes: reverse-engineer the original background's style elements, expand/polish into a same-style different-scene background prompt; character and pose unchanged.

## Example images
- `images/character-card-example.webp` — initial character card
- `images/outfit-card-example.webp` — winter outfit card
- `images/outfit-card-example-2.webp` — grey/black outfit card

Full skill text: `SKILL.md` (Chinese, 2200+ lines). Chinese intro: `README.md`.
