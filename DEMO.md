# Demo: Rough Trainer Notes to App-Ready Drafts

This file shows the actual before/after workflow without needing to inspect every file first.

## What this workflow proves

The trainer can write naturally. The AI workflow converts the rough note into:

1. `programDraft` — structured app content draft
2. `review` — assumptions, missing fields, questions, and source trace

The workflow does not claim the content is final. It creates a structured draft and makes trainer review faster.

## Example 1

Input:

`examples/raw_trainer_note.md`

Output:

`examples/example_output.json`

Review-only output:

`examples/review_output.json`

Main conversion:

- rough beginner-foundations note
- becomes a 3-week beginner program draft
- review flags missing media, assumptions, and trainer questions

## Example 2

Input:

`examples/raw_trainer_note_2.md`

Output:

`examples/example_output_2.json`

Review-only output:

`examples/review_output_2.json`

Main conversion:

- rough start-line and low-jump note
- becomes a 2-session draft
- review flags uncertainty about whether it should be a 2-week program or a short training pack

## Why this matters

The trainer remains the expert. AI only structures rough notes, fills clear fields, and flags uncertainty.
