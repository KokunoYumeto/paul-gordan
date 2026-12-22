# Paul Gordan — five works in the original language and in English

Editions of five works by Paul Gordan, one of them written with Alfred Clebsch: the text in its original language,
typeset in LaTeX from scans of the prints, and English translations.

| Work | Original | English | Status |
| --- | --- | --- | --- |
| *De linea geodetica*, dissertation (Berlin, 1862) | [Latin PDF](de-linea-geodetica/pdf/Gordan_De_linea_geodetica_Latin.pdf) · [LaTeX](de-linea-geodetica/tex/latin) | [PDF](de-linea-geodetica/pdf/Gordan_De_linea_geodetica_English.pdf) · [LaTeX](de-linea-geodetica/tex/english) | complete, with [apparatus](de-linea-geodetica/pdf/Gordan_De_linea_geodetica_Apparatus.pdf) ([LaTeX](de-linea-geodetica/tex/apparatus)) |
| *Ueber die Transformation der Θ-Functionen*, Habilitationsschrift (Gießen, 1863) | [German PDF](thetafunctionen/pdf/Gordan_Thetafunctionen_German.pdf) · [LaTeX](thetafunctionen/tex/Gordan_Thetafunctionen_German.tex) | [PDF](thetafunctionen/pdf/Gordan_Thetafunctionen_English.pdf) · [LaTeX](thetafunctionen/tex/Gordan_Thetafunctionen_English.tex) | complete, with [apparatus](thetafunctionen/pdf/Gordan_Thetafunctionen_Apparatus.pdf) ([LaTeX](thetafunctionen/tex/Gordan_Thetafunctionen_Apparatus.tex)) |
| A. Clebsch and P. Gordan, *Theorie der Abelschen Functionen* (Leipzig: Teubner, 1866) | [German PDF](abelsche-functionen/pdf/Clebsch_Gordan_Abelsche_Functionen_German.pdf) · [LaTeX](abelsche-functionen/tex/Clebsch_Gordan_Abelsche_Functionen_German.tex) | [PDF](abelsche-functionen/pdf/Clebsch_Gordan_Abelsche_Functionen_English.pdf) · [LaTeX](abelsche-functionen/tex/Clebsch_Gordan_Abelsche_Functionen_English.tex) | complete |
| *Ueber das Formensystem binaerer Formen* (Leipzig: Teubner, 1875) | [German PDF](formensystem/pdf/Gordan_Formensystem_German.pdf) · [LaTeX](formensystem/tex/Gordan_Formensystem_German.tex) | [PDF](formensystem/pdf/Gordan_Formensystem_English.pdf) · [LaTeX](formensystem/tex/Gordan_Formensystem_English.tex) | complete |
| *Vorlesungen über Invariantentheorie*, ed. G. Kerschensteiner, vol. I, *Determinanten* (1885) | [German PDF](vorlesungen/pdf/Gordan_Vorlesungen_Band_I_German.pdf) · [LaTeX](vorlesungen/tex/Gordan_Vorlesungen_Band_I_German.tex) | [PDF](vorlesungen/pdf/Gordan_Vorlesungen_Band_I_English.pdf) · [LaTeX](vorlesungen/tex/Gordan_Vorlesungen_Band_I_English.tex) | complete; both languages read whole against the print in December 2026. [German–English reader](vorlesungen/pdf/Gordan_Vorlesungen_Band_I_German_English_Reader.pdf) with glossary, notation and list of misprints ([LaTeX](vorlesungen/reader/volume_I)) |
| *Vorlesungen über Invariantentheorie*, vol. II, *Binäre Formen* (1887) | [German PDF](vorlesungen/pdf/Gordan_Vorlesungen_Band_II_German.pdf) · [LaTeX](vorlesungen/tex/Gordan_Vorlesungen_Band_II_German.tex) | [PDF](vorlesungen/pdf/Gordan_Vorlesungen_Band_II_English.pdf) · [LaTeX](vorlesungen/tex/Gordan_Vorlesungen_Band_II_English.tex) | German: complete; collated in part with a second transcription; English: complete |

Each PDF has its LaTeX source beside it in the table; the sources of the separate volumes are in the `tex/` folder of each work.

The English of the *Vorlesungen* was completed in November 2026; how it was made, and the records of that run, are in
[vorlesungen/translation/english_2026-11](vorlesungen/translation/english_2026-11). The earlier files
`Gordan_Vorlesungen_Band_I_pp001-028_English` and `_German` (the first 28 pages of the scan: the front matter and printed
pages 1–14) stay in place for existing links; the complete volumes contain them.

## Quality and completeness

- ***De linea geodetica* and *Thetafunctionen*.** Complete diplomatic transcriptions with separate English
  translations. Each has an apparatus listing the readings that needed a decision. Both had a final audit against the
  scan in a separate AI session before release; for the *Thetafunctionen* it found and corrected five errors.
- ***Theorie der Abelschen Functionen*.** Complete in German and English. The transcription was checked against the
  scan in installments, and a final pass over the formulas of the last chapter corrected several misread symbol
  families. A spot check of printed pages 128 and 238 on 27 October 2026 found, on page 128, an integral whose
  limits were wrong (0 to ξ instead of ξ to ζ, which reversed the sign of the equation), a misspelling and two
  punctuation marks; these are corrected in both languages. Page 238 agrees with the print, apart from one phrase that
  the print letter-spaces for emphasis. Expect occasional errors of this kind on other pages.
- ***Formensystem*.** Complete in German and English; checked against the scan by AI during production. Not spot
  checked again.
- ***Vorlesungen über Invariantentheorie*.** The German of both volumes is complete.
  - Volume I was read whole in December 2026: the German against the scan, doubtful places also with a second copy, and
    the English against the German. No place is left in doubt; the 38 places that the first transcription had marked as
    uncertain are resolved. The changes are listed in the [proofreading record](vorlesungen/proofreading). Misprints of the
    print are kept, and the appendix of the German–English reader lists them.
  - Volume II was compared with a second, independent transcription of its pages 1–192 (on pages 26–72 that
    transcription abridges the text and was not used). Every disagreement on pages 1–25 and 73–192 (206) and each of
    the 50 places marked as uncertain throughout the volume was checked against the scan. This corrected 56 places:
    misread symbols, signs, indices and exponents (among them ∇, which had been read as Γ throughout pages 330–336),
    words, and a footnote attached to the wrong place. All 50 uncertain places are resolved. The section sign and
    "mod." now follow the print throughout. Misprints of the print are kept and marked in the LaTeX source. Pages
    26–72 and 193–360 have been read once, apart from the uncertain places. The edition includes the title page,
    preface and table of contents.
  - The closing ornament of volume II is replaced by a short textual stand-in. In volume I the figure of p. 6 is redrawn,
    and the printer's device of the title page is not reproduced.
  - Two passages of volume I were transcribed twice across a page break (the last lines of page 168 repeated the first
    lines of page 169, and one line at pages 103–104). The repeats were removed on 26 November 2026; comments in the
    LaTeX source say what was there.
  - **English.** Both volumes are complete in English: volume I with its front matter and the publisher's pages after
    the text, volume II with its title page, preface, table of contents and the publisher's pages. Every part was
    checked against the German: the formulas, compared one by one by a script, are those of the German edition
    (where a translation had changed one, the German formula was put back; where English word order moves a formula
    within its sentence, the formulas are the same); every page of the German is there; the LaTeX compiles. Sentences
    that run across the boundary between two parts were joined from the German. A sample was read against the German
    sentence by sentence (volume II, pages 1–10 and 145, and volume I, page 15). The translation of November 2026 had 618 footnotes
    beginning "Translator's note": the translating model's readings of formulas it took for misprints, with the
    formula left as printed. They were then checked only by sample (14 notes: 13 right, one wrong and removed), so read
    those of volume II as suggestions. Each note of volume I (now 203) was checked in December 2026. The records of the
    translation are in [vorlesungen/translation/english_2026-11](vorlesungen/translation/english_2026-11).
  - In the German and English PDFs of volume II, displays wider than the line are scaled to the line width, so that
    nothing runs into the margin (26 November 2026). In volume I they are set at normal size and broken at a sign.
- The separate PDFs do not mark the page breaks of the prints; page references in the text refer to the prints. The
  German–English reader of volume I gives the printed page numbers in the margin, each linked to the same page in the other
  language.

## How it was made

The complete German transcriptions of both volumes of the *Vorlesungen* were made by Claude (Anthropic) in August
2026: Claude Sonnet 5 agents at effort max (the user's default then) in Claude Code workflows, one printed page per agent. The second transcription of volume
II, pages 1–192, used for the collation, and the first draft of its front matter were made with OpenAI models in ChatGPT (August 2026, at reasoning effort ultra); the disagreements and the front matter were checked against the scan by Claude Opus 5.5 (Anthropic) agents at effort max on
27 October 2026. All other texts, including the German and English of the first 28 pages of the scan of volume I (the
front matter and printed pages 1–14), were transcribed from scans, and translated, by AI (OpenAI models in ChatGPT
and Codex, before 24 October 2026, at reasoning effort ultra). The spot check and corrections of 27 October 2026
were made by Claude Opus 5.5 (Anthropic) at effort max.

The rest of the English of the *Vorlesungen* (volume I from printed page 15, and all of volume II) was AI-translated by
GPT-6.2 Sol (OpenAI) at reasoning effort max (OpenAI Batch API) on 26 November 2026, from the German LaTeX, in 58 parts
of about ten printed pages, with a glossary after Grace and Young, *The Algebra of Invariants* (1903), and the
earlier English as a style model. The checks, the joins between the parts and the assembly of the two volumes were
made by Claude Opus 5.5 (Anthropic) at effort max. The run cost $15.14 in API usage.

On 21 and 22 December 2026 Claude Opus 5.6 (Anthropic) at effort max read volume I of the *Vorlesungen* whole, corrected both
languages, compared their formulas by script, compiled the glossary, the guide to the notation and the list of misprints, and
made the German–English reader.

## Sources

- *Theorie der Abelschen Functionen*: a Google Books scan.
- *Vorlesungen über Invariantentheorie*: the Göttingen State and University Library scans (GDZ),
  PPN588632619 (vol. I) and PPN588632678 (vol. II). For doubtful places of volume I also a second copy at the Internet
  Archive, drpaulgordansvo01gordgoog.
- *De linea geodetica*, *Thetafunctionen* and *Formensystem*: scans of the prints.

## Building

Run `pdflatex` twice on each source: in the `tex/` folders, and for *De linea geodetica* on `main.tex` in each of
`tex/latin`, `tex/english` and `tex/apparatus`. For the German–English reader of volume I of the *Vorlesungen*, run
`pdflatex main.tex` in `vorlesungen/reader/volume_I` until the references settle (three or four times).

## Rights

Gordan's and Clebsch's texts are in the public domain, as is Kerschensteiner's editorial work on the *Vorlesungen*.
The transcriptions, translations and typesetting are dedicated to the public domain under [CC0 1.0](LICENSE).

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
