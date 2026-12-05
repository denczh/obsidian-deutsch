---
type: reference
updated: 2026-12-05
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
| `{LEARNER}` | **Pedro** | the learner's name, used in generated prompts |

Read any instruction note with those substitutions. *"Write the story in
`{TARGET}`"* means German here, Spanish in a fork where someone is learning
Spanish.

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

### Command prefix and phase names

The prefix is the target language's ISO code; the phase names are words in
`{TARGET}`, so the commands feel like the language being learned.

There are none any more. The five `/de` commands and the skill that routed them were
retired on 2026-12-05 with the cycle they drove → [[Unterricht]]. A fork inherits a
vault and one instruction note, not a command set.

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

### Spoken commands

The words the learner says mid-session are in `{TARGET}`, because saying
them is itself practice. These are baked into the generated prompts, so a fork
replaces them there:

| Meaning | This vault |
|---|---|
| repeat | `noch einmal`, `wiederhole` |
| back one | `vorherige` |
| forward one | `nächste` |
| give the `{KNOWN}` meaning | `Spanisch` |
| ask me about the story | `frag` |
| in fragments | `Stück für Stück` |
| slower | `langsamer` |
| explain in `{KNOWN}` | `auf Spanisch` |
| what does … mean | `was bedeutet …` |
| be quiet | `warte` |
| hold every answer until I say `fertig` | `protokoll fertig` |
| finish the session | `fertig` |
| change the subject | `anderes Thema` |
| easier / harder | `einfacher` / `schwieriger` |

These were said to a voice tutor that no longer exists. The table stays because the
words are worth knowing and a fork that builds its own drill will want them.

### Field keys stay in English

`type`, `term`, `sense`, `pos`, `article`, `inflection`, `translation`, `cefr`,
`unterricht`, `theme`, `example`, `source`.

Three removals, for the same reason each time: **a field is worse than no field once
nothing writes it, because it reads as a feature that exists.**

- `anki`, 2026-09-14. Nothing ever wrote it and nothing ever read it.
- `status`, `error_count` and `last_error`, 2026-09-17. They were written only by the
  closing block, which was retired that day. The two views that read them went in the
  same edit.
- `lektion`, 2026-12-05, with the lessons it pointed at. `unterricht` replaced it: the
  date of the class a word came from. Notes older than that date have neither.

`source` keeps its old values — `lektuere`, `voice-session`, `tutor-extra` — on notes
written before 2026-12-05. They are historical labels now, not live tokens; new notes
use `unterricht`.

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
