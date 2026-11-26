# The English of the *Vorlesungen*, November 2026: how it was made

**Translation.** AI-translated by GPT-6.2 Sol (OpenAI) at reasoning effort max (OpenAI Batch API), 26 November 2026:
volume I from printed page 15 to the end (page 201 and the publisher's pages after it), and all of volume II (title
page, preface, table of contents, pages 1–360 and the publisher's pages). The English of volume I's front matter and
printed pages 1–14 is the earlier translation (OpenAI models in ChatGPT and Codex, before 24 October 2026, at reasoning
effort ultra) and is unchanged. Checks, joins and assembly: Claude Opus 5.5 (Anthropic) at effort max.

## The run

- **58 requests**, one per part of about ten printed pages, each the task of [PROMPT_TEMPLATE.md](PROMPT_TEMPLATE.md)
  for its pages, with the part's German LaTeX (cut from [../../tex](../../tex)), [../GLOSSARY.md](../GLOSSARY.md) (the
  terms of Grace and Young, *The Algebra of Invariants*, 1903), the German and English of volume I, front matter and
  printed pages 1–14, as the style model, [../chunks.py](../chunks.py), and for volume II also Gordan's *Formensystem*
  (1875) in German and English. The part with the front matter of volume II also had the headings of the volume as
  translated in the body, so that its table of contents uses the same titles.
- **Changes the API form required**, added after the task: the files given in the request; no program can be run by
  the model, so `chunks.py` and `pdflatex` were run on each answer on our side; the four files returned as text
  instead of a ZIP.
- **Model:** `gpt-6.2-sol`, reasoning effort `max`, Responses API through the Batch API (the organization's queue limit
  of 1,350,000 tokens meant five batches one after another). Every request completed; none was cut off.
- **Usage and cost**, from the API's usage: 5,388,309 input tokens, 1,951,060 output tokens (of which 1,221,644
  reasoning), $15.14 at Batch prices ($1.00 input, $5.00 output per million tokens).

## The checks

Every answer was checked against its German part:

- **Formulas.** `chunks.py` compares every formula with the German. Where an answer had changed a formula (mostly the
  number of dots in the filler rows of matrices), the German formula was put back with the English words of its
  `\text{...}` kept: 34 formulas, listed in [FORMULA_REPAIRS.tsv](FORMULA_REPAIRS.tsv). Formulas an answer had left out
  or added were restored or removed by hand ([JOINS_AND_FIXES.tsv](JOINS_AND_FIXES.tsv)). After that, the formulas of
  every part are those of the German: in 28 of the 58 parts in the same order, in 27 more the same formulas with some
  moved within their sentence by English word order. Three parts differ for known reasons: part 14 (vol. I, pages 159–168)
  lacks the two lines the German repeated across pages 168–169 (removed from the German edition too); in part 41
  (vol. II, pages 221–230) the checker reads a line break `\\[4pt]` in a heading as a display, and a footnote inside a
  display now carries the English through `\footnotetext`; in part 49 (vol. II, pages 301–310) a citation inside a
  display reads "(cf. no. 135, ...)". The parts are numbered as in the records here: 00A, 00B, 01–18 and 18A for
  volume I, FM2 and 19–54 for volume II.
- **Pages and LaTeX.** The page marks `\weberpage{N}` of every part are those of the German; braces balance; each part
  and both volumes compile.
- **Completeness.** The length of the English of every page was compared with the German; no page is short. A sample
  was read against the German sentence by sentence: volume II, pages 1–10 (the first part sent), volume I, page 15,
  and volume II, page 145.
- **Joins.** Where a sentence runs from one part into the next, the two halves were joined from the German (ten places;
  [JOINS_AND_FIXES.tsv](JOINS_AND_FIXES.tsv)).
- **Translator's notes.** The answers add 618 footnotes beginning "Translator's note": readings of formulas the model
  took for misprints, with the formula left as printed. Fourteen were checked: thirteen are right; one took the
  period's sign notation "− + ⋯" for a misprint and was removed. The rest have not been checked; read them as
  suggestions. All of them are listed by part in [NOTES.md](NOTES.md), with the model's record of how it checked each
  in [CHECK_EVENTS.tsv](CHECK_EVENTS.tsv).
- **Terms** the model added to the glossary are in [TERMS.md](TERMS.md).
- **Typesetting.** German quotation marks became English ones; German ordinal endings inside formulas (`n^{ten}`) are
  printed in English (`n^{th}`); displays wider than the line are scaled to the line width, and an inline formula may
  break after a comma, so that nothing runs into the margin (the same display scaling went into the German PDFs).
