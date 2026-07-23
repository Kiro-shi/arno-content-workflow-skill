# Arno Content Workflow Skill

This repository contains a privacy-safe Codex skill for producing Arno-style character IP content packages.

It helps an agent move from a rough idea to:

- column fit and user-feeling judgment
- short synopsis
- wordless 4-panel or 6-panel storyboard
- spatial/action logic check
- prompt plan
- Dreamina/Jimeng generation confirmation gate
- generated image QA
- rerun/edit recommendation
- platform title, body copy, and tags

## Install

Use the skill installer with this repository and the skill path:

```bash
$skill-installer install https://github.com/Kiro-shi/arno-content-workflow-skill --path arno-content-workflow
```

## Use

Example prompt:

```text
Use $arno-content-workflow to turn this idea into a 6-panel wordless image post: my phone charged all night but stayed at 3% because the plug was never in the wall.
```

## Privacy

This repo intentionally excludes:

- API keys, tokens, cookies, and account credentials
- Dreamina/Jimeng account state or credit logs
- raw generation JSON
- private local paths
- unreleased image assets
- local project files and generated media

The skill requires confirmation before spending generation credits or running reruns.

