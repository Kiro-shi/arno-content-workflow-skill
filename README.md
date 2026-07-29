# Arno Content Skills

This repository contains two privacy-safe Codex skills with an explicit creative-to-image-production boundary.

## Skills

### `arno-content-development`

Develops a rough topic into one approved production basis:

- story content → confirmed media set → approved static comic storyboard, approved animation/video timeline script, or both adaptations under one shared story core
- wallpaper or other non-story single image → approved single-image production brief

It stops before media production and never spends generation credits. The bundled production skill handles static image outputs; an approved animation/video timeline remains a valid creative endpoint but requires a separate motion-production workflow.

Static and motion versions may coexist under one content ID. They share the canonical synopsis and constraints, use different script language, and are approved independently.

### `arno-image-production`

Accepts an explicitly approved static comic storyboard, an approved static section inside a dual-media master, or a single-image brief, then handles:

- production-project setup
- character and scene reference locking
- prompt planning
- Dreamina/Jimeng generation confirmation
- generated-image QA
- rerun decisions
- user-approved final-file archiving

It does not silently rewrite the upstream creative basis.

## Install

Install both skill paths from this repository:

```text
$skill-installer install https://github.com/Kiro-shi/arno-content-workflow-skill --path arno-content-development
$skill-installer install https://github.com/Kiro-shi/arno-content-workflow-skill --path arno-image-production
```

## Example use

```text
Use $arno-content-development to turn “八月低电量锁屏” into an approved single-image production brief.
```

After approval:

```text
Use $arno-image-production to produce image candidates from the approved ARNO brief.
```

## Privacy

This repository excludes credentials, tokens, account state, credit logs, raw generation responses, private local paths, unreleased image assets, local project files, and generated media.

Image generation and every rerun require explicit user confirmation before spending credits.
