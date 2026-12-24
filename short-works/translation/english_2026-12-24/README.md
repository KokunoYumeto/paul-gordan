# The three short works: the English of 24 December 2026

The first English of *De linea geodetica* (1862), *Ueber die Transformation der Θ Funktionen* (1863) and *Über das Formensystem binaerer Formen* (1875) was accurate, but often stiff. On 24 December 2026 the
running text was translated again from the Latin and the German.

- [Gordan_Three_Short_Works_Before_and_After.pdf](Gordan_Three_Short_Works_Before_and_After.pdf): Gordan's life told by himself, seven of his theses, the opening and the close of the treatise of 1875 and two other places in three columns, the original, the first English and the new English.
- The whole first translation as it stood on 23 December 2026: [1862](Gordan_De_linea_geodetica_English_first_translation.tex), [1863](Gordan_Thetafunctionen_English_first_translation.tex), [1875](Gordan_Formensystem_English_first_translation.tex).
- The full instructions to the translator, with the glossary: [for the Latin](INSTRUCTIONS_Latin.txt), [for the German](INSTRUCTIONS_German.txt).

The new texts are in the folders of the three works ([1862](../../../de-linea-geodetica), [1863](../../../thetafunctionen), [1875](../../../formensystem)) and in the bilingual [reader](../../reader).

## How it was made

- **Translation:** GPT-6.2 Sol (OpenAI) at reasoning effort max, OpenAI Batch API, 3 requests, $0.87. It received whole paragraphs, with the displayed formulas in their places in the sentence, and returned the English words and the marks of the formulas; a script put the
  formulas back unchanged. The headings of the sections of 1875 are by Claude Opus 5.6 (Anthropic) at effort max. The title pages and the dedication keep the first translation. The title of 1862 is now *On the Geodesic Line* (before: *On the Geodetic Line*).
- **What the instructions ask:** every sentence in full, nothing added and nothing left out; mistakes of the original translated as they stand and reported; the author as he would speak today, neither old-fashioned nor slangy; his images kept; exactly as formal as he meant to
  sound; technical words after the glossary; negations, conditions and quantifiers with their exact force.
- **Reading:** two readers (Claude Opus 5.6 at effort high) compared all of the new English with the originals, sentence by sentence. Fourteen mistakes had been put into their copies on purpose, and they found all of them. Besides these they reported 38 places; Claude Opus 5.6
  at effort max looked at each of them and corrected the text where they were right.
- **Formulas:** compared with the originals by script. They are the same, apart from translated words and ordinal numbers inside them and the comma or full stop that the English sentence needs at the end of a formula.
- **Misprints and slips of the prints:** 31 rows are new in the lists of the reader, which now have 101 for 1862, 46 for 1863 and 112 for 1875; each was looked up in the scan. The weightiest is a sign in *De linea geodetica*, Chap. VII § 9 (p. 30), which puts a wrong factor into the
  formulas for the longitude from there on; the sign in formula V (p. 39) is wrong too. With both corrected, the formulas give the value of the integral in Gordan's example. Twenty-one translator's notes are new and four were reworded (154 in all).

All of this is dedicated to the public domain under [CC0 1.0](../../../LICENSE).
