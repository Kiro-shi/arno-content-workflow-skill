---
name: arno-image-production
description: Produce Arno character-IP images and platform-ready publishing copy from an explicitly approved static storyboard, an approved static-comic section inside a dual-media creative master, or an approved single-image production brief. Use when taking a confirmed Arno production basis into project setup, reference locking, scene planning, prompt writing, Dreamina/Jimeng or other image generation, generated-image QA, rerun decisions, user selection, final local archiving, or post-image title, caption, and tag preparation. Supports comics and non-story assets such as wallpapers, avatars, stickers, calendars, and status cards. Do not use to originate or silently rewrite the topic, synopsis, storyboard, motion timeline, or visual concept.
---

# Arno Image Production

Turn one approved production basis into checked image candidates and user-approved final files.

## Entry gate

Read `references/production-contract.md` and verify the input before creating a production project.

Accept only:

- An approved storyboard script.
- An approved static-comic section inside a dual-media creative master.
- An approved single-image production brief.

If approval is missing, creative fields are materially unresolved, or the requested images contradict the basis, return the item to the content-development workflow. Do not repair the story or concept silently.

For a dual-media master, use only the approved static-comic section for image production. Preserve the complete master in the snapshot for context, record that motion remains a separate branch, and never interpret an unapproved motion timeline as image-production instructions.

## Non-negotiable production rules

- Preserve character canon and the approved production basis.
- Use `Q版（项目默认）` and the locked Q版 front-side-back three-view sheet for Arno, plus matching Q版 references for Dafu and Biaji when present.
- In every panel, upload the complete Q版 three-view sheet again as a strong subject reference. The previous panel controls continuity and the scene master controls the environment; neither replaces the character sheet.
- Use `日常版（用户指定）` only when the approved basis records the user's explicit request.
- Never mix Q版 and 日常版 references in one item unless the user explicitly requests a conversion test.
- Treat all generated images as candidates until QA and explicit user approval.
- Never spend generation credits, rerun, increase count, or mark a final without the corresponding user confirmation.
- Keep credentials, account tokens, cookies, raw generation responses, private account state, and credit balances out of public artifacts.

## Workflow

1. Validate the approved basis and identify its content ID, main column, type, character version, platform, ratio, and hard constraints.
2. Pause and ask whether to enter image production if that permission is not already explicit.
3. Resolve the approved column to its existing numbered folder, then create `03_内容产出/<编号栏目目录>/<ARNO-ID_标题>/`. Never create an unnumbered duplicate column folder.
4. Copy the approved creative master into the project as immutable `00_生产依据.md`. For a dual-media master, identify the approved static section and exclude the motion section from the current production scope. Keep `02_内容创作/` as the only editable master.
5. Create `01_参考素材/`, `02_提示词/`, `03_生成过程/`, and `04_最终成品/`.
6. Read `04_规则与模板/阿诺视觉生成准则.md`.
7. Lock the complete matching character-reference set. For a multi-panel comic or any continuity-sensitive image sequence, read `references/scene-chain-workflow.md` and classify each transition as same-view continuity, changed-view continuity, or independent.
8. For a one-location multi-panel story, default to scene-first sequential generation: lock a character-free scene master, generate Panel 1 from the scene master plus the complete character three-view sheet, then generate each later panel from the previous QA-passed panel plus that same three-view sheet as an independently declared strong subject reference. Keep the scene master in the reference set when the tool allows. Never let a previous panel substitute for the three-view sheet, and never generate dependent panels in parallel.
9. Read `references/spatial-topology-check.md`. Before writing prompts, complete its topology preflight for every unusual camera, hinged object, opening, cavity, insertion, containment, or foreground occlusion. Reject internally contradictory camera/object geometry before spending credits.
10. Write the prompt plan and record the exact reference role of every input, generation mode, required objects, continuity anchor, spatial topology, negative constraints, ratio, resolution, and count.
11. If a new scene master, view-specific scene reference, or materially different composition direction must be selected, show candidates and pause for user approval before main-image production.
12. Check live account/credit state, estimate planned spend, disclose uncertainty, and pause for generation approval.
13. Generate only after approval. Store first runs, reruns, web downloads, failures, and unapproved candidates in `03_生成过程/`.
14. Read `references/qa-and-rerun.md` and inspect every candidate. In a sequential chain, QA and select a valid continuity anchor before generating the next panel; never propagate a rejected candidate's wrong anatomy, topology, text, props, or camera.
15. Ask before every rerun or count increase.
16. Move or copy only explicitly approved files into `04_最终成品/`; do not subdivide final files by format.
17. Prepare platform copy only when the user separately asks for publishing preparation. Read `references/platform-copy.md`, draft titles, body, tags, image order, and cover guidance from the approved final sequence, then revise only the parts the user rejects instead of replacing accepted language.

## Confirmation gates

Pause for the user before:

1. Entering image production when not already approved.
2. Locking a newly created scene reference or materially different composition direction.
3. Running any command or web action that spends credits.
4. Rerunning or increasing candidate count.
5. Marking or copying any candidate as final.
6. Preparing a public/shareable package or publishing copy.

Use this record before generation:

```md
## 生图确认

- 当前积分：
- 角色版本：
- 参考图组合：
- 场景参考：
- 生成模式：
- 计划生成：
- 比例与分辨率：
- 预计消耗：
- 返工预留：
- 输出位置：
- 不确定性：
- 是否开始：
```

If exact cost is unavailable, label the amount as an estimate.

## Production boundary

The production snapshot records what was approved; it is not a new creative master.

When production reveals a creative problem:

1. Stop generation or reruns.
2. Explain the conflict.
3. Revise the source in `02_内容创作/` through the content-development workflow.
4. Obtain renewed user approval.
5. Refresh `00_生产依据.md` with a new snapshot note before continuing.

Do not overwrite the approved basis with undocumented production improvisation.
