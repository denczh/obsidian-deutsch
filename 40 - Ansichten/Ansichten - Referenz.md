---
type: reference
updated: 2026-12-15
---

# Views: what each one filters

> `{TARGET}` = German · `{KNOWN}` = Spanish → [[Configuration]]

The four views are `.base` files (Bases core plugin). If a version of Obsidian
does not recognise the `note.` prefix in filters, the view will come up empty:
rebuild it from the UI with the same filter, or drop the prefix in the file.

| View | Filter | Order |
|---|---|---|
| **Nach Unterricht** | `type == "vocab"` and `unterricht` set | `unterricht` desc |
| **Nach Niveau** | type vocab or grammar | `cefr`, then name |
| **Nach Thema** | type vocab or grammar | `theme`, then name |
| **Ohne Beispiel** | `type == "vocab"` and `example` empty | `created` asc |

## Notes

**Nach Unterricht needs no editing when a new class happens.** It filters on "has a
class date" and sorts by it, so it cannot go stale. Notes from before 2026-12-05 have
no `unterricht` and do not appear there; they are in `Nach Niveau` and `Nach Thema`
like everything else.

**Nach Niveau groups by `cefr`**, which is the difficulty of the word and not the
learner's level. It is the view for asking what is there at A11 and what is
missing. See [[Niveaus]].

**Nach Thema replaces a per-theme folder.** The theme lives in frontmatter as a
list; per-theme folders are exactly the competing hierarchy to avoid. For real
visual grouping, open the view and turn on *Group by* → `theme` in the UI.

**Ohne Beispiel** lists notes filed without a sentence — usually words that came up
loose on the canvas. Fill them when a later class uses them.

## Two notes of the same word

One note is one sense ([[Bedeutungen]]), so the same word can appear twice in a
view, with different `cefr`. That is not duplication. To tell them apart at a
glance, the views carry **`pos`** and, in `Nach Niveau`, **`sense`**.

## The rule views follow

**A view must only filter on fields that something writes.** An unknown field does
not raise an error: the column comes up blank and the sort silently does nothing.
When a field is removed, every view that reads it changes in the same edit. The
check after each class looks for exactly this.

## One token set, one spelling

`cefr` is one of twelve: `A11 A12 A21 A22 B11 B12 B21 B22 C11 C12 C21 C22`. Never
`A2.1`, never `a11`. It decides the folder. `unterricht` is a date, `YYYY-MM-DD`.
