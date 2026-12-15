---
type: reference
updated: 2026-12-15
---

# Themes

> `{TARGET}` = German · `{KNOWN}` = Spanish → [[Configuration]]

**A theme is a tag, never a folder.** It goes in the frontmatter as a list:
`theme: [reisen, alltag]`. The [[Nach Thema.base|Nach Thema]] view replaces a
per-theme folder completely.

Use exactly these tokens, one spelling, the same discipline as the `cefr` tokens.

| Token | `{TARGET}` | `{KNOWN}` |
|---|---|---|
| `alltag` | Alltag | vida diaria |
| `beruf` | Beruf und Arbeit | trabajo |
| `einkaufen` | Einkaufen und Geld | compras y dinero |
| `essen-trinken` | Essen und Trinken | comida y bebida |
| `familie` | Familie und Beziehungen | familia y relaciones |
| `gesundheit` | Gesundheit | salud |
| `wohnen` | Haus und Wohnung | casa y vivienda |
| `reisen` | Reisen und Urlaub | viajes y vacaciones |
| `freizeit` | Freizeit und Interessen | tiempo libre e intereses |

Extend the list when a lesson produces a theme that does not fit — but **add it
here first.** A token invented on the fly is an orphan tag.

## How the themes are used

Nothing chooses a theme in advance any more: the teacher does. The class note gets the
themes its class was about in `thema`.

A theme also becomes the `theme` field of every note the class creates, which is
what makes [[Nach Thema.base|Nach Thema]] usable later.
