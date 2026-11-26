# Translate Gordan, *Vorlesungen über Invariantentheorie*, {VOLTITLE}, printed pages {A}–{B}, into English LaTeX

This folder holds one task: the English translation of printed pages {A}–{B} of Paul Gordan's *Vorlesungen über
Invariantentheorie*, ed. G. Kerschensteiner, {VOLTITLE}, for the public-domain edition at
https://github.com/KokunoYumeto/paul-gordan (folder `vorlesungen/`). Do the whole stretch, every page, and deliver
the files listed under "What to deliver".

## The files

- `{SRC}`: the German of these pages, LaTeX, cut from our checked German edition. `\weberpage{N}` marks the start of
  printed page N.
- `GLOSSARY.md`: the English terms of classical invariant theory to use (after Grace and Young, *The Algebra of
  Invariants*, 1903).
- the files whose names begin with `reference__`: the German and English of vol. I, pp. 1–28 (the English part already published; translated by OpenAI
  models in ChatGPT and Codex before 24 October 2026, at reasoning effort ultra), the style model for this
  translation{FORMEN}.
- `chunks.py`: `python chunks.py check {SRC} {EN}` compares the formulas, the page marks and the braces of your English
  with the German.

## The task

1. Translate every sentence of `{SRC}` into English, in order, into `{EN}`: nothing left out, nothing added, the
   meaning exact. Keep every formula, symbol, index, equation number, label and `\weberpage` mark exactly as in the
   German; translate only the words, including words inside `\text{…}` and in footnotes and headings.
2. Use the terms of `GLOSSARY.md` and the style of the `reference__` files (sentence structure, how Gordan's "man", "es ist",
   "folglich" and numbered formulas are rendered, the headings). A German term the glossary does not list gets the
   standard English term of the period; record it in `TERMS.md` with the German and your reason.
3. Where the German print has an evident misprint in a formula, keep it as printed and add a translator's note
   (`\footnote{Translator's note: …}`) saying what the formula should read and why; record it in `NOTES.md`.
4. Run `python chunks.py check {SRC} {EN}` and fix every difference it reports until it reports none, then compile the
   English with `pdflatex` in a minimal wrapper (`\documentclass{article}` with the packages the German uses) and fix
   every error.
5. Read your English once more against the German, page by page, and correct what you find.

## Rules

- The German text is the authority; consult no other translation of these lectures.
- Keep the file's macros, labels and page marks; change no formula.
- Copy no local path or e-mail address into a file.

## What to deliver

One ZIP, `{NAME}_return.zip`, holding:
- `{EN}`: the English of printed pages {A}–{B}, with the same `\weberpage` marks as `{SRC}`;
- `TERMS.md`: the terms you added, German, English, reason (empty table if none);
- `NOTES.md`: the translator's notes and the misprints found, with page and formula; the output of the final
  `chunks.py check` run; the compile result;
- `CHECK_EVENTS.tsv`: for every statement, record its check events in CHECK_EVENTS.tsv: statement id, date, who
  (model, effort, run), type (targeted proof check / independent re-proof / computation or formal certificate / used
  and rechecked in this run / carried as background without fault found / refuted, with the refined statement's id),
  outcome. Here a statement is each numbered formula or theorem whose misprint you note in step 3; for each, the type
  that says what you did (a formula you recomputed is "computation or formal certificate").

The task is done when every page from {A} to {B} is translated, `chunks.py check` reports no difference, the English
compiles, and the four files are in the ZIP.
