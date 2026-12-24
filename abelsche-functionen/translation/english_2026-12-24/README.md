# *Theorie der Abelschen Functionen*: the English of 24 December 2026

The first English of Clebsch and Gordan's book was accurate, but often stiff. On 24 December 2026 the running text was translated again from the German.

- [Clebsch_Gordan_Before_and_After.pdf](Clebsch_Gordan_Before_and_After.pdf): the whole preface and four other places in three columns, the German, the first English and the new English.
- The whole first translation as it stood on 23 December 2026: [LaTeX](Clebsch_Gordan_Abelsche_Functionen_English_first_translation.tex).
- The full instructions to the translator, with the glossary: [INSTRUCTIONS.txt](INSTRUCTIONS.txt).

The new text is in [abelsche-functionen/tex](../../tex) and in the bilingual [reader](../../reader).

## How it was made

- **Translation:** GPT-6.2 Sol (OpenAI) at reasoning effort max, OpenAI Batch API, 11 requests, $2.71, for 807 paragraphs with 59,300 words of German. It received whole paragraphs, with the displayed
  formulas in their places in the sentence, and returned the English words and the marks of the formulas; a script put the formulas back unchanged. The headings are by Claude Opus 5.6 (Anthropic) at
  effort max; 36 of them were changed. The title pages and the authors' list of misprints keep the first translation.
- **What the instructions ask:** every sentence in full, nothing added and nothing left out; mistakes of the original translated as they stand and reported; the authors as they would speak today, neither
  old-fashioned nor slangy; their images kept; exactly as formal as they meant to sound; technical words after the glossary; negations, conditions and quantifiers with their exact force.
- **Reading:** seven readers (Claude Opus 5.6 at effort high) compared all of the new English with the German, sentence by sentence. Forty-nine mistakes had been put into their copies on purpose, and they
  found 46 of them. Besides these they reported 97 places; Claude Opus 5.6 at effort max looked at each of them and corrected the text where they were right.
- **Formulas:** compared with the German by script. They are the same, apart from translated words and ordinal numbers inside them and the comma or full stop that the English sentence needs at the end of a
  formula.
- **The German text:** all formulas of the book were compared with machine readings of both digitized copies, and every place where both differed from our text was looked up in the scan, apart from known confusions of the machine such as Θ and O. Three formulas had been wrong in our
  transcription and are repaired in both languages: on p. 194 the display of the next paragraph stood in the place of the right one, on p. 219 formula (5) stood in the place of a quotient, and on p. 273 a
  logarithm had the wrong sign.
- **Misprints and slips of the print:** 48 rows are new in the list of the reader, which now has 243. Among the slips in the argument itself: a factor *r* on p. 51 must be 1/*r*; the second derivative on
  p. 63 has the factor −(2ϱ − *n*); the normal curve of § 18 does not exist for hyperelliptic curves (p. 65); at the end of § 27 the two kinds of fundamental points are interchanged (p. 99); in § 82 a
  logarithm has the wrong sign in two formulas (p. 293). Forty translator's notes are new (186 in all) and give the corrected forms.

All of this is dedicated to the public domain under [CC0 1.0](../../../LICENSE).
