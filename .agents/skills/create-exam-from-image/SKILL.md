---
name: create-exam-from-image
description: Use when converting exam images, photos, screenshots, or scanned questions into Exam Integrity exam import JSON.
---

# Create Exam from Image

Convert the supplied images into an Exam Integrity import JSON document. Preserve the exam; do not invent content or answers.

## Workflow

1. Ask for the exam images, title, and optional duration in seconds if not already supplied. The images and title are required; default to 1800 seconds when duration is omitted. Ask again if a supplied duration is not a positive integer.
2. Read all supplied images, including any answer key. Confirm their order when unclear. Transcribe every question and option in order, preserving language, math, and relevant shared instructions. Keep a question spanning images together.
3. Ask the user about unreadable or missing content, ambiguous question types, and missing or uncertain answers. Do not solve questions or infer answer keys. If the user explicitly accepts unanswered questions, use `null` for their `correctAnswer` and warn that MCQs without an answer cannot be scored correctly.
4. Include the supplied title and the supplied or default duration. Use supplied tags and points. Ask for clarification when values conflict. Omit unspecified tags and points so the import defaults below apply; do not treat defaults as facts from the images.
5. Preserve necessary diagrams by cropping the supplied images and encoding the actual image bytes as a `data:image/<type>;base64,...` URI in `imageData`. For option-specific images, append the actual data URI to the corresponding option text, separated by a space. Do not fabricate image data; if a diagram cannot be extracted or represented faithfully, ask for a suitable image before claiming the exam is complete.
6. Validate JSON syntax and compare every question, option, answer, and diagram with the source. Write the JSON as a `.json` file in the current user's home directory, using a safe filename based on the title. Choose an unused filename; never overwrite an existing file. Return only the absolute path to the saved file. Surface unresolved omissions before the final path, not inside the JSON.

Do not upload images or exam content to an external service. Do not import or publish the exam unless the user explicitly requests it: import creates an ACTIVE exam and links questions to the question bank.

## Import contract

The source of truth is `services/exam-integrity-app/exam-integrity-backend/src/main/java/com/hoatv/exam/integrity/dtos/ExamImportPayload.java` and `services/exam-integrity-app/exam-integrity-backend/src/main/java/com/hoatv/exam/integrity/services/ExamService.java`. Check them for changes before generating JSON.

| Field | Rules |
|---|---|
| `title` | Required nonblank string. The backend defaults a missing title to `Imported Exam`, but this skill asks for a title. |
| `durationSeconds` | Positive integer in seconds. This skill defaults to 1800; the backend independently defaults missing or nonpositive values to 3600. |
| `tags` | Array of strings. Missing defaults to `[]`. |
| `questions` | Nonempty array in exam order; backend assigns question numbers. |
| `content` | Nonblank string for each question. |
| `type` | `MCQ`, `ESSAY_SHORT`, or `ESSAY_LONG`; missing defaults to `MCQ`. |
| `points` | Positive number. Defaults: MCQ 0.5, ESSAY_SHORT 1.0, ESSAY_LONG 2.0. |
| `options` | Ordered array of strings for MCQ. Essay options are discarded on import. |
| `correctAnswer` | String or `null`. For MCQ, use the displayed option's positional label (`A`, `B`, etc.), not option text: student answers are scored against this label. |
| `imageData` | Optional question image as a real image data URI. |

Use only these import fields. The import format has no rubric field or question-level truncation flag. Do not represent an incomplete question as complete. MCQ scoring flags comma-separated multiple answers rather than scoring them; ask the user how to handle multi-answer questions instead of silently converting them.

## Example

For a verified answer key marking B:

```json
{
  "title": "Math Quiz",
  "durationSeconds": 1800,
  "tags": ["math"],
  "questions": [
    {
      "content": "2 + 2 = ?",
      "type": "MCQ",
      "options": ["3", "4", "5", "6"],
      "correctAnswer": "B"
    }
  ]
}
```
