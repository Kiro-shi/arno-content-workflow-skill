# Arno Workflow Checklists

Use this reference for responsibility splits, confirmation gates, QA, and rerun decisions.

## Responsibility Split

| Step | User inputs | Assistant produces | User decides | Assistant decides |
| --- | --- | --- | --- | --- |
| Idea | Theme, scene, emotion, examples | Candidate ideas | Which direction feels right | Whether ideas match known columns |
| Synopsis | Feedback on resonance | Column, user feeling, visual hook | Whether it is worth continuing | Whether it is too abstract or weak |
| Storyboard | Taste and rhythm feedback | 4/6-panel storyboard | Whether joke/emotion lands | Whether sequence is complete |
| Spatial logic | Real-world corrections if needed | Text relation map | Whether layout matches intent | Whether props/action are under-specified |
| Prompts | Hard preferences | Prompt pack | Whether to proceed to generation | Whether prompt constraints are complete |
| Generation | Approval to spend credits | Credit check, cost estimate, generation plan | Whether to spend | Whether exact cost is known or estimated |
| QA/rerun | Final taste and brand judgment | QA notes and rerun plan | Final selection and rerun approval | First-pass failure classification |
| Publishing | Account tone preferences | Title, body, tags, status notes | Whether to publish | Whether copy matches the image |

## User Confirmation Gates

Ask user confirmation when:

- Choosing one idea from several candidates.
- Locking the column if the column affects tone or format.
- Moving to formal storyboard.
- Moving from storyboard to generation.
- Spending credits.
- Spending more credits on reruns.
- Marking an output as final.
- Preparing a shareable/public package.

## Generated Image QA

Check in this order:

1. Character consistency:
   - Arno's face, body, clothing, shoes, and low-battery expression.
   - Dafu and Biaji's fixed identifiers when present.

2. Key prop correctness:
   - Phone, charger, outlet, soap dispenser, shoes, bag, clock, UI, battery bar, or other core object.

3. Physical-world plausibility:
   - Cables have valid start/end points.
   - Phone has one plausible charging port, not extra ports.
   - Plug pins align with outlet holes.
   - Liquids, bubbles, or objects obey gravity.
   - Hands can physically hold the object.
   - Doors, handles, tables, beds, and machines have plausible structure.
   - Nothing floats unless intended.
   - Contact, collision, and balance make sense.

4. Spatial causality:
   - The reveal explains the prior event.
   - Object positions support the joke.
   - A delayed soap drop can actually reach the shoe.
   - A cable path can actually lead to the unplugged charger.

5. Cross-panel continuity:
   - Character outfit remains stable.
   - Object locations only change when the story explains it.
   - Time-of-day changes are intentional.
   - The same phone, cable, room, machine, or door remains recognizable.

6. Wordless readability:
   - Without title, the viewer understands at least the main action.
   - With title, the viewer immediately gets the joke/emotion.
   - One visual hook is memorable.

7. Emotion and character tone:
   - Arno is cold-faced and stubborn, not generic cute.
   - Warmth comes from action and relationship, not text.
   - Low-battery scenes do not become lazy irresponsibility unless that is explicitly the point.

8. Platform and safety:
   - No logo, watermark, text garbage, accidental brand names, unsafe behavior, adultization, gore, horror, or offensive implication.
   - No private data or account information appears in the image.

## Rerun vs Edit Decision

Recommend rerun when:

- Character identity is wrong.
- Core prop is structurally wrong.
- Physical logic breaks the story.
- Panel continuity fails.
- The visual hook is missing.

Recommend prompt revision plus rerun when:

- The same failure repeats.
- The physical relation was under-specified.
- The model keeps adding text, extra cables, logos, or impossible hands.

Recommend local/manual edit when:

- The image is strong and the issue is small.
- Cropping, minor cleanup, small artifact removal, or simple retouching can fix it.

Recommend discard when:

- The image is attractive but tells the wrong story.
- It only works after heavy explanation.
- It damages Arno's character tone.

## Dreamina/Jimeng Credit Gate

Before spending:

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

Never say an estimated cost is exact unless the tool or official account interface provides exact pricing for that operation.

## Privacy Checklist

Before committing or sharing a skill repo:

- No API keys, tokens, cookies, headers, or account IDs.
- No raw local generation responses.
- No current credit balance screenshots or logs.
- No private unreleased image assets unless explicitly approved.
- No local absolute paths except generic placeholders.
- No personal names, client names, payment amounts, or account details unless explicitly intended for the public artifact.
- No `.DS_Store`, cache, temp, generated media, or editor metadata.

