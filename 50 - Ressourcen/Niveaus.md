---
type: reference
updated: 2026-12-15
---

# Levels: the difficulty of words

> `{TARGET}` = German · `{KNOWN}` = Spanish → [[Configuration]]

The **`cefr`** field classifies **the difficulty of the word** on the international
scale, and decides which folder it lives in:

```
20 - Wortschatz/A11/   30 - Grammatik/A11/
```

It does not measure where the learner is. It measures how advanced the vocabulary
is. `sein` is `A11` after three years of study; `aufbewahren` is `B11` even if it
was learned on day one.

**It applies to a sense, not to a word.** One note is one meaning
([[Bedeutungen]]), so a word with a common sense and an advanced one has two notes
in two different folders: `Decke` meaning *ceiling* at `A12`, `Decke` meaning
*blanket* at `A21`. That is correct and it is the point — the everyday meaning is
not made harder by the existence of a rarer one.

## Two fields, two jobs

| Field | What it means | Where it lives |
|---|---|---|
| **`cefr`** | difficulty of the word | **decides the folder** |
| **`unterricht`** | date of the class it came from | a field, **never a folder** |

CEFR works for this because it is a **closed set of twelve**, it is stable, and it
describes the word rather than the student. "Is this A21 or A22?" has an answer,
because it is a question about `{TARGET}` and not about a person.

## The twelve tokens

`A11 A12 A21 A22 B11 B12 B21 B22 C11 C12 C21 C22`

One spelling, always. Never `A2.1`, never `a11`, never `A2`. The moment a folder
says `A21` and a note says `A2.1` is the moment
[[Nach Niveau.base|Nach Niveau]] splits in two without warning.

**Folders get created when a word lands in them**, not before.

## Who assigns the `cefr`

Claude does, when it creates the note from a class → [[Unterricht]]. And this has to
be said: **it is an approximate judgement.** There is no official word-by-word list,
so two reasonable people would disagree at the edges.

That is fine for what it is for — grouping, browsing, deciding what is early and
what is late — and not fine for anything that needs precision. **Nothing critical
filters on `cefr`.** If a word ever looks misclassified, drag it to another folder
and change the field; nothing breaks.

## What the vault does not measure

The vault records *what was taught, when, and how hard the word is*. It records
nothing about what stuck: the teacher measures that, out loud, in class. If a
definition of *I have improved* is wanted later, it needs a field that something
actually writes — invent the writer first, then the field.

## The learner's level

The `cefr` of a word says nothing about the learner. That is the CEFR pair in
[[Lernprofil]]: **production and comprehension.** It lives only there and enters no
vocabulary note.
