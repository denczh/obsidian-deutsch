---
type: reference
updated: 2026-12-15
---

# From a class to the vault

> `{TARGET}` = German · `{KNOWN}` = Spanish · `{LEARNER}` = Pedro → [[Configuration]]

**This is the whole system now.** One class a week with a private teacher on Preply,
a canvas page per class, and a pass through it afterwards that turns what came up into
notes. There are no phases, no gates and no generated prompts. There is one command,
`/de`: it fetches the canvas page, checks it has not been filed already and then hands
over to this note. It holds no rules of its own — **this note is the specification.**

## Why a teacher

The teacher chooses what to teach, in what order, and corrects out loud. The vault
does what it is good at: a record of every word, searchable, with the gender attached
and **one note per sense of one word**, filed by its difficulty, with a real sentence
under it.

## The material

A **canvas** in Preply, one page per class, written by the teacher during the lesson.
Claude can read it directly in the built-in browser: Pedro pastes the URL and the
session is already signed in. If that fails, Pedro pastes the text.

The canvas is a teaching surface, not a document. Expect it to be messy: tables with
two columns, half-finished sentences, Pedro's own attempts with the teacher's
corrections over them, and asides in Spanish. **All of that is signal.** Read the whole
page before extracting anything.

## What to extract, and what to leave

**Extract:**

- **Vocabulary** — every German word or fixed expression the page introduces, including
  the ones inside example sentences and grammar tables. A separable verb in a table of
  prefixes is a word that was taught.
- **Grammar** — the rules the class was about, as notes in `30 - Grammatik/<cefr>/`.
  One note per rule, with the explanation in `{KNOWN}` and two examples, one of them
  from the class.

**Leave:**

- The exercises themselves, and the teacher's scaffolding ("this table is for
  reference, we will not cover it all today").
- Anything that is a task rather than a fact.

**Flag, do not file silently:** a canvas that lists forty verbs in a reference table is
not a class that taught forty verbs. Say how many look like material actually worked
through and how many look like a lookup list, and ask which to file. Filing the lot
makes the vault grow with words nobody met.

## The rules that did not change

These are not negotiable:

- **One note, one sense** → [[Bedeutungen]]. Check whether `term` already exists before
  creating anything. A second sense means two notes, `Term (1)` and `Term (2)`.
- **`pos` is one of nine tokens** and belongs to the sense, never inferred later.
- **`cefr` is the difficulty of the word**, one of twelve tokens, and it decides the
  folder → [[Niveaus]]. Claude assigns it; it is an approximate judgement and nothing
  critical filters on it.
- **`article` and `inflection`** per the conventions in [[Bedeutungen]]. Verbs with
  their auxiliary, separables split: `steht auf, stand auf, ist aufgestanden`.
- **`example` is a real sentence**, taken from the class page when there is one. A note
  without a sentence is a note made in a hurry → [[Ohne Beispiel.base|Ohne Beispiel]].
- **Never invent** a word, a gender, an inflected form or a rule. When unsure, say so
  and leave the field empty rather than guessing. An invented gender gets learned.

## The one new field

`unterricht: YYYY-MM-DD` — the date of the class the word came from. Notes from before
2026-12-05 do not have it, and that is correct.

New notes use `source: unterricht`. Older notes keep the value they were filed with;
it is provenance, not a live token.

## The class note

One per class, `10 - Unterricht/YYYY-MM-DD.md`, from `V - Unterricht`:

- the canvas URL,
- **the text of the page, verbatim**, under its heading. It is the provenance: if a
  note looks wrong later, the original is there.
- the list of what was created, with links,
- and **what Pedro got wrong in class**. The canvas usually shows it — his sentence, the teacher's correction over
  it. That is the error log, in prose, and it is worth more than any field.

## What Claude does not do

- **No drilling.** The teacher does that live.
- **No prompts and no phases.** Pedro types `/de`, optionally with the canvas URL, or
  says "here is this week's class". The skill behind `/de` only finds the page and
  follows this note; if the two ever disagree, this note wins.
- **No deciding what the next class covers.** That is the teacher's job now, and it is
  the main reason this is simpler.
