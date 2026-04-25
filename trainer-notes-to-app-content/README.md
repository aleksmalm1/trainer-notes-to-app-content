# Trainer Notes to App-Ready Content

A small AI workflow that converts rough dog agility trainer notes into structured app-ready content for a mobile training app.

## Problem

I am building a dog agility training app where the value comes from real trainer-made programs. The trainer may naturally describe a program as a rough text dump, voice-message style explanation, or simple note. My app, however, needs structured content with required fields like program details, sessions, exercises, equipment, skill focus, and guide steps.

Manually converting rough trainer notes into this structure is slow and repetitive. The risk is also that missing fields or unclear assumptions get hidden inside the content.

## Solution

I created a prompt-based AI workflow that takes rough, free-form trainer notes and converts them into a structured app-ready draft.

The workflow does **not** create the training program from scratch. The trainer remains the expert. AI only helps structure, clean, and organize the trainer's input into the required app format.

The output includes two parts:

1. `programDraft` — a structured draft that follows the app content model.
2. `review` — assumptions, missing fields, source trace, and questions that need trainer or developer review before publishing.

## Quick demo

Start with `DEMO.md`.

The repo includes two test examples:

| Input | Full output | Review-only output |
|---|---|---|
| `examples/raw_trainer_note.md` | `examples/example_output.json` | `examples/review_output.json` |
| `examples/raw_trainer_note_2.md` | `examples/example_output_2.json` | `examples/review_output_2.json` |

## How to test the workflow

1. Open `prompts/converter_prompt.md`.
2. Replace `[PASTE TRAINER NOTES HERE]` with one of the raw trainer notes in `examples/`.
3. Run the prompt in ChatGPT or another LLM.
4. Compare the result with the matching `example_output*.json`.
5. Check the `review` section to see assumptions, missing fields, questions, and source trace.

## Why AI helps

AI is useful here because it can:

- turn messy notes into a consistent structure
- rewrite rough wording into clearer app text
- generate clean IDs and ordered sessions
- organize exercises, equipment, and skill focus into arrays
- flag missing information
- create questions for trainer review
- show which parts of the raw note support the structured output

## Where AI does not help

AI does not replace the trainer. It should not:

- invent the training program
- add exercises that were not mentioned or clearly implied
- make final safety or progression decisions
- publish content automatically
- decide whether the program is suitable for a specific dog

## Important design choice

The trainer is not expected to fill the full app blueprint. That would only move boring formatting work from the developer to the trainer.

Instead, the trainer can write naturally. The workflow tries to fill fields that are clearly supported by the note, then marks uncertain or missing parts for review.

## Current limitations

- The output is a draft, not final publish-ready app content.
- Vague trainer notes can still produce generic output.
- The AI may lightly expand guide steps from short trainer notes, so trainer review is required.
- The workflow is not integrated into the app yet.
- Media fields such as `videoUrl`, `thumbnailUrl`, and `imagePath` stay `null` unless provided.

## Next improvements

- Test the workflow on more real trainer notes.
- Compare AI-generated drafts with trainer-edited final versions.
- Refine the prompt based on repeated mistakes.
- Make source trace more granular for individual guide steps.
- Only after the workflow proves useful, consider building a small form or app integration.

## Files

- `DEMO.md` — quick before/after overview of the workflow
- `trainer_note_guidelines.md` — optional lightweight guidance for trainer notes
- `schema/app_schema.md` — target content structure
- `prompts/converter_prompt.md` — reusable AI prompt
- `examples/raw_trainer_note.md` — first example input
- `examples/example_output.json` — first full example output
- `examples/review_output.json` — first review section separated for quick inspection
- `examples/raw_trainer_note_2.md` — second example input
- `examples/example_output_2.json` — second full example output
- `examples/review_output_2.json` — second review section separated for quick inspection
