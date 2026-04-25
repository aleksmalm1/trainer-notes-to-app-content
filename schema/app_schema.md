# Target App Schema

The app stores training content as structured programs.

## Program fields

- `id`
- `name`
- `description`
- `difficulty`
- `durationWeeks`
- `sessionMinutes`
- `imagePath`
- `bulletPoints`
- `sessions`

## Session fields

- `id`
- `orderIndex`
- `title`
- `goal`
- `description`
- `equipment`
- `skillFocus`
- `estimatedMinutes`
- `imagePath`
- `exercises`

## Exercise fields

- `id`
- `name`
- `description`
- `orderIndex`
- `videoUrl`
- `durationSeconds`
- `thumbnailUrl`
- `equipment`
- `skillFocus`
- `guideSteps`

## Review layer

The AI output also includes a separate review object:

- `assumptionsMade`
- `questionsForTrainer`
- `missingFields`
- `fieldsNeedingReview`
- `sourceTrace`
- `deliberatelyLeftOut`

The review layer is separate because the app content draft should stay clean, while uncertainty and follow-up questions should remain visible before publishing.
