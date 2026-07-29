---
name: arno-content-development
description: Develop Arno character-IP content from a rough topic into an approved, production-ready creative master. Use when choosing or classifying Arno topics, developing a synopsis, checking whether an idea is worth making, writing or revising a static comic storyboard, writing an animation or video timeline script, adapting one story into both static and motion versions, defining spatial/action logic, or planning a wallpaper, avatar, sticker, calendar, status card, or other single-image asset. Confirm whether a story needs static, motion, or both versions before formal scripting. End at one or more independently approved medium-specific scripts or an approved single-image production brief; do not generate media or spend generation credits.
---

# Arno Content Development

Turn an idea into one approved production basis. Keep creative decisions upstream and stop before image production.

## Non-negotiable creative rules

- Preserve existing character biographies, stories, personality logic, relationships, and long-term story lines.
- Use `Q版（项目默认）` for Arno, Dafu, and Biaji unless the user explicitly requests `日常版` for this content item.
- Never infer 日常版 from format, polish, old files, or available references.
- Prefer concrete life slices and readable actions over abstract explanation.
- Give each item one main column based on its primary user feeling. Format is not a column.
- Keep unconfirmed ideas in `01_内容草稿/`; after selection, assign a stable `ARNO-xxx` ID and keep the editable master in `02_内容创作/`.

## Choose the output branch

Read `references/content-contract.md` before drafting the final handoff.

### Story branch

Use for comics, narrative image posts, and any idea whose meaning depends on sequential action.

First produce a shared synopsis and production-worthiness judgment. After the user approves the direction, explicitly confirm the story’s **media set** before formal scripting:

- **Static comic / multi-image post:** Use `assets/分镜脚本模板.md`. Write independently readable frozen moments. Each panel must describe what is visibly present in one still image, not an action that requires elapsed time to understand.
- **Animation / video / motion GIF:** Use `assets/动画时间线脚本模板.md`. Write a continuous timeline with initial state, motion, transition, end state, camera behavior, duration, and loop closure when relevant.
- **Both static and motion:** Use `assets/多媒介脚本模板.md`. Keep one content ID and one canonical story core, then write separate `静态漫画版` and `动画 / 视频版` sections with the corresponding medium-specific language.

A story may use one medium or both. Static and motion are adaptation branches, not competing story IDs. When both are selected:

- Keep the synopsis, Arno logic, visual hook, hard constraints, and continuity facts in one shared core.
- Do not duplicate the story into a second active content item.
- Approve each version independently. Approval of the static version does not approve the motion version, and vice versa.
- A change to the shared story core reopens both versions; a medium-specific change reopens only that version.

Do not infer the media set from polish, panel count, visual vividness, or the existence of prior image assets. If the user has not specified `static only`, `motion only`, or `both`, pause after synopsis approval and ask.

For static comics:

- Convert processes into a sequence of decisive still moments.
- Describe frozen pose, composition, expression, visible evidence, and prop relationships.
- For unusual cameras, hinged objects, openings, cavities, insertion, or containment, specify camera position and optical axis, visible object surfaces, opening direction, hinge plane, inside/outside body parts, contact points, and occlusion. Reject camera/object contradictions before approval.
- Distinguish image coordinates from world surfaces. A request such as “door in the middle of the frame” never authorizes moving a front-mounted door onto an object's horizontal top.
- Avoid relying on phrases such as “正在……然后……” when the intermediate motion cannot be seen in one frame.
- Make each panel legible without playback, sound, or imagined movement between frames.

For motion:

- Describe what changes over time, not only key poses.
- Specify action trajectory, timing or beat order, state transitions, camera continuity, and the final state.
- For loops, make the end state reconnect physically and visually to the opening state.

### Single-image branch

Use for wallpapers, avatars, stickers, calendars, status cards, and other assets that do not require sequential panels.

Produce:

1. Selected topic and main column.
2. Intended use and primary user feeling.
3. Visual concept and production-worthiness judgment.
4. Composition, safe area, character, text, ratio, and variant requirements.
5. An approved creative master named `ARNO-xxx_<标题>_单图制作简报.md`.

Treat the single-image brief as the one-frame equivalent of a storyboard. Do not bypass creative development merely because the output has one image.

## Workflow

1. Start from the user's topic, scene, emotion, or utility need. Ask only for missing high-value input.
2. Offer or refine candidate directions and classify each into one of the five existing columns.
3. Pause for the user to choose the idea and confirm the main column.
4. Assign the next stable `ARNO-xxx` ID when the idea enters `02_内容创作/`.
5. Draft a synopsis for a story or a visual concept for a single image.
6. Check resonance, Arno logic, visual hook, readability, and production value. Revise once or recommend discarding when weak.
7. For the story branch, confirm the media set: `仅静态漫画`, `仅动画 / 视频 / 动态 GIF`, or `静态 + 动态双版本`. Pause if unresolved.
8. Pause before expanding the approved direction into the corresponding formal script or single-image brief.
9. Complete every required field in the relevant template.
10. Check that the handoff is self-contained, physically coherent from the stated camera, and that unresolved creative choices are explicit.
11. Ask the user to approve the document as the production basis.
12. Stop. Do not create `03_内容产出/`, write generation prompts, inspect credits, or generate media.

## Confirmation gates

Pause for the user before:

1. Locking the chosen topic and main column.
2. Locking the story’s media set: static only, motion only, or both.
3. Moving from synopsis or visual concept into the formal deliverable.
4. Marking the static storyboard, motion timeline script, or single-image brief as approved for production.

Record the approval status inside the creative master. Approval must be explicit; lack of objection is not approval.

## Handoff boundary

The only valid downstream handoffs are:

- `已确认的静态漫画分镜脚本`
- `已确认的动画 / 视频时间线脚本`
- `双版本创作母稿中已单独确认的静态版和 / 或动态版`
- `已确认的单图制作简报`

Every handoff must include content ID, title, column, intended feeling or purpose, output type, character version, characters, visual hook, platform/ratio, hard constraints, source path, and approval status.

Do not send a motion timeline directly into the image-production workflow as if it were a set of comic panels. If motion production later needs keyframes, make that a separate confirmed conversion from timeline beats into static production frames.

If the production process later exposes a creative flaw, revise the master here, obtain approval again, and issue a new production snapshot. Do not let the image-production workflow silently rewrite the core idea.
