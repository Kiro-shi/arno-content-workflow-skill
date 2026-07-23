---
name: arno-content-workflow
description: Produce Arno-style character IP content from idea to publishable image-post package. Use when creating, refining, or reviewing Arno content ideas, Xiaohongshu/Douyin image posts, wordless 4-panel or 6-panel comics, low-battery character scenes, one-child-two-dogs emotional scenes, Dreamina/Jimeng generation plans, prompt packs, generated image QA, rerun decisions, or final publishing materials that require user confirmation gates and privacy-safe handling.
---

# Arno Content Workflow

Use this skill to turn an Arno content idea into a checked content package: candidate synopsis, column fit, storyboard, prompt plan, generation cost confirmation, generated-image QA, rerun plan, final selected assets, and platform copy.

Do not include API keys, account tokens, cookies, private local paths, raw generation JSON, credit balances, unreleased image assets, or user-specific account state in any public artifact. Use placeholders such as `<ARNO_WORKSPACE>` and `<DREAMINA_CLI>` when documenting paths or commands.

## Core Rules

- Ask for user confirmation at each decision gate listed below. Do not silently advance through generation, reruns, or final publishing decisions.
- Treat AI image/video output as candidate material, not final material. Final assets require QA and user approval.
- Prefer wordless visual storytelling. Use platform title/body/tags to explain what the image should not carry as text.
- Keep Arno character logic stable: high-intelligence, low-battery, cold-faced, stubborn, soft-hearted, not generic cuteness.
- Separate creative judgment from execution. The assistant can draft, structure, generate, and first-pass QA; the user decides taste, brand fit, final asset selection, and publishing.
- Before using Dreamina/Jimeng CLI, check live credit/account state, estimate planned spend, disclose uncertainty, and wait for explicit user approval.

## User Confirmation Gates

Pause and confirm with the user before:

1. Locking the content column and chosen idea.
2. Moving from synopsis to final storyboard.
3. Moving from storyboard to image/video generation.
4. Running any Dreamina/Jimeng command that spends credits.
5. Running reruns or increasing generated image count.
6. Marking any output as final selected.
7. Preparing a public/shareable package or publishing copy.

Use this format before generation:

```md
Generation confirmation

- Current credits:
- Planned generation:
- Estimated cost:
- Rerun reserve:
- Output location:
- Uncertainty:
- Start now?
```

If the tool cannot provide exact cost before generation, say that clearly and give the best estimate based on the model, resolution, duration, and count.

## Workflow

For the full single-content workflow, read `references/workflow.md`.

For user/assistant responsibility splits, QA criteria, physical-world checks, and rerun rules, read `references/checklists.md`.

Use this quick sequence unless the user asks for a narrower step:

1. Gather the user's input idea or generate candidate ideas from a stated theme.
2. Classify the idea into a column and ask the user to confirm.
3. Draft a short synopsis with audience feeling, Arno logic, visual hook, and format.
4. Check whether the idea is worth producing; revise or discard weak ideas.
5. Write a static 4-panel or 6-panel storyboard.
6. Confirm spatial relationships and action logic in text before generation.
7. Write generation prompts with character, style, object, negative, and physical constraints.
8. Check credits, estimate cost, and ask for generation approval.
9. Generate candidate assets only after approval.
10. QA generated assets, including character consistency, object correctness, physical plausibility, continuity, safety, and platform readability.
11. Recommend reruns or manual edits, and ask before spending more credits.
12. Prepare final selected asset list, platform title/body/tags, and status notes.

## Content Columns

Use the smallest useful set of columns. Do not create new columns unless the user asks.

| Column | User feeling | Use when |
| --- | --- | --- |
| Earth life glitch log | "That is me" | A common daily failure can be made into Arno misreading Earth systems |
| Low-battery human field guide | "I wish I could do that" | Arno honestly refuses, exits, or powers down under a real pressure source |
| One child and two dogs charging system | "I feel held" | Dafu and Biaji actively charge or accompany Arno |
| Arno planet supply station | "I can save/use this" | The output is a wallpaper, avatar, sticker, calendar, or status card |
| Cute useless failure | "So dumb, so cute" | The piece is light, low-stakes character comedy and should not dominate the account |

"Earth misreading" is a storytelling method, not a standalone column.

## Dreamina/Jimeng Safety

When generation is requested:

- Re-check the live CLI help if model names, durations, resolution limits, or pricing may have changed.
- Check login/credit state before spending.
- Never expose account credentials or tokens in the conversation, skill files, commits, README, prompts, or issue text.
- Store local generation logs in the user's workspace only when needed; do not include them in public skill repos.
- Treat reruns as a new spend decision requiring confirmation.

## Output Package

For each content item, aim to produce:

- Column and user-feeling decision.
- Synopsis and production-worthiness judgment.
- Static storyboard.
- Spatial/action logic notes.
- Prompt plan.
- Generation confirmation record.
- QA notes and rerun recommendation.
- Final selected asset list.
- Platform title, body copy, and tags.
- Status: candidate, needs rerun, final selected, published, or discarded.

