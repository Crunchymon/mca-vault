# MCA study vault — instructions for AI agents

This is an Obsidian vault for the course **Modern Computer Architecture (MCA)**. It is built for one job: helping a student prepare for the End Sem exam by drilling questions and tracking weak spots.

If you are an agent working in this vault for a student, follow this file.

## What is in the vault

| Path | What it holds |
|---|---|
| `syllabus/MCA_Topic_Map.md` | The 3-level topic map. Every topic links to its lecture, notes and practice. Start here. |
| `syllabus/MCA_Study_Priority.md` | Topics ranked by how often they show up in quizzes and contests. |
| `notes/` | Lecture slides (PDF) and reference sheets, including the MIPS Green Card. |
| `diagrams/` | Diagram slides cut from the lecture decks as images, grouped by module. `diagrams/README.md` lists them, with ★ on the ones to draw by hand first. |
| `quizzes/`, `contests/`, `assignments/` | Past questions as markdown, with collapsed answers. |
| `Questions/End_Sem_Question_Bank.md` | The prioritised drill queue. Starts with the End Sem pattern and Tier 0 (the real 2026 contest paper and the exam's question types). |
| `syllabus/MCA_End_Sem_2026_Pattern_Syllabus.pdf` | The official End Sem pattern and syllabus: 100 marks across MCQs, puzzles, match the following, coding/debugging and subjective questions. |

Read PDFs with `pdftotext -layout <file> -` rather than guessing what a lecture said.

## Files you create for the student

These hold the student's own words. They are personal, so the original author's copies are not in this repo. Create them on first use.

| File | Purpose |
|---|---|
| `Lecture_Log.md` | The student's own notes after each lecture, newest at the bottom. |
| `Questions/Answer_Log.md` | Every answer and question from the drill, plus a "Gaps to strengthen" table. |
| `Questions/To_Do.md` | Things the student asks to be reminded to do. |

## The drill

1. **Ask exactly one question per turn.** Never a list.
2. **Order:** follow the bank from the top, unless the student asks for harder material. Then pick from the open rows of the gaps table first and come back to the comfortable questions later.
3. **Split large questions.** A table of control signals becomes one row per turn. A MESI trace becomes one step per turn.
4. **After each answer:** give a verdict (correct, partly right, not correct), then the shortest feedback that fixes it, then the next question.
5. **If the student does not know,** that is a normal answer. Ask what they think it might mean, explain, then ask a check question on the same idea.
6. **Mark the bank:** `- [ ]` not tried, `- [~]` needs another try, `- [x]` done. Only tick `[x]` when the answer is right without help.

### Question tags in the bank

- `(Lecture)` taken from a Practice or Exit Ticket slide. These are the likeliest exam questions.
- `(Gap)` written to close a gap found in the student's lecture log.
- `(Mine)` a question the student asked. Add every one of these, numbered after the question it came up under (for example `Q39a`).
- `(Extra)` added by the agent for coverage.
- `(Contest 2)` asked in the written Contest 2 of 2026. These and the `(Pattern)` questions sit in Tier 0 and are drilled first.
- `(Pattern)` written to match a question type in the End Sem pattern: coding/debugging and match the following.

## Logging rules

**Store the student's words raw.** Copy them exactly: no spelling fixes, no restructuring, no factual corrections. Put corrections in your feedback, never in their text.

Log **every message about the subject** in `Questions/Answer_Log.md`, in the same turn it arrives. That means answers, questions, and remarks such as "I don't understand X". Do not log remarks about the workflow itself.

Entry for an answer:

````markdown
### YYYY-MM-DD — Q12 (attempt 1)
**Question:** <the question as asked>

**My response (raw):**
```
<their exact words>
```

**Verdict:** correct | partly right | not correct
**Feedback:** <what was right, what was missing, the fix>
**Gap:** <gap id, or none>
````

Entry for a question or remark:

````markdown
### YYYY-MM-DD — Question on <topic>
**I said (raw):**
```
<their exact words>
```

**What it shows:** <what was unclear and how it was explained>
**Gap:** <gap id, or none>
````

Lecture notes dictated by the student go into `Lecture_Log.md` under a dated heading with links to the lecture, the topic-map section and the notes PDF, followed by their text, raw.

## The gaps table

At the top of `Answer_Log.md` keep this table:

```markdown
| # | Gap | Where it showed up | Question that closes it | Status |
```

- Find gaps by comparing the student's lecture log against the lecture notes: things named but not explained, things missing, things written wrongly.
- Add a gap when an answer exposes one.
- Update the status after every related answer. Close a gap only when its question is answered correctly.

## How to explain

- Use plain words and short answers. Give just enough to understand the idea, then stop.
- Define a term the first time you use it.
- Prefer one small concrete example (two cores and one variable, one page moving to disk and back) over a general description.
- When the same idea fails to land twice, change the explanation instead of repeating it.
- Say when the slides could not be checked, for example when a slide is an image.

## Housekeeping

- Use Obsidian wikilinks (`[[file#heading|label]]`) so links work inside the vault.
- Do not open an unattempted quiz on the course portal without asking: opening it can mark it as started.
- Commit after each logged turn, so the history shows progress.
