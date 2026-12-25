# *Vorlesungen über Invariantentheorie*: the new English of 24 and 25 December 2026

Generated under the coordination of Floris Alderliefste.

The first English of both volumes (October and November 2026) was accurate, but often stiff. On 24 December 2026 the running text of Volume I (*Determinanten*, 1885) was translated again from the German, and on 25 December 2026 the running text of Volume II (*Binäre Formen*, 1887) was translated again from the German, prefaces included.

The new texts are in [../../tex](../../tex) and [../../pdf](../../pdf), and in the German–English readers ([volume I](../../reader/volume_I) and [volume II](../../reader/volume_II)).

---

## Volume I, *Determinanten* (24 December 2026)

- [Gordan_Band_I_Before_and_After.pdf](Gordan_Band_I_Before_and_After.pdf): the preface and five other places in three columns, the German, the first English and the new English.
- [Gordan_Vorlesungen_Band_I_English_first_translation.tex](Gordan_Vorlesungen_Band_I_English_first_translation.tex): the whole first translation as it stood on 23 December 2026.
- [INSTRUCTIONS.txt](INSTRUCTIONS.txt): the full instructions to the translator of Volume I, with the glossary.

### How Volume I was made

- **Translation:** GPT-6.2 Sol (OpenAI) at reasoning effort max, OpenAI Batch API, 5 requests, $1.40. It received whole paragraphs, with the displayed formulas in their places in the sentence, and returned the English words and the
  marks of the formulas; a script put the formulas back unchanged. No. 8, the headings of the sections and articles that had to agree with the new text, and the table of contents are by Claude Opus 5.6 (Anthropic) at effort max. The title page, the dedication, the tables and
  the publisher's pages at the end keep the first translation.
- **What the instructions ask:** every sentence in full, nothing added and nothing left out; mistakes of the original translated as they stand and reported; the author as he would speak today, neither old-fashioned nor slangy; his images kept; exactly as
  formal as he meant to sound; technical words after the glossary; negations, conditions and quantifiers with their exact force.
- **Reading:** four readers (Claude Opus 5.6 at effort high) compared all of the new English with the German, sentence by sentence. Twenty-eight mistakes had been put into their copies on purpose, and they found 27. They reported 97 places; Claude Opus 5.6 at
  effort max looked at each of them and corrected the text where they were right.
- **Formulas:** compared with the German by script. They are the same, apart from words and ordinal numbers inside them and the comma or full stop that the English sentence needs at the end of a formula.
- **Misprints of the print:** 16 more were found in this reading and looked up in the scan, and one in the comparison of all formulas with the scan that followed; the list in the reader has 264 rows. The translator's notes are the old ones, with 11 new ones (222 in all).

---

## Volume II, *Binäre Formen* (25 December 2026)

- [Gordan_Band_II_Before_and_After.pdf](Gordan_Band_II_Before_and_After.pdf): Kerschensteiner's preface and seven other places in three columns, the German, the first English and the new English of 25 December 2026.
- [Gordan_Vorlesungen_Band_II_English_first_translation.tex](Gordan_Vorlesungen_Band_II_English_first_translation.tex): the whole first translation as it stood before the re-translation.
- [INSTRUCTIONS_Volume_II.txt](INSTRUCTIONS_Volume_II.txt): the full brief and instructions to the translator of Volume II, with the settled glossary.

### How Volume II was made

- **Translation:** Gemini 4 Neon (Google DeepMind) at medium effort, 25 stretches (~40 KB each) across 22 isolated worker runs (1,273 prose paragraphs, 63,944 German words; 1,716,394 non-cached input, 7,523,873 cached input, 638,418 output tokens). Each worker received whole German paragraphs with inline formulas and display placeholders in place and translated from the German alone without seeing the first English, followed by a mandatory second read-aloud pass without the German; a script put the displayed formulas back unchanged. Headings, the table of contents and two passages around tables (pp. 212 and 322) are by Claude Opus 5.6 (Anthropic) at effort max. The title page and the publisher's advertisements keep the first translation (GPT-6.2 Sol at reasoning effort max).
- **Reading:** six readers running on Gemini 4 Carbon (Google DeepMind) at high effort compared all 39 portions of the new English with the German, sentence by sentence. Forty-two mistakes had been planted in their copies on purpose (33 in the running text and 9 inside translator's notes), and they found 39 (31 of 33 in the text and 8 of 9 in the notes). They also reported 50 non-planted places; Gemini 4 Carbon at high effort checked each of them and entered the corrections.
- **Blind comparison:** on 20 random passages judged blindly across two fresh readers with reversed A/B labels (Gemini 4 Carbon at high effort and Gemini 4 Neon at high effort), the new English won 23 to 15 with 2 ties across 40 judgements (weighted clarity 40 to 22).
- **Formulas:** compared with the German by script (2,621 German and 2,622 English displayed formulas — one two-line German identity on p. 202 split across a clause in English — and all inline formulas). Zero mathematical symbol differences; only words, ordinal numbers inside formulas and the closing punctuation required by the English sentence differ.
- **Misprints of the print:** six additional mathematical misprints of 1887 (pp. 131, 144, 211, 232, 271 and 312) were verified algebraically and on the Göttingen scan during the 25 December reading, joining 46 additional misprints and 31 calculation-checked notes prepared by Claude Opus 5.6 at effort max on 24 December; the list in the reader has 503 rows, and the English text has 475 translator's notes.

All of our own contributions are dedicated to the public domain under [CC0 1.0](../../../LICENSE).
