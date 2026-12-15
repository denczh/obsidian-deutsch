---
type: reference
updated: 2026-12-15
target_language: German
known_language: Spanish
learner: Pedro
command_prefix: /de
---

# Configuration

**This vault is one instance of a reusable system.** All the instruction notes are
written in English and use placeholders, so the same specifications work for any
pair of languages. This note is the only place where the pair is resolved.

Everything the learner produces — vocabulary notes, grammar explanations,
translations, lesson records — stays in the two real languages. Only the
*instructions* are in English, because instructions are read by whoever is
operating the system, and English is the safest common ground.

## Placeholders

| Placeholder | This vault | What it means |
|---|---|---|
| `{TARGET}` | **German** | the language being learned |
| `{KNOWN}` | **Spanish** | the language the learner already speaks |
| `{LEARNER}` | **Pedro** | the learner's name, used in the class notes and the profile |

Read any instruction note with those substitutions: *"the explanation in
`{KNOWN}`"* means Spanish here, and whatever the learner speaks in a fork.

## Calibration

The one thing a model cannot infer and cannot be told as a lesson number: **how
hard to speak.** It lives in [[Lernprofil]], not here, because it changes as the
learner changes:

- **production level** — what the learner is asked to produce
- **comprehension level** — what the learner is spoken to in

Both are CEFR codes and they are deliberately different. That gap is the
mechanism: understanding more than you can say is how production follows.

## What a fork has to change

Everything below is **this instance's convention**, not part of the system. A fork
renames it and nothing breaks, as long as it renames it consistently.

### Command

One command, `/de` — the target language's ISO code. It fetches the newest canvas
page and hands over to [[Unterricht]]; it holds no rules of its own. A fork renames
the prefix and keeps the rest.

### Folder names

Also in `{TARGET}`:

```
00 - Start        10 - Unterricht    20 - Wortschatz
30 - Grammatik    40 - Ansichten     50 - Ressourcen
90 - Vorlagen
```

**The numeric prefixes are the real structure**; the words are decoration. A fork
translates the words and keeps the numbers, and every path in every specification
still resolves by position.

### Field keys stay in English

`type`, `term`, `sense`, `pos`, `article`, `inflection`, `translation`, `cefr`,
`unterricht`, `theme`, `example`, `source`.

**A field is worse than no field once nothing writes it**, because it reads as a
feature that exists. Every key above has a writer: Claude, when it files a class.

`source` is `unterricht` on new notes. Older notes carry earlier values from before
2026-12-05; they are provenance, not live tokens.

If a fork wants spaced repetition, the `obsidian-spaced-repetition` plugin works on
the notes directly and needs no field of ours; exporting to a separate app means
maintaining a second copy of the vocabulary that drifts from the first.

**These are never translated, in any fork.** Every view filters on them, and one
spelling everywhere beats a localised schema. The *values* of `translation` are in
`{KNOWN}`; the keys are not.

## What is NOT written in English

- **Vocabulary and grammar notes.** The `translation` field, the explanations, the
  example sentences: all in the two real languages. They are study material, not
  instructions.
- **Class notes.** Records of what happened: the canvas text verbatim, and the
  corrections the teacher made.
- **The learner's own preferences** in [[Lernprofil]], where they are statements
  about a person rather than instructions to a machine.

## Where to start reading

1. [[Unterricht]] — how a class turns into notes. The system.
2. [[Niveaus]] — what `cefr` means and who assigns it.
3. [[Bedeutungen]] — one note per sense, and why the grammatical category is
   never inferred.
