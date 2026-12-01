# Bugathon

A hiring test where candidates debug a working replica of a food delivery app ("Biteful", a fictional company), query its database, read and write code, and make product calls.

**Demo build:** the answer keys are public at `/answers`.

## Pages

| Path | What it is |
| --- | --- |
| `/` | Home page listing the tests |
| `/sde` | SDE test (interns and full-time): 8 questions, 100 marks, 120 minutes |
| `/developer` | Developer test: 8 questions, 100 marks, 110 minutes |
| `/set-a` | Bugathon Set A: 20 questions, 150 marks, 120 minutes |
| `/set-b` | Bugathon Set B: 20 questions, 150 marks, 120 minutes |
| `/answers` | Organizer dashboard: every question with answers on click, plus marking of candidates' answer files |

## How it works

- Plain static HTML. No build step, no server, no database.
- Answers save in the candidate's browser. On submit, candidates download a `.json` answer file and send it to the organizer.
- The organizer loads those files at `/answers` to mark them. Marking is saved in the organizer's browser.
- SQL questions run in the browser with sql.js from cdnjs. Fonts load from Google Fonts.

## Deploy

Import this repository in Vercel. Framework preset: **Other**. No build command. Output directory: the repository root.

## Limits

This is a demo. There is no login, the timer and section locks live in the browser, and the answer keys are public. Before real hiring, move the answers and marking behind a login.
