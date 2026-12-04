# PICS test practice

Live at https://ibdotboss.github.io/pics-quiz/

A study app for the MOD002647 Professional Issues, Computing and Society in-class test. The 2026-27 test has 25 questions in 50 minutes, 4 marks each. Questions 1 to 15 have one answer. Questions 16 to 25 have several correct answers and score 4 if every answer is right, 2 if only right answers are ticked but some are missed, and 0 if any wrong answer is ticked. The app marks every paper this way. The 2024-25 paper had 40 questions at 2 and 3 marks, all or nothing.

GitHub Pages serves `docs/index.html`. It is one self-contained file that works offline, and `index.html` is the same file for opening locally. Marks are kept in the browser's localStorage.

## What it does

The papers are listed in the order to work through them. Each question paper has a Study button and a Test button. Study shows every question on one page with the right answers already marked. Test asks you the same questions.

| Paper | What you get |
|---|---|
| Revision notes | A cheat sheet and one sheet of notes per week. |
| 2024-25 past paper | The real 40 questions in order, keyed against the slides. The module provided this paper as support material. The test is timed at 50 minutes. |
| Core set | 90 questions, chosen from what the lecturer and tutor said to revise and what the 2024-25 paper asked, main topics first. The ids are in `bank/core.txt`. |
| Practice by week | You pick the weeks and sources, then study or test. Each test answer is marked at once, with the explanation and the slide it came from. |
| Questions to redo | Every question you have got wrong, until you get it right. |
| Mock test | 25 questions in this year's format, 15 one-answer then 10 choose-all, 50 minutes, marked at the end. Data Protection, the Computer Misuse Act, Freedom of Information and System Failures carry most of it, as the lecturer said. 4 of the 10 choose-all questions have every option correct, the same share as the 2024-25 paper. Questions you have seen least come first. |

## How answers are decided

The lecture slides decide every answer. Where a slide is unclear or disagrees with current law, the question carries a note. A choose-all question scores full marks only when every box is right.

Subagents drafted the lecture and seminar questions one week at a time. Every answer key was then read against the slide text. Questions about module admin, such as the report word count, were removed, and stems were reworded to ask for the fact directly. Questions from the set readings were drafted the same way, and their keys were not re-checked one by one.

## Design

`design.md` holds the visual system. The quiz looks like the exam paper. You answer with a pen X in a square box, and the paper comes back marked, with a green tick for each right answer and red for each wrong or missed one.

## Building

```bash
python build.py
```

The build reads `bank/*.json` and `notes/*.md`, and runs the notes through pandoc. It checks every question for valid answer indices, the right shape for its type, and duplicate ids or options. It writes nothing if any question fails. Otherwise it writes `docs/index.html` and a local copy at `index.html`, both from `template.html`.

`bank/pastpaper.json` holds the past paper and its key. `fonts/fetch.py` downloads the two embedded typefaces, Archivo and Reenie Beanie, both under the SIL Open Font License.
