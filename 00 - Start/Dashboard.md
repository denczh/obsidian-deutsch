---
type: dashboard
updated: 2026-12-05
---

# Dashboard

> `{TARGET}` = German · `{KNOWN}` = Spanish · `{LEARNER}` = Pedro → [[Configuration]]

**One class a week with a private teacher, and this vault keeps the vocabulary.**
How a class becomes notes: **[[Unterricht]]**. That note is the whole system; Claude
reads it and does the work.

## Views

| View | For what |
|---|---|
| [[Nach Unterricht.base\|Nach Unterricht]] | What each class brought in, newest first. |
| [[Nach Niveau.base\|Nach Niveau]] | Everything grouped by CEFR difficulty of the word. |
| [[Nach Thema.base\|Nach Thema]] | Replaces a per-theme folder completely. |
| [[Ohne Beispiel.base\|Ohne Beispiel]] | Notes made in a hurry and never finished. |

## Reference

- [[Unterricht]] — **how a class turns into notes.** Start here.
- [[Configuration]] — the language pair and what a fork changes
- [[Niveaus]] — the twelve CEFR tokens and who assigns them
- [[Bedeutungen]] — **one note, one sense**, the `pos` tokens, article and inflection
- [[Themenliste]] — the themes, as tokens
- [[Lernprofil]] — the level, and what keeps coming out wrong

## Structure

- `10 - Unterricht/` one note per class: the canvas text, the errors, what was created
- `20 - Wortschatz/<cefr>/` one note per word, folder = CEFR difficulty
- `30 - Grammatik/<cefr>/` one note per rule, short label as title
- `40 - Ansichten/` the views (Bases)
- `50 - Ressourcen/` everything that is not atomic
- `90 - Vorlagen/` four templates: class, vocabulary, verbs, grammar

**The one rule:** every note has exactly one home. Type decides the folder, `cefr` is a
subfolder of type, and theme and class date are fields — never folders.

## What this replaced

A five-phase cycle with its own commands, generated prompts and voice drills on the
phone, retired on 2026-12-05 → [[Unterricht]]. It produced the 73 notes that are here
and taught the conventions they follow. What it could not produce was a teacher.
