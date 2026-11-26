# Translator's notes and misprints, by part

As returned by GPT-6.2 Sol (OpenAI) at reasoning effort max with each part. The notes also stand as footnotes ("Translator's note: ...") in the English text. Where a part's notes speak of running chunks.py or pdflatex, those checks were run on the receiving side (see README.md).

## 00A_GORDAN_I_015-021

The source readings, including doubtful numerals marked in the supplied German LaTeX, are retained in the translation. The following are the readings proposed in the footnotes.

| Statement ID | Printed page and formula | Correction and reason |
| --- | --- | --- |
| `I.015.12.cross` | 15, no. 12, (3.) in the worked count: cross-group inversions | Read `9 + 0 + 8 + 4 + 3 - 10 = 14`. The five labels are taken from 0 through 9, so the rank sum subtracted in this division is `0 + 1 + 2 + 3 + 4 = 10`, not 15. Counting directly for the first five entries gives `5 + 0 + 5 + 2 + 2 = 14`. |
| `I.015.12.upper` | 15, no. 12, upper total printed as `= 20` | Read `= 25`: the internal counts 7 and 4 and the corrected cross-group count 14 sum to 25. |
| `I.015.12.lower` | 15, no. 12, lower total printed as `= 13` | Read `= 18`. Counting smaller entries to the right gives `1 + 5 + 4 + 0 + 5 + 0 + 3 + 0 + 0 + 0 = 18`. The difference remains `25 - 18 = 7`, which agrees with the seven general interchanges. |
| `I.016.13.gamma.modulus` | 16, no. 13, example γ, modulus `-1` | Read `+1`. The upper row contributes `1 + 3 + 2 + 1 = 7` inversions and the lower row `1 + 4 + 2 = 7`; their difference is even. |
| `I.016.13.gamma.product` | 16, no. 13, example γ, product `G` | Read `+a_{01} a_{10} a_{36} a_{64} a_{52} a_{43} a_{25}`. The seven index pairs agree with the substitution; the corrected modulus changes only the sign. |
| `I.018.14.rect` | 18, no. 14, unnumbered rectangular array following the repeated (1) | Read `a_{m1}, a_{m2}` in the first two positions of the last row, not `a_{m2}, a_{m1}`. Those positions are in row m, columns 1 and 2. |
| `I.019.15.alpha.sum` | 19, no. 15, example α, summation for order 2 | Read `G_i` rather than `\pm G_i` as the summand. Nos. 13–14 define and sum signed products. The explicit two-term expansion already has the correct signs. |
| `I.020.15.beta.sum` | 20, no. 15, example β, summation for order 3 | The same notational slip: read `G_i` as the summand, with no extra sign. Both explicit six-term expansions already have the correct signs. |
| `I.020.15.gamma.expansion` | 20, no. 15, example γ, six-line expansion by the second method | Line 4, term 3: `+a_{31}a_{22}a_{43}a_{14}` (upper row 3241). Line 5, term 2: `-a_{21}a_{42}a_{13}a_{34}` (2413). Line 6, term 2: `+a_{21}a_{42}a_{33}a_{14}` (2431). Pairing each upper row with the ordered lower row yields these factors. The corresponding terms of numerical Example 6 on p. 21 already use the corrected indices. |
| `I.021.17.relations` | 21, no. 17, display of nine relations, last equality of the first line | Read `a_{23}=b_{32}`. Substituting `i=2, k=3` in `a_{ik}=b_{ki}` gives the missing equality. The second occurrence of `a_{32}=b_{23}`, on the second line, is correct. |

The prose reference to “Example 4” before (3) on p. 18 is retained. The order-four example of no. 13 is labelled γ. The inequality `m \leqq n` allows the displayed array to be square; the statement about the absence of a determinant concerns the nonsquare case, as the following clause explicitly distinguishes the case of equality.

## Checks

The translation was read against the German page by page, with the formulas, equation tags, page marks, braces, and LaTeX environments checked by inspection. Corrections in the footnotes are set as text rather than as additional math blocks. The file is a body fragment for a wrapper supplying the edition's `\weberpage`, `\weq`, and `\gesperrt` macros.

- `python chunks.py check de_I_015_021.tex en_I_015_021.tex`: run on the receiving side; not executed here.
- `pdflatex` in the minimal article wrapper: run on the receiving side; not executed here.

## 00B_GORDAN_I_022-028

The English retains the printed formulas and references. The corrections below are given in footnotes. Each `.r1` identifier denotes the corrected reading of the corresponding statement in `CHECK_EVENTS.tsv`.

| Statement | Corrected reading | Printed location and correction |
| --- | --- | --- |
| `I.17.p22.det-name` | `I.17.p22.det-name.r1` | p. 22, introduction to the second list of terms: read $D$ for $\Delta$. The terms in that list are formed from the $b_{ik}$, the elements of $D$. |
| `I.17.p23.transposition-ref` | `I.17.p23.transposition-ref.r1` | p. 23, reference preceding the transposition theorem: use equation (2) for the general assertion. Equation (1) equates the six terms in the example; equation (2) equates the general sums. |
| `I.17.p23.ex3.transpose` | `I.17.p23.ex3.transpose.r1` | p. 23, Example 3, second determinant: read $f$ for $b$ at row 3, column 2. Transposition takes this entry from row 2, column 3 of the first matrix. The polynomial printed after the second determinant already uses $f$. |
| `I.19.p25.G-list` | `I.19.p25.G-list.r1` | p. 25, first list in the displayed example: the fourth term should be $+a_{12}a_{23}a_{31}$, the fifth $+a_{13}a_{21}a_{32}$, and the sixth $-a_{13}a_{22}a_{31}$. Pairing the indices in the substitutions on p. 24 gives the factors; the last three lower permutations, $231$, $312$, and $321$, have respectively two, two, and three inversions. |
| `I.19.p25.Gbar-list` | `I.19.p25.Gbar-list.r1` | p. 25, second list in the same display: the fifth term should be $-b_{23}b_{11}b_{32}$, and the sixth $+b_{23}b_{12}b_{31}$. Pairing the upper row $213$ with $312$ and $321$ gives the factors. The odd upper permutation reverses the signs relative to the first list. |
| `I.19.p25.column-ref` | `I.19.p25.column-ref.r1` | p. 25, citation `(16)` in the deduction for columns: the theorem used is the transposition theorem in no. 17, concluded on p. 23. It lets one turn a column interchange into a row interchange without changing the value of either determinant by transposition. |
| `I.19.p26.ex1.D` | `I.19.p26.ex1.D.r1` | p. 26, Example 1, expansion of $D$: read $+ayr$ for $+ayz$. The factor from the first row in this product is $r$, in the only column not used by $a$ and $y$. |
| `I.21.p28.S` | `I.21.p28.S.r1` | p. 28, displayed substitution $S$: the upper row should be $i,1,\ldots,i-1,i+1,\ldots,h$, and the lower row $k,1,\ldots,k-1,k+1,\ldots,h$. Moving an index to the front does not create another occurrence of it. With these omissions the indicated derangement counts are $i-1$ and $k-1$. |
| `I.21.p28.case-i-lt-k` | `I.21.p28.case-i-lt-k.r1` | p. 28, penultimate display, case $i<k$: insert $a_{ik}$ at the start of the parenthesis. The rest of the list pairs rows and columns in the correct order after the leading entry. |
| `I.21.p28.case-k-lt-i` | `I.21.p28.case-k-lt-i.r1` | p. 28, final display, case $k<i$: insert $a_{ik}$ at the start of the parenthesis and correct the limits of the diagonal runs. After the first entry, pair the increasing row list omitting $i$ with the increasing column list omitting $k$. The entries have equal indices up to $k-1$, then the column index exceeds the row index by one through row $i-1$, and thereafter the indices are equal again. |

In the diagonal notation of no. 18, the corrected right-hand sides of the last two displays are, respectively,

$$
(-1)^{i+k}(a_{ik}\,a_{11}a_{22}\ldots a_{i-1,i-1}\,a_{i+1,i}\ldots a_{k,k-1}\,a_{k+1,k+1}\ldots a_{hh})
\qquad (i<k),
$$

$$
(-1)^{i+k}(a_{ik}\,a_{11}a_{22}\ldots a_{k-1,k-1}\,a_{k,k+1}\ldots a_{i-1,i}\,a_{i+1,i+1}\ldots a_{hh})
\qquad (k<i).
$$

A run with no indices is omitted.

## Checks

The English was read back against the German page by page. The formulas were checked in sequence, and the page marks, braces, and LaTeX environments were checked by inspection. Both `chunks.py check` and the `pdflatex` compilation are run on the receiving side; neither program was run in this response.

## 01_GORDAN_I_029-038

The supplied readings are retained in the LaTeX. The following corrections are given in footnotes, not made in the formulas.

| Statement ID | Page and location | Correction and check | Refined statement ID |
| --- | --- | --- | --- |
| `I.22.p29.indices` | 29, no. 22, opening inequalities | Read \(i\ne r\) and \(k\ne s\) in place of \(i\geqq r\) and \(k\geqq s\). The two elements can be sent to the first two diagonal places by row and column permutations precisely when their original rows and columns are distinct. The directions of the inequalities play no role. | `I.22.p29.indices.corrected` |
| `I.30.2.p35.A31` | 35, no. 30, example 2, display of \(A_{31}\) | Replace \(y\) by \(g\) in row 2, column 3 of \(A_{31}\). The row \((e,f,g)\) is retained in both subdeterminants. Expansion with \(y\) gives the terms \(-bvy+ucy\), whereas the preceding bracket multiplying \(p\) has \(-bvg+ucg\). | `I.30.2.p35.A31.corrected` |
| `I.30.5.p36.embedding` | 36, no. 30, example 5, displayed determinant equality | The second row of the larger determinant should read \(0,p,q,r\), not \(0,p,r,q\). Expansion along the first column leaves the lower-right determinant with a positive sign, and its first row must be \((p,q,r)\). | `I.30.5.p36.embedding.corrected` |

The four symbol arrays on p. 31 agree with the successive column orders \(5,1,2,3,4\), \(5,4,1,2,3\), \(5,4,3,1,2\), and \(5,4,3,2,1\) of the initial determinant. No change is proposed for them. The ordinal suffixes entered directly as math tokens on pp. 29–30 are retained; those in `\text{...}` on p. 33 are translated. The final sentence is left unfinished at the supplied page break, where the German ends with `Ein-`.

# Checks

- Read against the German page by page, comparing the formula sequence, equation labels, page marks 29–38, braces, and LaTeX environments. The corrections are confined to the three translator's footnotes.
- `python chunks.py check de_I_029_038.tex en_I_029_038.tex`: run on the receiving side.
- `pdflatex` compilation in the minimal wrapper: run on the receiving side.
- No external sources were fetched.

## 02_GORDAN_I_039-048

The formulas are retained as supplied. The identifiers below locate the affected statements in `CHECK_EVENTS.tsv`; the displays within the examples do not have printed equation numbers.

| Statement ID | Printed page and location | Correction and reason |
| --- | --- | --- |
| `I.37.1.sum` | 41, no. 37, Example 1, displayed sum | The third summand is $\varDelta_3$, not a second $\varDelta_2$. The third entry of the first row is $\gamma_1-\gamma_2+\gamma_3$. Both corrections follow by adding the three adjoined rows entry by entry. |
| `I.39.alpha.index` | 42, no. 39, introduction to conditions α) | Read $b_{1i}$ for $b_{ii}$. The conditions list the elements of the adjoined first row, beginning with $b_{11}$ and $b_{12}$. |
| `I.40.3.factor1` | 44, no. 40, Example 3, determinant immediately after extraction of the first four differences | The first two rows should be $(1,0,0,0,0)$ and $(\alpha_1,1,1,1,1)$. In each of columns 2–5 the first entry was zero and the second entry was the difference just taken out. |
| `I.40.3.subtract2` | 44, Example 3, next determinant, with the same four factors outside | The first two rows should be $(1,0,0,0,0)$ and $(\alpha_1,1,0,0,0)$: column 2 has been subtracted from columns 3–5. Also, the entry in row 4, column 2 requires cubic rather than squared powers in the numerator. |
| `I.40.3.factor2` | 44, Example 3, last determinant on the page | In column 2, the entry in row 4 should be $(\alpha_2^3-\alpha_1^3)/(\alpha_2-\alpha_1)$ and the entry in row 5 should be $(\alpha_2^4-\alpha_1^4)/(\alpha_2-\alpha_1)$. Both come from the initial subtraction and division in column 2, which subsequent operations do not alter. |
| `I.40.3.subtract3` | 45, Example 3, first display | The entry in row 4, column 2 is the same cubic difference quotient as on p. 44. Subtracting column 3 from columns 4 and 5 does not change column 2. |
| `I.40.3.factor3` | 45, Example 3, middle display | The entry in row 4, column 2 again requires the cubic difference quotient. In the prefactor the entire product of differences belongs in the numerator, divided by $\alpha_5-\alpha_4$ only once. Nine differences have been taken out at this stage, not all ten. |
| `I.40.3.factor4` | 45, Example 3, last determinant before the concluding product | The entry in row 4, column 2 again requires the cubic difference quotient. The last extraction of a factor affects only column 5. |
| `I.40.5.expand4` | 47, no. 40, Example 5, reduction from four rows to three | The prefactor of the three-rowed determinant is $-(\varrho+\sigma+\tau)$. Expansion at the sole nonzero entry of row 1, in column 4, gives sign $(-1)^{1+4}=-1$. |
| `I.40.5.expand2` | 47, Example 5, display following the addition of the third row to the second | Both prefactors retain that minus sign. Row addition does not change the determinant, and the next expansion is at position $(2,2)$, which introduces no further minus. |
| `I.40.5.product` | 47, Example 5, closing product | Negate the printed product. The remaining two-rowed determinant gives the last two factors as printed; it does not cancel the leading minus. For instance, setting the three parameters to 1 gives determinant $-3$, not $3$. |

The separator spacing in the two intermediate arrays on p. 44 and the stray-mark uncertainty recorded in the source comment on p. 40 have been left as supplied. No reading of the scan beyond the supplied transcription is claimed.

## Verification

The translation was read against the German page by page, checking the formulas in order, equation labels, page marks 39–48, braces, and LaTeX grouping by inspection. The page 39 opening remains a continuation of the preceding page.

`python chunks.py check de_I_039_048.tex en_I_039_048.tex` and compilation with `pdflatex` are both run on the receiving side. Neither was executed here.

## 03_GORDAN_I_049-058

The readings in the supplied German LaTeX are retained in the translation. The following notes identify the intended readings without altering the formulas.

| Statement ID | Printed page and location | Misprint and reason for the correction |
| --- | --- | --- |
| `I.42.p49.mixed-minor` | p. 49, continuation of no. 42, inline formula in the sentence preceding the author's footnote | Read \(A_{\substack{ir\\ks}}\) for \(A_{ir}\). Taking the minor belonging to \(a_{ik}\) in \(A_{rs}\) selects the terms of the original determinant containing both \(a_{rs}\) and \(a_{ik}\) and strips those two factors. This gives the second-order minor in the author's footnote. |
| `I.49.p54.A` | p. 54, no. 49, relation \((A)\) and its two arrays | The first equality should end at \((a_{ik}a_{rs}-a_{is}a_{rk})A_{\substack{ir\\ks}}\). The opposite signs of the two minors give this expression directly; multiplying again by the large determinant repeats the complementary factor already in the signed minor. In the first array, read \(a_{22}\) for \(a_{32}\) in the second row. In both arrays, read \(a_{i+1,2}\) for the second \(a_{i+1,1}\) in the row indexed by \(i+1\). Deleting rows and columns leaves the indices of retained entries unchanged. |
| `I.50.p56.factorization` | p. 56, no. 50, the three-part display following “represented by the expression” on p. 55 | The large determinant belongs after the final multiplication dot on the right-hand side of the equality, rather than before the equality sign. Expansion of the three-by-three determinant gives exactly the six terms in parentheses; the remaining factor is the complementary determinant multiplied by \((-1)^\nu\). In the first row of the large determinant, read \(a_{12}\) for \(a_{22}\), as the second entry shown is in row 1 and column 2. |

## Verification

- Manually compared the English prose and formulas against the German page by page. Reviewed formula order, labels, page marks 49–58, brace balance, and the LaTeX environments by inspection.
- The automated `chunks.py check` is run on the receiving side.
- Compilation with `pdflatex` is run on the receiving side.
- No external source was fetched.

## 04_GORDAN_I_059-068

The readings in the supplied German have been retained in the formulas. The footnotes give the proposed readings and the reasons for them. Locations are keyed to `CHECK_EVENTS.tsv`.

| Statement ID | Page and formula | Proposed reading and reason |
| --- | --- | --- |
| I.60.53.4 | p. 60, no. 53, condition on (4) | Read \(i\ne k\) for \(i\geqq k\). The ungrouped expansion (3) has both orders of every distinct pair. The terms to be grouped are the full summands, not the factors \(a_{2k}\) alone. After grouping, (5) keeps only \(k>i\). |
| I.61.54.complement | p. 61, no. 54, first display of the corresponding determinant | The ordering condition ends at \(\varrho_{n-3}\), not \(\varrho_3\): the list comprises the \(n-3\) columns other than \(i,k,r\). |
| I.61.54.grouped-sum | p. 61, no. 54, sum with the six-term coefficient | Read the limits as \(1\le i<k<r\le n\). The six permutations have already been combined in the coefficient. Reordering a triple multiplies that coefficient and its corresponding minor by the same sign, so summing over all ordered distinct triples would count each product six times. |
| I.62.55.expansion | p. 62, no. 55, final display for \(\Delta\) | The `i2` in the upper index list of \(A\) should be \(i_2\), as in the preceding definition. The terminal multiplication dot should be read as a full stop; there is no further factor. |
| I.65.60.matrix | p. 65, no. 60, block determinant for \(q=n-p\) | The first row should contain \(a_{1p}\) only once, immediately before \(a_{1,p+1}\). The left block has \(p\) columns and the right block \(n-p\). The comma after \(a_{p+1,p+1}\) should be omitted. |
| I.66.61.q | p. 66, no. 61, assumption on \(q\) | Read \(q=n-p-1\) for \(q=n-p+1\). The number of rows outside the zero block must be \(n-q=p+1\), not \(p-1\), for the stated choice of \(p\) rows from \(p+1\). The example has \(n=5\), \(p=2\), and \(q=2\). |
| I.68.62.3 | p. 68, no. 62, (3), last line | Read \(a_{21}a_{1k}A_{\substack{12\\k1}}\) for \(a_{21}a_{1,k-1}A_{\substack{12\\k1}}\). The \(a_{21}\)-term of \(A_{1k}\) in (2) is multiplied by \(a_{1k}\) in (1). |
| I.68.62.cofactor | p. 68, no. 62, identification following (5) | Read \(A_{\substack{1i\\1k}}\) for \(A_{\substack{1k\\1i}}\). The minor of \(a_{ik}\) in \(A_{11}\) omits row \(i\) and column \(k\), in addition to the first row and column. |
| I.68.62.rule | p. 68, no. 62, quoted rule | The same transposition of \(i\) and \(k\) recurs. The minor multiplied by \(a_{i1}a_{1k}\) is \(A_{\substack{1i\\1k}}\), as in (5). The footnote following (5) covers both occurrences. |

## Checks

- **Manual collation:** Pages 59–68 were read against the supplied German, including the sequence of formulas and page marks, the braces, and the LaTeX environments.
- **Final `chunks.py check`:** Run on the receiving side.
- **`pdflatex` compilation in the minimal wrapper:** Run on the receiving side.

No external sources were used.

## 05_GORDAN_I_069-078

The English text retains the source readings. The identifiers below match `CHECK_EVENTS.tsv`.

- **I.69.63.index-exclusion — p. 69, condition on the indices of the minor preceding (1).** The printed \(\varrho_n\) should refer to the whole list \(\varrho_1,\ldots,\varrho_{n-2}\). Deleting columns \(i,k\) leaves exactly \(n-2\) column indices, all different from \(i,k\).
- **I.71.65.intersection-term — p. 71, no. 65, first expansion formula.** The first term should be \(a_{44}A_{44}\), not \(a_{44}A_{\substack{44\\44}}\). The coefficient of \(a_{44}\) is the first-order minor: delete row 4 and column 4 and take the resulting determinant with the positive cofactor sign.
- **I.71.65.diagonal-limits — p. 71, no. 65, split into square and mixed terms.** The first sum has its limits reversed. Read \(\sum_{i=1}^{i=3}\) for \(\sum_{i=3}^{i=1}\). The equal-index pairs in the preceding sum are \((1,1),(2,2),(3,3)\), giving the three square terms displayed on p. 72.
- **I.71.65.sign-A41-43 — p. 71, no. 65, formula for \(A_{\substack{41\\43}}\).** The printed \((1-)^{\nu_5}\) should be \((-1)^{\nu_5}\). The two index reversals add 2 to \(4+1+4+3\), giving the printed exponent 14 and thus a positive sign.
- **I.72.66.first-mixed-group — p. 72, no. 66, evaluated expansion, first braced group.** Replace the \(y_2\) beside \(x_1\) by \(y_1\) in the prefactor and in the determinant multiplying \(b_3\). The prefactor uses columns 1 and 2 in the bordering rows (written transposed), and the \(b_3\) term uses rows 1 and 3 in the bordering columns. The respective factors are \(x_1y_2-x_2y_1\) and \(x_1y_3-x_3y_1\).
- **I.75.70.last-row — p. 75, no. 70, final item of the row-addition rule.** The listed coefficients multiply the first through the \(n\)th rows, respectively. For row \(2n\), add \(\sum_{j=1}^{n}b_{nj}R_j\), where \(R_j\) is row \(j\) of \(J\). The right block of the first \(n\) rows is the negative identity, so the \(j\)th multiple cancels \(b_{nj}\) in column \(n+j\).
- **I.78.74.minor-relation — p. 78, no. 74, relation cited from example 2.** Replace the first product by \((ab)_{12}(ab)_{34}\). The Laplace expansion along the first two rows of the determinant with rows \(a,b,a,b\) is twice the corrected left-hand side; the determinant is zero because its rows repeat. The corrected relation involves six distinct minors, not the four stated in the following prose. For \(a=(1,0,0,0)\), \(b=(0,1,0,1)\), the printed left-hand side is 1.

# Checks

The formulas, page marks, and LaTeX grouping were checked by reading against the German. The ordinal suffixes in `\text` were translated; those set in `\mathrm` on p. 77 remain part of the unchanged notation. The page 74 determinant has twelve columns, so the AMS matrix column limit is set locally to twelve at that display.

Both `chunks.py check` and the `pdflatex` compile are run on the receiving side.

## 06_GORDAN_I_079-088

The supplied German LaTeX is the authority for the displayed formulas. The corrections below are given in footnotes, not in the formulas themselves. No scan or other translation was consulted. Dotted abbreviations and irregular alignment in the supplied arrays have been retained; the note on the split entry on p. 82 identifies the intended entry without attributing the split to the original typesetting.

| Printed page and formula | Statement ID | Note and check |
| --- | --- | --- |
| 81, no. 77, matrix after row addition | `I.81.77.row-reduction` | In the last row of the left block, the second and last entries begin with \(a_{21}b_{\nu 1}\) and \(a_{\nu 1}b_{\nu 1}\), not with products involving \(b_{11}\). Applying the row operations in no. 77 gives the entry in row \(j\), column \(k\) of the lower left block as \(\sum_{\ell=1}^{n}a_{k\ell}b_{j\ell}\). Here \(j=\nu\). |
| 81, no. 77, expansion by the last \(n\) columns | `I.81.77.laplace-product` | The first entry in the fourth row of the second determinant ends with \(a_{1n}b_{4n}\), not \(a_{1n}b_{1n}\), by the same entry rule with \(j=4\), \(k=1\). |
| 81, no. 77, first formula for \(\bar\nu\) | `I.81.77.sign-sum` | The second bracket is \([(\nu+1)+(\nu+2)+\cdots+(\nu+n)]\). The two displayed adjacent factors should be added, not multiplied. Adding the selected row and column indices gives \(n(n+1)+n\nu\), as on the next line. |
| 82, no. 77, reduced formula for \(R\) | `I.82.77.reduced-R` | The end of the second entry in the last row has been split off in the array. The entire entry is \(a_{21}b_{\nu 1}+\cdots+a_{2n}b_{\nu n}\), the scalar product for \(j=\nu\), \(k=2\). |
| 82–83, no. 78, (A) and (C) | `I.82.78.A`, `I.83.78.C` | The summand number and the Laplace sign exponent are both denoted by \(\varrho\). With \(\varrho\) reserved for enumeration, the sign in (A) is \((-1)^{s_\varrho}\), where (C) gives \(s_\varrho=\nu(\nu+1)/2+\sum_{j=1}^{\nu}i_j\). The value in (C) is correct as a cofactor exponent. For instance, with \(\nu=2\) and \(n=4\), four selected row pairs give even exponents and two give odd exponents, whereas the six ordinal numbers divide equally by parity. |
| 82, no. 78, (B) | `I.82.78.B` | The first entry in the third row is \(a_{1i_3}\), not \(a_{1i_2}\). The first block of \(R\) is transposed, and every entry of its selected row \(i_3\) has second index \(i_3\). |
| 83, no. 79, array after interchanging columns, before (D) | `I.83.79.reordered-array` | In the first row of the lower block replace the later \(b_{1i_2}\) by \(b_{1i_3}\); in the second row replace the first \(b_{2i_{\nu+3}}\) by \(b_{2i_{\nu+2}}\). The column sequence is \(i_{\nu+1},\ldots,i_n,i_1,\ldots,i_\nu\). Read as an equality with the original \(D_\varrho^{(n)}\), the reordered array also needs the factor \((-1)^t\), with \(t=\sum_{j=1}^{n-\nu}(i_{\nu+j}-j)\) the number of crossings in bringing the selected columns first. This has the parity of \(\bar\nu\) on p. 84; the signed complementary determinant in (D) already accounts for it. |
| 84, no. 79, signed complementary determinant in (D) | `I.84.79.complement` | Its second row begins with \(b_{2i_1}\), not a repeated \(b_{2i_2}\). The columns are \(i_1,\ldots,i_\nu\), as shown in the subsequent formula for \(D_\varrho^{(n)}\). |
| 84, no. 79, first two-line formula for \(\bar\nu\) | `I.84.79.sign-bracket` | The last index sum opens with a square bracket and should close with one: \([i_{\nu+1}+i_{\nu+2}+\cdots+i_n]\). The next display confirms the grouping. |
| 84, no. 80, substitution in (A) | `I.84.80.substitution` | The first entry of the second row of the second determinant is again \(b_{2i_1}\), not \(b_{2i_2}\). The substitution uses the minor in the expression for \(D_\varrho^{(n)}\) immediately above (E). |
| 85, no. 80, first formula for \(\varrho+k\) | `I.85.80.exponent-sum` | The second sum uses \(i_{\nu+\varrho}\), not \(i_{r+\varrho}\). This is the sum of the complementary indices in (E). |
| 85, no. 80, second line of the aligned simplification of \(\varrho+k\) | `I.85.80.exponent-expansion` | The line should be \(\tfrac12(\nu^2+\nu+n^2+n+n^2-2\nu n+\nu^2+n-\nu)+n-\nu\). Expanding the three numerators over the common denominator \(2\) gives this line and then the third line as printed. The final parity is that of \(n(\nu+1)\). |
| 86, no. 81, sum of products of corresponding minors | `I.86.81.product-relation` | The second entry in the first row of the first minor is \(a_{1i_2}\), not \(a_{2i_2}\). This row is the restriction of row 1 to the selected columns, as in (F). |
| 87, no. 83, Example 1, first product in the sum | `I.87.83.example-1` | The second row of the left minor is \(a_1,a_2\), not \(b_1,b_2\). The first product uses columns 1 and 2 of each matrix, with the left minor taken from the matrix of the \(x\)'s and \(a\)'s. |
| 87, no. 83, Example 2, product determinant | `I.87.83.example-2` | In all three entries of the first column the first summand uses \(u_1\): the entries are \(u_1a_j+v_1b_j\) for \(j=1,2,3\). The corrected determinant still vanishes, as the addition of zero columns shows. |
| 88, no. 84, determinant equated to \(\sin^2 v\) | `I.88.84.cosine-determinant` | The intended determinant has \(1\) on the diagonal and \(\cos v\) off it. Direct evaluation in the printed order gives \(\cos^2 v-1=-\sin^2 v\); the intended order gives \(1-\cos^2 v=\sin^2 v\). |
| 88, no. 84, determinant in direction cosines | `I.88.84.expanded-determinant` | The upper right entry must end with the product \(\cos\gamma\cos\gamma_1\), not the sum \(\cos\gamma+\cos\gamma_1\). Both off-diagonal entries are the scalar product of the same two triples of direction cosines. With this reading the three squared minors give the final identity as printed. |

## Verification

The English was reread against the German page by page, including the formula sequence, equation labels, braces, alignment preambles, and the ten `\weberpage` marks from 79 through 88. The footnotes use `\ensuremath` for corrections, leaving the source formula sequence intact. The `\mathrm` ordinal suffixes remain in the notation as supplied. The wide `vmatrix` on p. 80 has a local allowance for eleven columns; its entries and alignment tokens are unchanged.

- `chunks.py check de_I_079_088.tex en_I_079_088.tex`: run on the receiving side; not executed here.
- `pdflatex` with the edition macros in a minimal wrapper: run on the receiving side; not executed here.

## 07_GORDAN_I_089-098

The formulas in the English text retain the supplied readings. The proposed corrections are given in footnotes, not substituted into the displays. The identifiers below refer to the checks in `CHECK_EVENTS.tsv`.

- **p. 89, no. 86, product array before (1) (`I.86.product-array`).** Multiplication of rows gives entry `(i,j)` as `\sum_{k=1}^{n}a_{ik}A_{jk}`. In the last row, the second entry should end in `a_{nn}A_{2n}`, not `a_{nn}A_{1n}`; the last diagonal entry should read `a_{n1}A_{n1}+\cdots+a_{nn}A_{nn}`. The same rule explains the isolated dot in the opening entry as an abbreviated ellipsis; its reading in the supplied text is retained.
- **p. 92, no. 88, entries selected for the rearrangement of `\Delta` (`I.88.selected-entries`).** Read `A_{i_\alpha k_\beta}` and `a_{i_\alpha k_\beta}`, with the two indices ranging independently from 1 to `\varrho`. The printed repeated index selects only `\varrho` entries, whereas the indicated block contains `\varrho^2`.
- **p. 96, nos. 91–92, product array and the displays defining `B` and `A` (`I.91.product-array`, `I.92.B-array`, `I.92.A-array`).** The definition of `c_{\varrho\sigma}` makes its first index a row of the first matrix. The displays place rows of the second matrix first in the indexing: the zero corner has `\nu` rows and `\mu` columns. In these three arrays read `c_{ji}` for `c_{ij}` throughout, for example `c_{\mu+1,1}` for `c_{1,\mu+1}`. This represents the transposed product array, whose determinant is unchanged. Its upper-right block is the transpose of the row products for `B`, and its lower-left block is the transpose of those for `A`.
- **p. 96, no. 92, index ranges of the entries of `A` and `B` (`I.92.A-range`, `I.92.B-range`).** The ranges begin at `\nu+1` for `\nu+\sigma` in `A` and at `\mu+1` for `\mu+\varrho` in `B`. The printed lower limits include the last original row rather than starting with the first appended row. In the product array's original indexing, the locally indexed entries of `A` and `B` in these formulas are `c_{\varrho,\nu+\sigma}` and `c_{\mu+\varrho,\sigma}`, respectively.
- **p. 98, no. 94, display defining `A` (`I.94.A-array`).** In row 3, column 2, read `a_{31}b_{v+2,1}` for `a_{32}b_{v+2,1}`. The two factors must share column index 1.
- **p. 98, no. 94, first display defining `A'` (`I.94.A-prime-array`).** In the final row, first column, read `a_{\mu i_1}\cdot b_{v+1,i_1}` with a single multiplication dot. Only that one product survives the specialization of the second matrix.

## Other retained readings

The asterisk on p. 91 is retained; no associated footnote text was supplied. The running head on p. 95 retains `\S.\,8.` as supplied. The uncertain readings on pp. 90 and 94 have not been changed. The math-mode ordinals set with `\mathrm` are retained as notation; ordinal suffixes set with `\text` are translated. No outside source was consulted.

## Validation

The English was read against the supplied German page by page, including the formulas, page marks, and LaTeX grouping. Both the `chunks.py` check and the `pdflatex` compilation are run on the receiving side.

## 08_GORDAN_I_099-108

The formulas are retained as supplied. The following corrections are given in footnotes, not substituted into the formulas.

| Statement ID | Location | Misprint and correction |
| --- | --- | --- |
| `I.99.D-mu-plus-1` | p. 104, no. 99, \(D^{(\mu+1)}\) | The internal comma after \(a_{n,\mu+1}\) is stray punctuation. Restricting the coefficient matrix to its last \(n-\mu\) rows and columns gives \(a_{n,\mu+1}\) alone in that position. |
| `I.100.IV` | pp. 104–105, no. 100, (IV) and its explanation | The first two displayed coefficients belong to \(x_\mu\) and \(x_{\mu+1}\), not to \(x_1\) and \(x_2\). The full linear combination has coefficient \(\sum_{i=\mu}^{n}a_{ij}A_{i\mu}\) on \(x_j\). This is \(D^{(\mu)}\) for \(j=\mu\), another vanishing maximal minor of (A) for \(j<\mu\), and a determinant with a repeated column for \(j>\mu\). Thus the coefficient identified as \(D^{(\mu)}\) in the argument is that of \(x_\mu\). |
| `I.101.B` | p. 106, no. 101, (B) | The last row is out of alignment in the supplied formula. Only the first row of (A) is replaced, so the last row should keep the alignment of (A). One ellipsis cell before \(a_{n\mu}\) should be dropped, and the final ellipsis and \(a_{nn}\) should occupy separate cells. |
| `I.102.counts` | p. 106, no. 102, introductory paragraph before (VI) | The paragraph mixes the convention of no. 101, where \(\mu\) counts discarded equations and free variables, with the new convention, where \(\mu\) counts the equations retained. In the new convention it should refer to \(\mu\) equations in \(n\) unknowns \(x_1,\ldots,x_n\). This agrees with the stated first case and (VI). |
| `I.103.last-equation` | p. 107, no. 103, final equation labelled `(n)` and the count immediately following it | There are \(n-1\) equations, indexed by the first \(n-1\) columns, so the last label and the count should both be \(n-1\). For the subsequent proportionality argument one first chooses a nonzero signed minor and relabels the columns and unknowns, if necessary, to make it \(p_n\). |

## Features retained from the supplied text

- The opening clause about the minors is repeated across the p. 103–104 boundary in the transcription; both occurrences are retained.
- The supplied mark `(II) $(\overline{\mathrm{III}})$` is retained on p. 105. The equation displayed there is the first equation of (III); the source comment already records the apparent correction to the reference.
- The ordinal suffix in `\mathrm{ten}` in the theorem of no. 101 is part of the literal math transcription and is retained. Ordinal suffixes inside `\text{...}` are translated.
- In no. 104, Example 1, the parenthesized pairs in the shorter proportion denote determinants by their diagonal terms; they are not ordinary products.
- The Part II opening and the beginnings of nos. 96–97 lie in the unmarked material between `\weberpage{100}` and `\weberpage{102}`. No page command has been inserted.

## Verification

The English was reviewed against the supplied German page by page, with formulas, labels, page marks, braces, and LaTeX structure checked by reading. Both `python chunks.py check de_I_099_108.tex en_I_099_108.tex` and the `pdflatex` compilation are run on the receiving side.

## 09_GORDAN_I_109-118

The printed readings remain in the translation. The IDs below identify the corresponding checks in `CHECK_EVENTS.tsv`; suffixes locate unnumbered displays or remarks within a numbered passage.

| Statement ID | Printed page and locus | Misprint and reason for the correction |
| --- | --- | --- |
| `I.105.II` | 110, sentence following (II) and introducing matrix (2) | The first reference to “matrix (2)” should be “matrix (1).” The \(b\)-entries in (II) come from the solution matrix (1); the \(a\)-entries come from the coefficient matrix of (I), identified in the display as (2). |
| `I.106.A` | 112, description of \(B_{\mu+k}\) following (A) | The suppressed columns should be the first \(\mu-1\) and column \(\mu+k\), not the first \(n-1\) and column \(n+k\). The system used for (A) has columns \(\mu,\ldots,n\), from which the column indexed by \(\mu+k\) is omitted to form the signed minor. Equivalently, the suppressed columns are precisely those used in \(A_{\mu+k}\). |
| `I.108.4-row` | 113, row appended to (1) to form (4) | The third entry should be \(b_3\), not a repetition of \(b_2\). The solution row in (3) and the last row of (4) both give \(b_3\) in that position. |
| `I.108.D-minors` | 114, column ranges in the identity for the minors of \(D\) | The upper limits should be \(\nu\) for \(i\) and \(\nu+1\) for \(k\), taking \(i<k\). The two column indices are relative to \(D\), which has \(\nu+1\) columns, rather than to the full matrix (4). |
| `I.108.theorem` | 114, theorem at the end of no. 108 | The theorem should refer to the rows of matrix (1), not of matrix (2), in no. 105. The chosen independent solutions are the rows of (1); (2) contains the coefficients. |
| `I.109.IIIa-y` | 115, the analogue of (IIIa) for system (II) | The term \(y_1q_{11}\) should be \(y_2q_{12}\). Expanding the determinant (III) with the second solution substituted for the first gives \(y_2q_{12}+y_3q_{13}+y_4q_{14}=0\). |
| `I.109.complements` | 116, last of the three relations with \(\varrho\) | The last relation should be \(\varrho q_{34}=p_{12}\), not \(\varrho q_{34}=p_{14}\). Columns 1 and 2 complement columns 3 and 4; the permutation \((3,4,1,2)\) is even. |
| `I.110.complements` | 116, last of the six relations with \(\sigma\) | The last relation should be \(\sigma q_{34}=\bar p_{12}\), not \(\sigma q_{34}=\bar p_{14}\). Replacing the second solution row by \(z\) leaves the complementary column choice and its sign unchanged. |
| `I.111.coefficient-matrix` | 117, last column of the matrix in no. 111 | The third row should end with \(a_{3,n+1}\), not \(a_{3,n-1}\); the final entry \(a_{nn+1}\) lacks the comma of \(a_{n,n+1}\). Both entries are constant terms, as shown in the equations immediately above. |
| `I.111.ratio` | 118, first display continuing no. 111 | The right-hand side of \(x_k/x_{n+1}=y\) should be \(y_k\), by the substitution defining \(y_k\) on p. 117 and by the indexed solution in the next display. |

## Verification

The translation was reviewed page by page. The formula sequence, equation labels, all ten `\weberpage` marks, brace balance, and LaTeX structure were checked by reading against the German. The translator's notes use `\ensuremath` for their inline mathematics, leaving the source formula sequence intact.

Both `python chunks.py check de_I_109_118.tex en_I_109_118.tex` and the `pdflatex` compilation in the minimal wrapper are run on the receiving side; neither was executed here.

## 10_GORDAN_I_119-128

The formulas are retained as transcribed. The following readings are given in translator's footnotes rather than substituted into the text.

| Printed page and location | Reading and reason | Check-event ID |
| --- | --- | --- |
| 119, example 2, displayed determinant for \(p_4\) | The second-row, third-column entry should be \(+7\), as in the coefficient matrix. With \(-7\) the signed determinant is \(-196\); with \(+7\) it is the stated \(-28\). | `I.119.ex2.p4` |
| 119, example 3, value of \(p_2\) | Read \(80\) for \(-80\). The unsigned determinant is \(-80\), to which the second-column deletion sign must be applied. | `I.119.ex3.p2` |
| 119–120, example 4, third equation and matrix; the display \(p_1=p_2=p_3=0\) | Read \(+7\) for \(-7\) in both the third equation and the corresponding matrix entry. The combination of the first two left-hand sides with multipliers \(-5\) and \(3\) has constant term \(+7\). With the displayed \(-7\), the three signed minors are \(168,-280,224\), not zero. | `I.119-120.ex4.third-equation`; `I.120.ex4.p1-p3` |
| 122, no. 116 (2) and the sentence following it | Omit the external \((-1)^{i+k}\): expansion of the replacement Jacobian already contributes that sign. In the matrix of differential quotients it is row \(i\), not column \(i\), that has a single nonzero entry, in column \(k\). | `I.122.116.2` |
| 122, no. 116, second-order minor | Omit the external \((-1)^v\). Expansion along the two replacement rows already gives the signed complementary determinant. | `I.122.116.second-order-minor` |
| 123, no. 117, expanded determinant in the proof of (1) | In the last summand of the second-row, first-column entry, \(\partial z_2/\partial y^n\) should be \(\partial z_2/\partial y_n\). The transcription's uncertainty about the printed superscript is retained. | `I.123.117.expanded-product` |
| 124, no. 117, substitution before (2) | The replacement for \(y_i\) is \(f_i(x)\), not \(f_1(x)\). | `I.124.117.y-substitution` |
| 124, no. 118, inverse functions | The unindexed \(\varphi\) should be \(\varphi_i\), the \(i\)-th component of the inverse. | `I.124.118.inverse` |
| 125, first no. 119, equation (3) | Read \(A_{ki}\) for \(A_{ik}\). The differentiated element is in row \(k\), column \(i\), and the quotient below (3) uses \(A_{ki}\). | `I.125.119-inverse.3` |
| 126, second no. 119, formula (I), third Jacobian | The lower row, transcribed as \(x_1,x_2,x_3\), should read \(y_1,y_2,x_3\). The first two quantities are held fixed, as in system (2) and the first factor of (a). The source comment about the faint marks is retained. | `I.126.119-product.I` |
| 127, second no. 119, general form of (3) | The omitted intermediate factors, if any, go between the factor replacing \(x_{n-2}\) and the last factor. The penultimate entry of the last denominator should explicitly be \(x_{n-1}\), in agreement with its numerator. These readings follow from the successive intermediate lists in the product theorem. | `I.127.119-product.general` |
| 127, no. 120, display before the theorem | Omit the alternating sign marks: the derivative with respect to a determinant entry is its signed minor in the convention of no. 116 (1). It is these signed minors that give the cancellation in the proof. | `I.127.120.cofactor-display` |
| 127, no. 120, symbolic sum in Gordan's footnote | The displayed exponent on \(b_x\) should be \(m-1\), not \(n-1\), because the displayed term differentiates the power of \(a_x\), not that of \(b_x\). | `I.127.120.symbolic-proof` |
| 127–128, no. 120, opening sentence of the direct proof | Read \(A_{ki}\) for \(A_{ik}\) in the description of the minor to be differentiated. The row \(k\) is fixed and the column \(i\) varies. | `I.127-128.120.proof-index` |

The repeated no. 119 on pp. 124–125 is retained. The ordinal suffixes set with `\mathrm` on pp. 127–128 are retained as part of the literal math strings; the suffixes set with `\text` are translated. The twelve-column matrix on p. 122 has a local `MaxMatrixCols` adjustment outside the formula.

## Validation

The formula sequence, page marks, braces, and LaTeX structure were checked by reading. No outside source or translation was consulted.

- `python chunks.py check de_I_119_128.tex en_I_119_128.tex` is run on the receiving side.
- `pdflatex` compilation with the wrapper is run on the receiving side.

## 11_GORDAN_I_129-138

The supplied formula readings are retained in the translation; the proposed readings appear in footnotes. The IDs below identify the corresponding checks in `CHECK_EVENTS.tsv`.

| Statement ID | Printed page and locus | Proposed reading and reason |
| --- | --- | --- |
| `I.129.122.reference` | 129, no. 122, reference following the derivative with respect to `y_1` | Read “relation (2)” for “relation (1)”: (2) defines `Theta` as `y_1` minus a function of the other `y`'s, giving the stated derivative. |
| `I.131.125.cramer`; `I.131.125.relation` | 131, no. 125, Cramer expansion and ensuing linear relation | With the coefficient equations as displayed, both sums require the cofactors of `a_{1i}, ..., a_{ni}`, i.e. `A_{1i}, ..., A_{ni}` when indexed by their entries. These are the entries in the column replaced for `x_i`; the ensuing relation comes from the same expansion when `p_{n+1}` vanishes. |
| `I.134.128.1.B1` | 134, no. 128, coefficient formula following (1) | Read `m-n` for the degree index `n-m` above `B_1`: `B_1=-q/c_1` has the degree of `q`. |
| `I.135.128.3.B3` | 135, no. 128, coefficient formula following the continuation of (3) | Read `m-n+2` for the index `2` above `B_3`, and `m-n` for the final index `n-m` above `q`. In `(B_1-q_2 B_2)/c_3` the term `q_2 B_2` has degree `m-n+2`, higher than that of `B_1`; `q` remains the initial quotient. |
| `I.135.129.II.remainder` | 135, no. 129, prose immediately after (II) | Restore the subscript `\mu` on the `f` in the product with `D_{n-\mu}`: the product in (II) contains the remainder, not the original function. |
| `I.136.129.nonzero`; `I.136.129.product` | 136, no. 129, alternative to a vanishing denominator | The alternative is `D_{n-\mu}\ne 0`; the product to determine is `D_{n-\mu}\cdot f_\mu`, as in (II). |
| `I.136.129.range`; `I.136.129.conditions` | 136, no. 129, last vanishing and first nonvanishing denominators; displayed vanishing conditions | Read `D_{\nu-1}` for the last vanishing denominator, `D_\nu` for the first nonvanishing denominator, and end the displayed conditions with `D_{\nu-1}=0`. The pair in (II) is `D_{n-\mu}, f_\mu`, and substituting `\mu=n-\nu` gives `D_\nu, f_{n-\nu}`. There are precisely `\nu` indices from `0` through `\nu-1`. |
| `I.136.130.Bn` | 136, no. 130, expansion of `B_n` | The constant term is `q_{m-1}`, not `q_{n-1}`: the coefficient index runs from `0` to `m-1` as the exponent runs from `m-1` down to `0`. |
| `I.137.130.II` | 137, no. 130, system (II), third equation | Read `b_0 q_2` for `b_2 q_2`. The third equation compares coefficients of `x^{m+n-3}`, which gives the terms `b_2 q_0 + b_1 q_1 + b_0 q_2` from the product `B_n\varphi`. |
| `I.138.130.D0` | 138, no. 130, transposed determinant, third displayed `b`-row | Read the bare `b` as `b_n`: the row is a shift of the preceding coefficient row, not a change of its coefficients. |
| `I.138.131.weights` | 138, no. 131, multipliers for the first two columns | Read `x^{m+n-1}` and `x^{m+n-2}` for `x^{n-m-1}` and `x^{n-m-2}`. With these weights, the displayed first-row last entry is `x^{n-1}f(x)`, and the `b`-block begins with `x^{m-1}\varphi(x)` in the last column. |
| `I.138.131.last-display` | 138, no. 131, final determinant, second row of each block | The rows should begin `0, a_0, a_1, ...` and `0, b_0, b_1, ...`, respectively, because the operation changes only the last column. |

The comparative phrase `also vorhin` in the prose on p. 135 is read as `als vorhin`. The degree markings and the ordinal suffix in `\mu^{\mathrm{ten}}` are retained as formula notation. The approximate blank-cell layouts flagged in the supplied transcription on pp. 137–138 are retained; no changes to their spacing or alignment are inferred from the schematic displays.

## Verification

The translation was compared with the supplied German by hand, page by page, including formula order, numbered labels, page marks, brace balance, and LaTeX environments. The `chunks.py check` command and the `pdflatex` compilation are both run on the receiving side. No external source was used.

## 12_GORDAN_I_139-148

The text retains the printed readings. The proposed corrections are given in translator's footnotes and indexed below by printed page. Formula numbers are local to the numbered paragraph.

| Page | Statement ID | Locus and corrected reading |
| --- | --- | --- |
| 139 | `I.p139.expansion` | In the expansion by the last column, the degree marker on \(\varphi\) should be \(n\), not \(m\), as in the equivalent expression immediately below. |
| 139 | `I.132.I` | In the second equation use \(b_0q_1\), not \(b_1q_1\). The rows starting with \(a_mp_0\) and \(a_mp_1\) have final \(q\)-terms \(b_2q_{m-2}\) and \(b_3q_{m-2}\), respectively. In the last row the \(q\)-subscripts are \(m-4,m-3,m-2\), not \(n-4,n-3,n-2\). These readings come from the coefficients of \(B_{n-1}\varphi\) in (II). |
| 140 | `I.132.2` | In (2), the last term is \(b_{n-1}q_{m-2}\), from the coefficient of \(x\) in \(\varphi\) times the constant term in \(B_{n-1}\). |
| 140 | `I.132.3` | In (3), the last term is \(b_nq_{m-2}\), the product of the constant terms of \(\varphi\) and \(B_{n-1}\). |
| 141 | `I.p141.D1-cleared-identity` | The \(B_{n-1}\) multiplying \(\varphi\) in the identity after clearing \(D_1\) needs a bar, just as \(A_{n-1}\) does. |
| 141 | `I.134.III` | In (III), the degree marker `.2` should be \(2\), the degree of \(x^2+rx+s\). |
| 141 | `I.134.coefficient-range` | The comparison starts at \(x^{m+n-3},x^{m+n-4},\ldots\), not \(x^{m+n-1},x^{m+n-2},\ldots\). The two products in (III) have degree at most \(m+n-3\). |
| 141 | `I.134.1` | The last homogeneous equation sets the coefficient of \(x^3\) equal to zero. The four \(a\)-terms have \(p\)-subscripts \(n-6,n-5,n-4,n-3\), in order against \(a_m,a_{m-1},a_{m-2},a_{m-3}\); the four \(b\)-terms have \(q\)-subscripts \(m-6,m-5,m-4,m-3\), against \(b_n,b_{n-1},b_{n-2},b_{n-3}\). Out-of-range terms are omitted. |
| 141 | `I.134.2` | The coefficient of \(x^2\), set equal to one in (2), has three \(a\)-terms with \(p\)-subscripts \(n-5,n-4,n-3\), and three \(b\)-terms with \(q\)-subscripts \(m-5,m-4,m-3\), in descending order of the \(a\)- and \(b\)-indices from \(m\) and \(n\). Out-of-range terms are omitted. |
| 142 | `I.134.D2-system` | The reference in the sentence introducing \(D_2\) should be to the combined system (1), (2), not to (1) alone. Only the combined system is square. |
| 142 | `I.135.D0-D3-criterion` | The criterion for a cubic common factor calls \(D_0,D_1,D_2\) “remainders” where it should call them “determinants.” The remainder polynomials have separate \(f\)-notation. |
| 143 | `I.136.coefficient-range` | In the first coefficient comparison, the lowest exponent should be \(\varrho+1\). The coefficient of \(x^\varrho\) gives the separate equation added in the next sentence. |
| 144 | `I.137.D1-identity` | In the identity for \(x+r\), the constants printed \(a^4,b_4\) should read \(a_4,b_3\), respectively, as in the two given polynomials. |
| 144 | `I.137.D1-determinant` | In \(D_1\), the entry in row 3, column 5 is \(0\), not \(b_4\). This follows both from deletion in \(D_0\) and from the absence of \(q_0\) in the last equation. |
| 144 | `I.137.D2-identity` | The quartic's multiplier in the identity giving \(D_2\) is \(p_0\), not \(p_0x\). Formula (III) gives the degree bound \(n-3=0\) for this multiplier, and the displayed coefficient system uses a constant multiplier. |
| 145 | `I.137.D2-numerators` | In the numerator for \(p_0\) use \(b_0\) in row 2, column 3; in that for \(q_1\) use \(1\) in row 3, column 3. Replacing a single column by the right-hand side \((0,0,1)^{\mathsf T}\) gives the corrected numerators \(b_0^2\) and \(a_0b_1-a_1b_0\), respectively. The numerator for \(q_0\) is correct as printed. |
| 146 | `I.139.row-permutation` | After moving rows \(n+1,\ldots,n+m\) to the front, append the original first \(n\) rows, not the first \(m\). The displayed permutation and sign formula agree with the corrected instruction. |
| 147 | `I.141.scaled-determinant` | In the scaled determinant, row 2 contains \(\lambda^{m-1}a_1\) after \(\lambda^m a_0\), and the bottom-right entry is \(\lambda^0b_n\), not \(\lambda_0b_n\). The second row repeats the first with a shift, and the constant coefficient is unchanged. |
| 148 | `I.142.phi-equation` | The term printed \(b_2x_2^{n-2}\) should be \(b_2x_1^{n-2}\), since the equation is arranged in powers of \(x_1\). |

## LaTeX and verification

The five ordinal endings coded as `\mathrm{ten}` on p. 143 retain their source tokens for the formula comparison. A local definition renders those endings as `th` without changing the formula source or affecting later pages. Translator's footnotes use `\ensuremath` for their separate mathematical explanations.

The formulas, page marks, braces, and LaTeX structure were checked by reading against the supplied German. Both `python chunks.py check de_I_139_148.tex en_I_139_148.tex` and the `pdflatex` wrapper compilation are run on the receiving side; neither was executed in this response.

## 13_GORDAN_I_149-158

The source formulas are retained in the translation. Corrections are given in footnotes, not substituted into the text or displays. Statement IDs below identify the corresponding entries in `CHECK_EVENTS.tsv`.

| Page | Statement ID | Formula or passage | Corrected reading and reason |
| --- | --- | --- | --- |
| 150 | `I.145.psi` | Definition of \(\psi\) | Read \(\psi=c_0x^q+c_1x^{q-1}+\cdots+c_q\). The theorem specifies degree \(q\); the \(q=1\) example uses \(c_0x+c_1\). |
| 151 | `I.145.z1` | First numerator entry | Read \(a_1\xi_3\) in place of \(\alpha_1\xi_3\). Multiplying the term \(a_1x^2\) of \(f\) by \(x\) gives \(a_1x^3\). |
| 151 | `I.145.eta` | Denominator entries \(\eta_3,\eta_5\) | Read \(\eta_3=b_0\xi_4+b_1\xi_3+b_2\xi_2\) and \(\eta_5=b_0\xi_2+b_1\xi_1+b_2\xi_0\). Their defining polynomials are \(x^2\varphi\) and \(\varphi\). With these readings and the correction to \(z_1\), one obtains \(z_1=\eta_1+c_0\eta_3+c_1\eta_4\), as required by the printed first row of partial differential quotients. |
| 152 | `I.147.shift-f` | Expansion of \(f(x+u)\) | Read \(a_m\) for \(a^m\); this is the coefficient of the zeroth power of \(x+u\). |
| 153 | `I.147.3` | No. 147, (3) | Read \(R_{f,\varphi}=R_{x^n\varphi(1/x),\,x^mf(1/x)}\), the order also given for no. 140 in the supplied contents. Reversing all rows and all columns of the Sylvester matrix gives this form and preserves the determinant. If the original order of the two arguments is kept, the powers must still match the respective degrees and a factor \((-1)^{mn}\) is needed. |
| 153 | `I.147.invariant` | Transformed arguments in the definition of an invariant | Both homogenized forms must receive both arguments: \(F(L,M)\) and \(\Phi(L,M)\), where \(L=\alpha_1\xi+\alpha_2\eta\) and \(M=\beta_1\xi+\beta_2\eta\). The two linear expressions printed separately are the components of the single substitution with determinant \(\Delta\). |
| 154 | `I.149.cubic` | Constant term of the cubic | Read \(a_3\) for \(a^3\), consistently with the coefficient sequence and the displayed \(y_1,y_2\). |
| 154 | `I.149.elimination` | List of quantities to be eliminated | Read \(\xi_4,\xi_3,\xi_2\), not \(\xi_1,\xi_3,\xi_2\). The leading terms of \(y_3,y_4,y_5\) involve these three quantities in order. |
| 155 | `I.149.3` | No. 149, (3), coefficient of \(\xi_1\) | Read \(-b_0b_1(b_0a_2)\) in place of \(-b_0b_1(b_0b_2)\). If \(C=b_0(b_0a_2)-b_1(b_0a_1)\) and \(D=b_0^2a_3-b_2(b_0a_1)\), subtracting \(Cy_5/b_0^3\) from \(f_2\) gives \(\bigl[(b_0D-b_1C)\xi_1-b_2C\xi_0\bigr]/b_0^3\). The corrected term comes from \(-b_1C\). |
| 155 | `I.149.4` | No. 149, (4), coefficient of \(\xi_1\) | Read a single minus before \(b_0b_1(b_0a_2)\). Back-substitution adds the quotient multiples of \(y_3,y_4,y_5\) and leaves the remainder just computed for (3), with the same sign. |
| 155 | `I.149.resultant` | Upper right entry of the two-rowed determinant | Read \(-[b_2b_0(b_0a_2)-b_2b_1(b_0a_1)]\). Differentiating (4) with respect to \(\xi_0\) at fixed \(y_3,y_4,y_5\) gives \(-b_2C/b_0^3\), with \(C\) as above. |
| 155 | `I.149.7` | No. 149, (7), constant term of \(p_2(x)\) | Read \((b_0a_1)/b_0^2\), not \((b_0a_1)/b_0\). The substitution \(y_5\mapsto\varphi\) carries over its coefficient from (5) unchanged. |
| 156 | `I.149.remainders` | List of dividends in the generalization of no. 149 | Insert an ellipsis before \(x^0f\). The \(n\) remainders correspond to all the powers from \(n-1\) down to \(0\), as in no. 148 (I). |
| 156 | `I.150.A-polynomials` | Definition of \(A_{n-2}\) | Read \(a_0x^{n-2}\) for \(a^0x^{n-2}\). The leading coefficient of each \(A_j\) is \(a_0\). |
| 157 | `I.150.Bprime` | Expanded determinant \(B'\) | The upper left block ends on the diagonal with \(-b_0\), and \(a_1,a_0\) occupy the last two positions of the last row of the upper right block. The second row of the lower right block starts \(0,1,0,\ldots\). Differentiating \(A_j\varphi-B_jf\) gives the two lower triangular upper blocks; the repeated variables of the lower numerator give the identity block. |
| 157 | `I.150.Bprime-Laplace` | First factor in the Laplace expansion | Read \(-b_{n-2}\) for \(-b^{n-2}\) and \(-b_0\) for the final \(b_0\); this factor is the upper left block of \(B'\). Its determinant is \((-1)^n b_0^n\), as printed at the end of the display. |
| 157 | `I.150.A-value` | Value of \(A\) in the equal-degree case | Read \(A=(-1)^{n^2}b_0^n=(-1)^nb_0^n\). Substitution of \(m=n\) in the value from no. 148 supplies the missing exponent. |
| 158 | `I.150.reversed` | Jacobian after suppressing the repeated entries | Read \((a_0x+a_1)\varphi-(b_0x+b_1)f\) in the second numerator position and \(x^0\) in the first denominator position. Omit the sign prefactor: both lists have been reversed from the preceding display, with one factor \((-1)^{n(n-1)/2}\) per reversal. |
| 158 | `I.150.I` | No. 150, (I), prefactor of the coefficient determinant | Omit \((-1)^{n(n-1)/2}\) here too; the entries are already in the two increasing orders of the preceding Jacobian. For \(f=x^2-1\) and \(\varphi=x^2-4\), the array is diagonal with entries \(-3,-3\), and the resultant is \(9\), not \(-9\). The printed \(n=5\) example is unaffected. |

The colon in the successive divisions in no. 149 is retained as quotient-and-remainder notation: for instance, (1) is used as \(y_1=(a_0/b_0)y_3+f_1\), not as a literal identity between \(y_1/y_3\) and \(a_0/b_0+f_1\).

## Checks

- The English was read against the German page by page, checking the formulas, equation numbers, page marks 149–158, and the balance and syntax of the LaTeX groups and environments. The ordinal in `\text{ten}` is translated; corrective mathematics is confined to the notes.
- Final `python chunks.py check de_I_149_158.tex en_I_149_158.tex`: run on the receiving side.
- `pdflatex` compilation in the minimal wrapper: run on the receiving side.

No external sources were consulted.

## 14_GORDAN_I_159-168

The mathematical readings below are given in footnotes; the formulas in the translated body retain the supplied transcription. The identifiers also appear in `CHECK_EVENTS.tsv`.

| Statement ID | Printed page and locus | Reading and reason |
| --- | --- | --- |
| I.151.p159.matrix | 159, array of the \(n^2\) entries | The second entry of the last row is \(c_{n-1,1}\), not \(c_{n-2,0}\). Both the preceding rows and the subsequent expansion fix the row and column positions. |
| I.151.p159.quotient | 159, second divided-difference display | Read \(a_0x^{n-1}\), not \(a_0x_{n-1}\), in the coefficient of \(y^0\) in the first row. In the divided difference of \(y^n\) and \(x^n\), the term independent of \(y\) is \(x^{n-1}\). |
| I.151.I | 159, expansion ending in (I), compared with (II) on 160 | The divisor must be \(x-y\) to give the coefficients of (II)–(IV) and no. 152. The \(d_{01}\) term of the numerator contains \(x^{n-1}y^{n-1}(x-y)\), which fixes the sign. The second parenthesis in the expanded sum multiplies \(y^{n-2}\), not \(x^{n-2}\). A literal abbreviation of the displayed grouping uses \(x^{n-\sigma-1}y^{n-\varrho-1}\) with \(c_{\varrho\sigma}\); the printed exchange of the indices gives the same polynomial because the quotient is symmetric in \(x,y\). |
| I.151.III | 160, (III) | With the convention of (II), the correct lower and upper limits are \(\max(0,\varrho-\sigma)\) and \(\min(\varrho,n-1-\sigma)\). Substitution of \(i=\varrho-\lambda\), \(k=\sigma+\lambda+1\) into the original restrictions \(0\le\lambda\le k-i-1\), \(0\le i<k\le n\) gives these limits. |
| I.151.IV | 160, (IV) | Both entries are \(\sum_{j=0}^{\min(r,n-1-s)}d_{r-j,s+1+j}\), where \(r=\min(\varrho,\sigma)\) and \(s=\max(\varrho,\sigma)\). This is (III) with the corrected bounds and the index shifted. The printed stopping points do not in general yield the coefficients; the corrected expression also makes the symmetry explicit. |
| I.152.p161.J | 161, sixth-degree example, second numerator entry | Read \(b_0x+b_1\), not \(b_0x-b_1\). The divided difference on p. 159 gives the plus sign, which cancels the term of degree six when the entry is expanded. The ellipsis in the ragged numerator row stands for omitted intermediate entries; the layout is retained. |
| I.152.p161.bounds | 161, display of identities and bounds for \(d_{ik}\) | The bound is \(i,k\le 6\), not \(i,k\le \sigma\). The coefficient lists have indices 0 through 6; \(c_{00}=d_{01}\) already contradicts the printed bound. |
| I.152.p161.series | 161, series immediately before the coefficient table | For \(\varrho\ge\sigma\), the reduced series is \(\sum_{j=0}^{\min(\sigma,5-\varrho)}d_{\sigma-j,\varrho+1+j}\). The printed endpoint \(d_{\sigma,\varrho+1}\) is its first term; the preceding terms of the printed series cancel by antisymmetry. Continuing to the corrected limit reproduces the entries of the table. |
| I.153.p162.B | 162, denominator of \(B\) | The first group ends at \(x^q\), not \(x^m\). The first group comprises \(m+p\) successive powers starting at \(x^{m+p+q-1}\), and its final numerator entry \(x^0\psi\) has leading term \(c_0x^q\). |
| I.154.II | 164, (II), first row of \(\varphi\)-coefficients | The mathematical entry is \(b_p\). The supplied transcription is uncertain about the nature of the superscript mark in \(b_p^*\); it is retained without treating it as part of the coefficient. |
| I.155.1.p164.f | 164, example 1, definition of \(f\) | Read \(a_2x\) for the linear term, as the expressions for \(y_1\) and \(y_2\) confirm. |
| I.155.1.p165.y6 | 165, quotient and remainder in \(y_6\) | Division by \(c_0x+c_1\) gives \(e_{12}=(a_1c_0-a_0c_1)/c_0^2\) and \(e_{13}=(c_0^2a_2-c_0a_1c_1+a_0c_1^2)/c_0^3\). In \(e_{14}=f(-c_1/c_0)\) the first numerator term is \(a_3c_0^3\), not \(a^3c_0^3\). |
| I.155.1.p165.variables | 165, list of quantities for differentiation | The third quantity is \(x^2\psi\), not \(x^2\varphi\). The denominator on p. 164 specifies the list. |
| I.155.1.p165.R | 165, expansion of \(R_{f,\psi}\) | The cofactor of \(a_2\) is \(c_0^2c_1\), giving \(+c_0^2a_2c_1\) for the third term. |
| I.155.2.p166.constant | 166, opening sentence of example 2 | The constant is \(\psi=\lambda\), with \(\varphi\) arbitrary. This substitution in the multiplicative formula gives the scaling law displayed in the example. |
| I.156.p166-167.bound | 166–167, choice of test point and endpoint substitutions | The text changes from \(\xi_1>\Sigma a_g\) to evaluation at \(\pm\Sigma a_g\). A consistent choice is \(t=\xi_1>\max(1,\Sigma a_g)\) and endpoints \(\pm t\): the absolute value of the lower-degree terms at either endpoint is at most \((\Sigma a_g)t^{n-1}<t^n\). If the sum includes the leading 1, the original endpoints themselves give the required signs: the lower-degree coefficient sum is then \(\Sigma a_g-1\). |
| I.158.p168.induction | 168, first alternative for a more readily solvable degree | Write \(2^\varrho\nu'\), where \(\nu'\) is an arbitrary positive odd part, to distinguish it from the fixed \(\nu\) in the degree of the equation under consideration. The comparison of degrees six and four shows that equality of their odd parts is not required. |
| I.159.p168.product | 168, product after the supposition of a real factor | The degree labels on the factors cannot denote exponentiation. The ordinary product is \(f=\varphi(x)\psi(x)\), with degrees \(n_1,n_2\), in agreement with the next equality \(n=n_1+n_2\). |

On p. 160 the sums with \(\lambda=k-i-1\) above the start of the descent in the printed notation are read as running through \(k-i-1,k-i-2,\ldots,0\). The ordinal in `$m^{\mathrm{ten}}$` is retained as part of the literal formula on that page; the ordinal words in `\text{...}` on p. 166 are translated.

## Verification

The English was checked against the German page by page, including the formula sequence, the `\weberpage` marks 159–168, brace balance, and LaTeX environments. The automated command `python chunks.py check de_I_159_168.tex en_I_159_168.tex` and the `pdflatex` compilation in a wrapper are both run on the receiving side; neither was run in this Batch response. No additional source was fetched.

## 15_GORDAN_I_169-178

The printed readings are retained in the LaTeX. The footnotes give the following corrections or clarifications.

| Printed page | Statement ID and location | Printed reading and correction |
| --- | --- | --- |
| 171 | `I.161.phi-expansion`, expansion of \(\Phi\) in no. 161 | The leading term is printed as \(x^{n-1}\). It should be \(nx^{n-1}\): the degree-\(n\) term of \(f\) contributes \(2nu x^{n-1}\) to the difference before division by \(2u\). |
| 171 | `I.161.q-degrees`, sentence following the expansion of \(\Phi\) | The degrees assigned to the \(q_j\) are upper bounds, not exact degrees in general. In particular, an odd \(j\) gives degree at most \(j-1\), since every coefficient of the centered difference quotient contains only even powers of \(u\). |
| 171 | `I.161.degree-display`, resultant degree | The terminal centered dot in \(n(n-1)\cdot\) is read as a full stop. There is no further factor; \(n(n-1)\) is the degree before the change of variable that halves it. |
| 171 | `I.161.quadratic`, sentence giving \(v=\sqrt{w}\) | Read “the equation \(u^2=w\) is quadratic in \(u\)” for a fixed root \(w\) of the resultant in the reduced variable. The resultant \(P_{(u)}\) is a polynomial in \(u^2\), not in general of degree two in \(u\). |
| 175–176 | `I.164.diff`, `I.164.1`, `I.164.2`, `I.164.ratio`, differentiated display, (1), (2), and the proportion | The \(a\)-coefficients belong to \(f\), which has degree \(m\) in no. 163. The differentiated display should have \(x^{m-\nu}\), (1) should have \(\alpha^{m-\nu}\), and (2) should have \(\alpha^{m-\mu}\). The proportion has right-hand side \(\alpha^{m-\nu}:\alpha^{m-\mu}\). |
| 176 | `I.165.root-product`, first representation of \(f\) | The printed \(\varrho_n\) in the last factor should be \(\alpha_n\), in agreement with the enumeration of the roots. |
| 177 | `I.165.delta-product`, expansion of \(\Delta_\alpha\) | An ellipsis is missing between the group beginning with \(\alpha_2-\alpha_3\) and the final factor. The determinant has the full product \(\prod_{1\le i<j\le n}(\alpha_i-\alpha_j)\), including the intervening groups for general \(n\). |

The shortened resultant subscripts in no. 161 are retained. The two arguments in (II) are the ones subsequently designated \(f\) and \(\varphi\) on p. 171. Ordinal endings in `\text{...}` are translated; the literal `\mathrm{ten}` strings are retained as part of the checked formula notation.

## Validation

The ten pages were read against the German in order, checking the formulas and labels, the page marks, and the pairing of LaTeX braces and environments. The automated `chunks.py check` comparison and the `pdflatex` compile are run on the receiving side; neither was executed here.

## 16_GORDAN_I_179-188

The translation retains the printed readings. The following notes identify the proposed corrections or, where more than one line is affected, explain the discrepancy.

| Statement ID | Page and formula | Note |
| --- | --- | --- |
| `I.179.I` | p. 179, (I), third line | Read \(a_2s_1\) for \(a_2s_3\). In \(-tA'(t)=A(t)\sum_{j\geq1}s_jt^j\), where \(A(t)=\prod_i(1-\alpha_i t)\), the coefficient of \(t^3\) on the right includes \(a_2s_1\). |
| `I.181.169.factorization` | p. 181, no. 169, first display | Read \(x-\beta_2\) for \(x-\kappa_2\). The stated factorization of \(\varphi\) and the product of linear-factor resultants on the same line both use \(\beta_2\). |
| `I.182.170.constant-term` | p. 182, no. 170, sign in the sentence introducing the constant-term computation | The Vieta sign \((-1)^m\) applies to the normalized constant term \(p_m/(-1)^m\), not to \(p_m\) itself. The subsequent displayed quotient is correct: \(p_m=(-1)^m(-1)^m\prod_i\varphi(\alpha_i)\). |
| `I.182.171.II` | p. 182, no. 171, matrix (II), second row, next-to-last entry | Read \(\beta_2\) for \(\beta_1\). That entry is the first power of the root that supplies the other powers in the row. |
| `I.183.172.index-sum` | p. 183, no. 172, doubled sum for \(\nu\) | The lower limit should be \(k=n+1\). The complementary diagonal has \(m\) positions, \(n+1,\ldots,n+m\); including \(k=n\) counts one position too many. The parity is unchanged. |
| `I.184.172.Laplace-exponent` | p. 184, no. 172, explanation immediately after the Laplace expansion of the resultant | Read \(\bar\nu\) for \(\nu\) in the explanation of the exponent. The expansion uses the sum of the row and column indices selected for \(\Delta(a)\). |
| `I.185.172.Laplace-sign` | p. 185, no. 172, reduction of the resultant to a sum of root minors | With the stated normalizations, the product of signs is \((-1)^{mn}\), not always \(+1\). The sum uses the Laplace sign for the first \(n\) rows, hence expands the determinant with the \(\beta\)-block first, which equals \((-1)^{mn}\Delta\). The second expression for the resultant needs another factor \((-1)^{mn}\) in front of the sum; the final relation is unchanged. |
| `I.185-186.173.degree-weight` | pp. 185–186, no. 173, coefficient list, degrees, and weight | Read \(n\) for \(m\) throughout these statements. The coefficient list ends at \(a_n\). Both normalized derivatives have degree \(n-1\). Their resultant has degree \(n-1\) in each coefficient list, and hence total degree \(2(n-1)\) in the original coefficients. The weight is \(n(n-1)\). |
| `I.187.175.P-product` | p. 187, no. 175, penultimate line of the product \(P\) | Read \(\alpha_{n-2}-\alpha_n\) for \(n-2-\alpha_n\). The first entry in both differences on that line is the root \(\alpha_{n-2}\). |
| `I.187.175.P-determinant` | p. 187, no. 175, determinant representing \(P\) | The determinant with powers in increasing row order gives \(\prod_{i<k}(\alpha_k-\alpha_i)\). With the orientation of the differences in \(P\), the determinant needs the multiplier \((-1)^{n(n-1)/2}\). Squaring removes the sign. |

For the sign check in `I.185.172.Laplace-sign`, let \(N=m+n\) and let \(J\) be the column set for \(\Delta(a)\). With \(\rho=\Delta_\alpha\) and \(\sigma=\Delta_\beta\), the complementary-minor exponents can be taken as \(\sum_{j\in J^c}j+\sum_{k=n+1}^{N}k\) and \(\sum_{j\in J}j+\sum_{k=m+1}^{N}k\). Their sum has the parity of \(\sum_{k=1}^{N}k-\sum_{k=1}^{n}k-\sum_{k=1}^{m}k=mn\). The block interchange in the root determinant has the same parity.

The prose spelling slip “Poduct” on p. 180 is translated as “product.” The cross-reference to no. 168 in the sentence defining \(s_\nu\) on p. 187 is retained; the earlier definition is in no. 167, which continues at the head of p. 179.

The suffix `\mathrm{ten}` remains in the formula tokens for comparison with the German. The local ordinal wrapper renders it as English “th” without modifying the formulas or the use of `\mathrm` elsewhere.

## Validation

The translation was reviewed against the German page by page by inspection, including the sequence of formulas, the ten `\weberpage` marks, brace grouping, and the display and alignment syntax.

- Final `chunks.py check`: run on the receiving side; not executed here.
- `pdflatex` compilation: run on the receiving side; not executed here.

## 17_GORDAN_I_189-198

The formulas retain the readings in the supplied German LaTeX. The following proposed corrections are given in footnotes, not substituted into the text. Statement IDs correspond to `CHECK_EVENTS.tsv`.

| Statement ID | Printed page and formula | Correction and reason |
| --- | --- | --- |
| `I.177.T` | 189, no. 177, determinant \(T\) | The first entry of the third row should be \(a_2\), not \(a_3\). Pairing the third row of \(T\) with the first row of \(\Delta\) must give \(s_0a_2+s_1a_1+s_2\), as displayed on p. 190. |
| `I.177.Newton` | 190, no. 177, determinant after substitution by Newton's identities | In the last row of the upper block the penultimate entry should be \(2a_{n-2}\), not \(a_{n-2}\); the upper-block entries have the form \((n-j)a_j\). In the second row of the lower block the third entry should be \(2a_2\), not \(2a_1\), since \(-(s_1a_1+s_2)=2a_2\). |
| `I.178.Factors` | 191, no. 178, Remark, list of multiple factors | The first of the two occurrences of \(x-t_2\) should be \(x-t_1\), as the displayed product for \(\Phi\) confirms. |
| `I.181.Product` | 193, no. 181, multiplicative resultant identity | The left-hand second argument should be \(y\{f(x+y)-f(x)\}/y\). The factors on the right are \(y\) and the divided difference; the printed left-hand argument contains an extra factor \(y\), which would contribute an extra \(y^n\) to the resultant. |
| `I.181.Constant` | 194, no. 181, designation of the last term of \(F(y)\) | In descending coefficient notation beginning at \(c_0\), the constant term is \(c_{n(n-1)}\), not \(c_n\), because \(F(y)\) has degree \(n(n-1)\). |
| `I.183.Cayley` | 195, no. 183, aligned expansion of Cayley's determinant | The first array in the array product is missing its third column, with entries \(a_2\) and \(3a_3\). In the last summand of the minor expansion, \(3a\) should be \(3a_3\). The trailing dot in the final line is read as punctuation: the last variable minor gives \(x-y\), which cancels the denominator. |
| `I.183.Coefficients` | 196, no. 183, coefficient formula for \(-27\Delta_f\) | The term \(-4a_1^3a_2\) should be \(-4a_1^3a_3\). In the preceding determinant evaluation this term comes from \(4(-a_1^2)(3a_3a_1)\), followed by division by 3. |
| `I.184.III` | 197, no. 184, (III) | The coefficient of \(\lambda_2\) should be \(\varrho_2\), not \(\varrho_3\); the subscript matches that of its parameter in this enumeration. |
| `I.185.6` | 198, no. 185, (6) | The term \(-12z\) should be \(-11z\). Substitution of (4) and (5) into (2) gives \(-2z-9z=-11z\) as the part of \(x\) involving \(z\). |
| `I.185.Table` | 198, no. 185, table of particular solutions | The middle \(x\)-entry should be \(-11\), not \(-12\). Substituting that column's \(y=0,\ z=1,\ t=-1\) into (1) gives \(5x+55=0\). |

The supplied transcription marks the middle subscript of the resultant interchange identity on p. 194 as uncertain. The chain as transcribed is valid because \(n(n-1)\) is even; it has not been treated as an established misprint.

## Validation

The formulas, page marks, braces, and LaTeX structure were checked by reading against the German. Both `python chunks.py check de_I_189_198.tex en_I_189_198.tex` and compilation with `pdflatex` in a minimal wrapper are run on the receiving side.

## 18_GORDAN_I_199-200

- **I.199.VI — p. 199, no. 187, formula (VI).** The prose calls `b_i` the negative coefficients. Taken literally, transposing their terms gives `a_x = -b_y`. The printed `a_x = b_y` is consistent with the positive values in no. 188 if the negative coefficients in (I) are `-b_i`, with `b_i > 0`. The footnote explains the sign discrepancy; the display is unchanged.
- **I.200.188-pair — p. 200, no. 188, display beginning `x_i = b_k`.** The printed chain of zero assignments does not explicitly omit the two selected subscripts. For instance, if `i = 1`, the chain as written would also set `x_1 = 0`. The last part of the display should set `x_j = 0` for `j \ne i` and `y_\ell = 0` for `\ell \ne k`, as required by the preceding sentence. The display is unchanged apart from the translation of the words in `\text{...}`.

# Verification

Both pages were read back against the German. Formula order, symbols, equation labels, page marks, brace balance, and LaTeX structure were checked by inspection.

- Final `chunks.py check`: run on the receiving side.
- `pdflatex` compilation: run on the receiving side.

## 18A_GORDAN_I_201

- No evident formula misprint was found on printed p. 201 or in the following catalogue. No translator's footnotes or check events were required.
- Manual comparison covered all nine formula occurrences, the references to (VI) and (VII), the page and figure marks, and brace balance. The English was reread against the German page by page.
- The final `chunks.py check` and the `pdflatex` compile are run on the receiving side. The body retains the source's `\glqq` and `\grqq` commands as well as the edition's `\weberpage` and `\weberfigure` commands; the wrapper should make these available.

## FM2_GORDAN_II_front

## Formula misprints retained in the translation

- **Contents p. VIII, no. 179 (refers to p. 199) — `II.TOC.VIII.179`.** The entry prints \(x_1^4 + 6\,m\,x_1^2x_2^2 + x_2^2\). The intended reading (`II.TOC.VIII.179.reading`) is \(x_1^4 + 6\,m\,x_1^2x_2^2 + x_2^4\), the normal form identified by the German transcription’s comment on no. 178. The first two terms have total order four; the printed last term has order two. The translator’s footnote calls for the fourth power of the second variable without changing the printed formula.
- **Contents p. XII, no. 334 (refers to p. 356) — `II.TOC.XII.334`.** The entry prints \(\Psi_k = a_x^{n-k}(af)\). The exponent missing from the bracket is \(k\), giving \(\Psi_k = a_x^{n-k}(af)^k\) (`II.TOC.XII.334.reading`). In the symbolism for \(f=a_x^n\), the total degree in the symbol \(a\) must be \(n\). The bracket is linear in \(a\), so a bracket power \(e\) gives degree \(n-k+e\). The printed exponent \(1\) works only for \(k=1\), not for the indexed family. The footnote explains the missing exponent; the formula itself is unchanged.

## Other source details

- On p. VI the number range 60–61 has no final full stop in the print. It is retained without one.
- On p. VII, no. 98 uses \(m\) for the order of the ground form, where the body heading uses \(n\). Either is a valid order parameter; the contents notation is retained.
- On p. VIII, no. 177 retains the equation notation \(f = a_x^4 = 0\). The perfect-square condition concerns the form on the left of the equation.
- On p. X, no. 228 (refers to p. 252) prints *Ueberschiebnngen* for *Ueberschiebungen*. This is a word misprint, translated as “transvectants”; no formula is affected.
- On p. XI, the contents notation \(2\,\Omega^2\) in nos. 320–321 and \(\nabla\) in no. 323 is retained rather than harmonized with the body heading list.

## Verification

The English was checked against the German by printed page, including the sequence of 144 inline mathematics spans, the contents numbers and page references, the source page comments, and the LaTeX grouping and environments. Neither fragment contains a `\weberpage` mark.

The `chunks.py check` comparison and the `pdflatex` compilation in a minimal wrapper are both run on the receiving side.

## 19_GORDAN_II_001-010

The formulas retain the readings in the supplied German text. Printed page and paragraph numbers distinguish equations with recurring labels. The identifiers also cover the unnumbered displays annotated in the translation. No additional source was fetched.

| Statement ID | Printed location | Reading and reason |
| --- | --- | --- |
| `II.p01.n01.eq2` | p. 1, no. 1, (2) | Read `\overline{a_0}` for `a_0` in the leading term. The table immediately below identifies the coefficient corresponding to `a_1^n` as `\overline{a_0}`. |
| `II.p01.n01.symbolic-form` | p. 1, no. 1, display defining `a_x^n` | Read undotted `a_1` for `\dot a_1`. This is the same binomial as in (3), with the same component symbols as in the table. |
| `II.p02.n02.mixed-product` | p. 2, no. 2, alternative representations of the product of the second- and third-indexed coefficients | Read `b_2^3` for `b_3` and `c_2^2` for `c_2`. In the stated convention, the exponent on the second component is the coefficient index, and each symbolic monomial must have total degree `n`. |
| `II.p03.n03.substituted-quadratic` | p. 3, no. 3, expansion following (I) | Read `2\overline{a_1}` for `2a_1` in the first line. Direct substitution in (1) leaves that coefficient unchanged, as the collected terms also show. |
| `II.p03.n03.eqII` | p. 3, no. 3, (II), middle line | Read `\overline{a_0}\xi_1\eta_1` for `\overline{a_0}\xi_1y_1`. This is the contribution of the first square to the coefficient of `2y_1y_2`. |
| `II.p05.n05.AB-display` | p. 5, no. 5, determinant immediately before (1) | The supplied setting lacks a column separator in each row. The two rows are `(A_1,A_2)` and `(B_1,B_2)`, giving `A_1B_2-A_2B_1`, not a column of two products. This is a note on the supplied display; the omission is not independently attributed to the original printing. |
| `II.p06.n05.eq4` | p. 6, no. 5, (4) | Read a single multiplication dot following the power of the modulus. The exponent is the sum of all bracket exponents, `\mu+\nu+\varrho` for the factors shown and `\mu+\nu+\varrho+\cdots` when the product continues. This follows by applying (1) to each factor as in (2). |
| `II.p08.n07.cubic-factored` | p. 8, no. 7, cubic example, factored line of the expansion of `\Pi` | Read `a_2b_2x_2^2` for `a_2b_2x_2`. The two linear factors each contribute one `x_2` to this term. |
| `II.p08.n07.cubic-cross` | p. 8, no. 7, cubic example, coefficient of `x_1x_2` | Read `-2a_1^2a_2b_1b_2^2` for `-2a_1^2a^2b_1b_2^2`. The term is the product of `-2a_1a_2b_1b_2` and `a_1b_2`. |
| `II.p08.n07.cubic-x2-square` | p. 8, no. 7, cubic example, coefficient of `x_2^2` | Read `a_2^3b_1^2b_2` for `a_1^2a_2b_1^2b_2` in the last term. It is the product of `b_1^2a_2^2` and `a_2b_2`. |
| `II.p08.n07.quartic-form` | p. 8, no. 7, quartic example, coefficient expansion of `f` | Read `a_0x_1^4` and `a_4x_2^4` for `a_0x^4` and `a_4`, respectively. These are the pure fourth-power terms of the homogeneous expansion. |
| `II.p08.n07.quartic-bracket` | p. 8, no. 7, quartic example, binomial expansion of `\Pi_1` | Read `a_2^4b_1^4` for `a_2b_1^4`. The final term is the fourth power of `-b_1a_2`. |

Juxtaposition in the second display on p. 2 is multiplication. The dots within the exponent in no. 6, (5), indicate continuation of the sum. The uniformly unbarred actual coefficients in the final expressions of the examples on p. 8 are retained as written.

## Validation

- The translation was read against the German in printed-page order. Formula sequences, labels, page marks, LaTeX delimiters, and brace balance were reviewed by inspection.
- `python chunks.py check de_II_001_010.tex en_II_001_010.tex`: run on the receiving side.
- `pdflatex` with the wrapper supplying the edition macros: run on the receiving side.

## 20_GORDAN_II_011-020

The printed readings are retained in the text. The corrections below are given in translator's footnotes. Statement IDs match `CHECK_EVENTS.tsv`; unnumbered formulas are identified by their enclosing paragraph and their place in the argument.

| Statement ID | Printed page and locus | Correction and reason |
| --- | --- | --- |
| `II.12.eq1` | 14, no. 12, equation (1), second line | Negate the right-hand side for the printed order \(G_\mu-G_\lambda\). Canceling the middle bracket product leaves \(\{(ad)(bc)+(cd)(ab)\}Q=G_\lambda-G_\mu\), since \((ba)=-(ab)\). |
| `II.12.minus-G2-prime` | 16, no. 12, definition of \(-G_2'\) before (3) | The last factor should be \(\alpha_x^2\), not \(a_x^2\). Interchanging \(\alpha\) and \(\beta\) in \(G_2\) sends its last factor \(\beta_x^2\) to \(\alpha_x^2\). |
| `II.12.eq4-expansion` | 16, no. 12, aligned expansion immediately after (4) | The right-hand side has the opposite sign from the expansion of (4). The four pairs of terms simplify respectively to \(M_1-G_1\), \(G_1'-M_1\), \(M_2-G_2\), and \(G_2'-M_2\), using the corrected last factor in \(-G_2'\). |
| `II.12.two-term-F` | 16, no. 12, two-term expression for \(F(G_i)\) before the concluding (I) | In the derivation from (4) the surviving two-term expression likewise needs an overall minus sign. The zero relation itself is unchanged. The footnote on the expansion of (4) covers both displays. |
| `II.13.variation-class` | 17, no. 13, class index after the count of ordered selections | Read the \(\mu\)-th class, not the \(k\)-th class: one chooses \(\mu\) factors and orders them in \(\mu!\) ways. |
| `II.13.polar-product` | 17, no. 13, inline product just before the averaging display | Read \(a_x^{n-\mu}a_y^\mu\), not \(a_x^{n-\mu}a_\mu^y\): the \(\mu\) replaced factors are all \(a_y\). |
| `II.13.polar-sum` | 17, no. 13, averaging display after (2) | Read \(f_{y^\mu}\) on the left, in agreement with (1), and \(1/(\binom{n}{\mu}\mu!)\) as the multiplier of the sum. On identifying the symbols again, all \(\binom{n}{\mu}\mu!\) ordered selections give the same product, so the sum must be divided by that number. |
| `II.14.eq8` | 19, no. 14, equation (8) | The prefactor should be \((n-k)!/n!\), and the power is the \(k\)-fold action of \(y_1\partial/\partial x_1+y_2\partial/\partial x_2\) on \(f\), not the ordinary power of the first differential. Applying the operator \(k\) times to \(a_x^n\) gives \(n(n-1)\cdots(n-k+1)a_x^{n-k}a_y^k\). |
| `II.15.derivative-example` | 19, no. 15, first-polar display after “Similarly one finds” | In the first summand use \(\partial f/\partial x_1\), not \(\partial f/\partial x_2\). Differentiation of the displayed quadratic with respect to \(x_1\) gives exactly the coefficient multiplying \(y_1\) in the expanded differential. |
| `II.16.binomial-expansion` | 20, no. 16, first binomial expansion | The last term should be \(\lambda^n a_y^n\), not \(a_y^n\). It comes from choosing \(\lambda a_y\) in all \(n\) factors. |

## Validation

The formula sequence, page marks 11–20, braces, environments, and English prose were reviewed by reading against the supplied German. The final `python chunks.py check de_II_011_020.tex en_II_011_020.tex` comparison and `pdflatex` compilation are run on the receiving side.

## 21_GORDAN_II_021-030

The formula readings in the supplied German text are retained in the English body. The following corrections are given in translator's footnotes. The statement identifiers also identify the checks in `CHECK_EVENTS.tsv`.

### Printed pages 21–23

- **21.18.factor-count — p. 21, no. 18, symbolic construction.** Read \(k\) for \(\varkappa\) in the directions. The exponent of \(a_y\) in the displayed polar is \(k\), and the differentiation rule below uses the same \(k\).
- **22.20.mixed-12; 22.20.mixed-21 — p. 22, no. 20, the two mixed partials of \(P\).** Both numerators should be \(\partial^2 P\). In each case one differentiates \(a_x^m\) in one \(x\)-coordinate and \(b_y^n\) in one \(y\)-coordinate.
- **23.20.mixed-difference — p. 23, no. 20, display preceding (I).** The two numerators should again be \(\partial^2 P\); subtraction of the preceding mixed partials gives the printed right-hand side.
- **23.20.omega-iterate — p. 23, no. 20, display defining \(\Omega^2(P)\).** The prefactor is \(1/((m-1)\cdot(n-1))\), and the two numerators should be \(\partial^2\Omega(P)\). Differentiating with these reduced orders supplies a factor \((m-1)(n-1)\), which the normalization cancels.
- **23.20.return-polar — p. 23, no. 20, display obtained by differentiating \(P_y\) in the direction of \(x\).** Delete the prefactor \(n+1\) on the left. The unnormalized sum \(\sum_i x_i\partial P_y/\partial y_i\) already gives the right-hand side by the product rule.
- **23.20.polar-difference — p. 23, no. 20, display preceding (II).** Divide the sum inside the braces by \(n+1\). Subtracting the unnormalized sum from \((n+1)P\) leaves \(n a_x^{m-1}b_y^{n-1}(a_xb_y-a_yb_x)\), which gives the printed right-hand side and (II).

### Printed pages 24–27

- **24.21.I — p. 24, no. 21, (I).** Remove the prefactor \(C\) from the numerator outside the sum. The quotient containing \(F\) already includes \(C\). In particular the printed rule would give \(CF\) instead of \(F\) for the zeroth polar.
- **24.21.replace-a; 24.21.replace-b; 24.21.replace-c — p. 24, no. 21, the three replacement rows.** The replacements are \(a_y,b_y,c_y\), respectively. The rows cover positions \(1,\ldots,\varrho\); \(\varrho+1,\ldots,\varrho+\sigma\); and \(\varrho+\sigma+1,\ldots,\varrho+\sigma+\tau\). The row lengths must agree with the three exponents in \(\Pi\), and the factors selected for polarization have argument \(y\).
- **25.22.coefficient — p. 25, no. 22, expansion of the coefficient of \(\lambda^k\).** In the last term read \(b_x^n\) for \(b_x^m\); this term takes the constant term of the second binomial expansion.
- **25.23.coefficient-sum — p. 25, no. 23, quoted theorem following (II).** Read \(F_{y^k}\) for \(F_{yk}\). The theorem concerns the polar defined in (I); substitution of \(y=x\) in that formula gives (II).
- **25-26.24.term-construction — pp. 25–26, no. 24, symbolic construction of \(G_\varrho\).** Remove \(\varrho\) factors \(a_x\) and \(k-\varrho\) factors \(b_x\), not \(\varrho\) factors in all. Both the exponents in \(G_\varrho\) and the coefficient counting these choices require a total of \(k\) replacements.
- **27.25.iteration — p. 27, no. 25, first iteration of (I).** The final term has label \(K_{(f,\varphi)^2_{y^{k-2}}}\), not \(K_{(f,\varphi)^2_{y^{k-1}}}\). Each convolution lowers the polar index by one in this expansion, as confirmed by (II). The supplied transcription records a handwritten correction at this spot.

### Printed pages 28–30

- **28.26.substituted-sum — p. 28, no. 26, fifteen-term display after substitution of \(a,b\).** The fifth and tenth terms should both read \(a_yb_ya_x^2b_x^2\). They correspond to polarizing positions \((1,6)\) and \((3,4)\), respectively. Correcting them gives three selections of two \(a\)'s, nine mixed selections, and three selections of two \(b\)'s.
- **28.26.difference; 28.26.factored-difference — p. 28, no. 26, the two displays subtracting the second term of the polar.** The second term of the factored right-hand side is negative in both displays. In fact \(a_xa_y^2b_x^3-a_x^2a_yb_x^2b_y=a_xa_yb_x^2(a_yb_x-a_xb_y)\).
- **29.26.conclusion — p. 29, no. 26, concluding display.** The corrected right-hand side is \(F_{y^2}-\tfrac15(ab)^2(xy)^2a_xb_x\). With the sign corrected on p. 28, the two terms in braces have a further common factor: \(a_xb_y-a_yb_x=(ab)(xy)\). The displayed formula for \(\Phi_y\) itself is correct, but its sum cannot be used in place of this difference.
- **29.27.binomial-sum — p. 29, no. 27, unnormalized expansion of the fourth polar.** The last monomial is \(b_y^4a_x^6\), since all four selected factors are \(b\)'s. The following normalized display already has this reading.
- **29.27.G4-G2 — p. 29, no. 27, last display.** In \(G_4-G_3\), factoring out \((ab)(xy)\) leaves \(b_y^3a_x^5\), with no \(b_x\). In \(G_3-G_2\), it leaves \(a_yb_y^2a_x^4b_x\), not \(a_yb_y^2a_x^2b_x\). These are the two quotients required in the sum for \(G_4-G_2\).
- **30.27.weighted-difference — p. 30, no. 27, first display.** In the second monomial within the parentheses multiplied by \(-15\), read \(b_x^3\) for \(b_x\). Substitution of the preceding \(G_0-G_2\), using \((yx)=-(xy)\), gives the cube; it is already present in the next line.
- **30.28.binomial-factors — p. 30, no. 28, list of binomials to be expanded.** The third binomial should be raised to \(p\), the order of \(c_x^p\), not to \(n\).
- **30.28.polar-coefficient — p. 30, no. 28, general coefficient.** Read \(\binom{s}{i_\tau}\) for \(\binom{s}{i_k}\). Extracting the coefficient of the \(k\)-th power of the expansion parameter selects one index for each of the \(\tau\) factors, with \(i_1+\cdots+i_\tau=k\).

## Validation

The English fragment was reviewed against the supplied German page by page, including the order and contents of the formulas, the page marks, and the LaTeX braces and environments. The fragment uses the edition's existing macros and is intended to be compiled in its wrapper. The `chunks.py check` run and the `pdflatex` compilation are both run on the receiving side.

## 22_GORDAN_II_031-040

The printed mathematics is retained. The following identifications refer to the supplied German transcription and to the translator's footnotes in the English chunk.

| Check ID | Printed location | Reading and reason |
| --- | --- | --- |
| `II.31.square` | p. 31, expansion of the square | The middle term is `\binom{2}{1}\lambda b_x b_y`, not `\binom{2}{1}\lambda b_x^2 b_y`. The binomial expansion selects each summand once. |
| `II.31.third-polar` | p. 31, display for the third polar | In term 2 read `a_x a_y^2` for `a_x^2 a_x`; in terms 3 and 4 read `\binom{3}{1}` for the last binomial coefficient; in the last term read `c_y` for `c_x`. Insert the missing summand `\binom{1}{1}\binom{2}{0}\binom{3}{2}\,a_x a_y^2 b_x^2 c_y` inside the braces. Collecting the coefficient of `\lambda^3` gives six summands with numerical coefficients \(1,6,3,3,6,1\), with the missing summand placed before the printed fourth term. Their sum is 20, the normalizing binomial coefficient. |
| `II.31.polar-count` | p. 31, list of binomial products following the third polar | The product `\binom{1}{1}\binom{2}{0}\binom{3}{2}` is missing here as well. The lower entries, in the order corresponding to the \(c,b,a\) factors, must sum to 3 and have respective upper bounds \(1,2,3\). The list is not a count of unrestricted ordered triples. |
| `II.31.Cayley` | p. 31, Cayley theorem and displayed generating function | The finite product counts multiplicities of the entries \(0,\ldots,\varrho\), hence unordered sums with that bound. To count unordered sums from the unrestricted series, read the product as extending over all nonnegative indices (or truncate at \(p\) for the required coefficient). At \(p=2,\ \varrho=1\), the printed product gives zero although the sum with the single entry 2 is available. |
| `II.35.actual-coefficients` | p. 36, sentence after the actual polars \(r,s\) | Read `\bar r_i` for `r_i`, as in the coefficient expansion immediately above. |
| `II.35.symbolic-coefficients` | p. 36, lists between (I) and (II) | Read `r_1^{k-2}\cdot r_2^2` and `s_1^{k-2}\cdot s_2^2` for the third entries. Each is the symbolic monomial for the coefficient of \(y_1^{k-2}y_2^2\) after the binomial factor is taken out. |
| `II.35.II` | p. 36, no. 35 (II) | Read `- \cdots` for `- + \cdots`. The summand indexed by \(i\) has sign \((-1)^i\), by expansion of the bracket in (I). |
| `II.36.second-polar` | p. 37, second polar of the cubic | Read `\bar a_3x_2` for `\bar a_3x_3` in the coefficient of \(y_2^2\). The \(\bar a_3\) contribution in the polar is \(\bar a_3x_2y_2^2\). |
| `II.36.substituted-polar` | p. 37, display after replacing \(y_1,y_2\) and multiplying by \(b_x\) | The same `x_3` should again be `x_2`: the substitution acts on the \(y\)'s and leaves the coefficient in the \(x\)'s alone. The next display already has \(x_2\). |
| `II.36.cubic-coefficients` | p. 37, sentence introducing the actual \(b\) coefficients | The comma in `b_1^2, b_2` should be removed. The intended monomial is `b_1^2b_2`, representing \(\bar b_1\), as in the preceding display. |
| `II.36.3` | p. 38, no. 36 (3) | The final sign inside the parentheses multiplying \(x_1x_2\) should be minus. Multiplying out the preceding expression yields the mixed coefficient \(\bar a_0\bar b_3-\bar a_1\bar b_2-\bar a_2\bar b_1+\bar a_3\bar b_0\). With this sign its specialization to \(b=a\) agrees with (4). The footnote is at the introduction to (3) on p. 37. |
| `II.37.cubic-self` | p. 38, specialization of (2) in no. 37 | Read `-\bar a_3\bar a_0` for `-\bar a_3a_0`. Specialization of the actual coefficients in (2) gives that product, which cancels the first term. |
| `II.37.Delta-expansion` | p. 38, display expanding the first transvectant before (5) | In the second line read `\bar\Delta_1x_1+\bar\Delta_2x_2`. The coefficients of the symbolic product \(\Delta_2\Delta_x\) are \(\Delta_1\Delta_2\) and \(\Delta_2^2\), represented by the two actual coefficients with bars. |
| `II.37.Delta-values` | p. 38, substitutions for the three coefficients of \(\Delta\) before (5) | Read `-\bar a_2^2` inside the parentheses in the value of \(\bar\Delta_2\), by the \(x_2^2\) coefficient of (4). |
| `II.37.6` | p. 39, no. 37 (6) | The bars are dropped throughout. Read all the \(a_i\) in this equation as actual coefficients \(\bar a_i\). The numerical coefficients and signs agree with the expansion of the preceding display. |

## Verification

The pages were compared by reading against the German in order, including the formula sequence, equation labels, page marks, braces, and LaTeX environments. Mathematics added within the translator's footnotes uses `\ensuremath` outside the source formulas.

- `python chunks.py check de_II_031_040.tex en_II_031_040.tex`: run on the receiving side.
- `pdflatex` with the minimal wrapper: run on the receiving side.

## 23_GORDAN_II_041-050

The translation retains the formulas as printed in the supplied German text. The corrections below are given in footnotes, not substituted into those formulas. No additional source was fetched.

## Formula notes

- **II.41.Ex2.roots — p. 41, Example 2, last display for \(i\).** Put \(A=(\alpha_1\alpha_2)(\alpha_3\alpha_4)\), \(B=(\alpha_1\alpha_3)(\alpha_2\alpha_4)\), and \(C=(\alpha_1\alpha_4)(\alpha_2\alpha_3)\). In the preceding permutation sum, the three products of disjoint transpositions contribute \(A^2+B^2+C^2\). The inverse pairs of four-cycles represented by \((1234)\), \((1243)\), and \((1324)\) contribute \(-2AC\), \(2AB\), and \(2BC\), respectively. The bracket identity \(A-B+C=0\) reduces the total to \(2(A^2+B^2+C^2)\). The result after division by \(4!\) is \(i=(A^2+B^2+C^2)/12\), not the printed square divided by \(4!\).
- **II.42.40.pairings — p. 42, no. 40, form of \(L_s\).** The fourth factor is \((b\alpha)^{\nu_4}\), not a second power of \((b\beta)\). The first three factors account for the other three pairings of \(a,b\) with \(\alpha,\beta\).
- **II.42.41.polar-F; II.43.41.polar-Phi — pp. 42–43, no. 41, the two polar expansions.** The displayed binomial terms must be divided by \(\binom{m+n}{k}\) for \(F\) and by \(\binom{\mu+\nu}{k}\) for \(\Phi\). Setting \(y=x\) in the displayed expansions gives these factors by Vandermonde's identity; after normalization the polars give back \(F\) and \(\Phi\), and the sums of \(c_i\) and \(p_\varrho\) are one, as stated on p. 43.
- **II.43.41.expansion — p. 43, no. 41, second display after substitution in (I).** Here too the fourth factor is \((b\alpha)^{\nu_4}\). Among the free linear factors, the terms in \(\nu_4\) reduce the exponents of \(b_x\) and \(\alpha_x\), identifying exactly which symbols the bracket uses.
- **II.44.42.first-difference — p. 44, no. 42, first displayed difference.** The right-hand side is \(-\alpha_x(ab)\). The cyclic identity gives \(a_x(b\alpha)-b_x(a\alpha)+\alpha_x(ab)=0\). The source comment reports a handwritten change from \(a_x\) to \(\alpha_x\); the identity requires the minus sign as well.
- **II.45.43.self-transvectant; II.45.43.image-power; II.45.43.convolutions — p. 45, no. 43, the displays for \(\varphi\) and \(\varphi^\varrho\), and the four inline choices of factors.** Read \(n-2\mu\) for every \(n-\mu\) in these expressions. The bracket power already contributes degree \(2\mu\) in each symbolic letter, whose total degree must be \(n\). The correction persists on renaming the symbols, taking products of copies, and selecting factors from the copies. The supplied source comments report handwritten corrections in the two displays.
- **II.45.43.linear-difference — p. 45, no. 43, last display.** The last expression is \(-G_i(aa_1)b_x\), by \(a_x(a_1b)+a_{1x}(ba)+b_x(aa_1)=0\).
- **II.47.44.I — p. 47, no. 44, equation (I).** The exponents are each zero or one, with \(\varepsilon_1+\varepsilon_2\geq 1\); the factors are chosen term by term, not taken as common factors of the entire sum. Explicitly, if \(t\) runs over the adjacent differences in a decomposition of \(L_q-L_s\), a termwise version is
  \[
  L_q=U+\sum_{i,\varrho,s}\lambda_{i\varrho s}\sum_t
  (ab)^{\varepsilon_{1,st}}(\alpha\beta)^{\varepsilon_{2,st}}P_{st},
  \qquad
  (\varepsilon_{1,st},\varepsilon_{2,st})\in\{(1,0),(0,1),(1,1)\}.
  \]
  These are precisely the possibilities exhibited in no. 42. The printed condition forces the second exponent to be zero and does not require either exponent to be positive.
- **II.49.45.polar-26; II.49.45.swapped-polar — p. 49, no. 45, the identity recalled from no. 26 and the expansion obtained by interchanging \(x\) and \(y\).** For \(F=a_x^3b_x^3\), set \(A=a_xb_y\), \(B=a_yb_x\). The normalized second polar is \(a_xb_x(A^2+3AB+B^2)/5\), while the term being expanded is \(a_xb_xAB\). Thus the quantity to subtract from \(F_{y^2}\) is \(a_xb_x(A-B)^2/5=(ab)^2(xy)^2a_xb_x/5\). This computation fixes the value required of the correction written using \(\Phi_y\), without assuming a definition of \(\Phi\) from the earlier example. Swapping \(x,y\) and multiplying by \((ab)^2\) gives
  \[
  G_\varrho=(\alpha_x^6)_{y^4}-\frac15(xy)^2(\gamma_x^2)_{y^2},
  \qquad \gamma_x^2=(ab)^4a_xb_x,
  \]
  rather than an expansion with the printed third polar.
- **II.49.45.result — p. 49, no. 45, last display and its stated indices.** Substituting \(y_1=c_2,\ y_2=-c_1\) in the corrected expansion sends \((xy)^2\) to \(c_x^2\). Restoring the factor \(c_x\) gives
  \[
  P=(\alpha_x^6,c_x^5)^4-\frac15(\gamma_x^2,c_x^5)^2.
  \]
  The two indices in the resulting representation are four and two, not four and three.

## Validation

The English was reread against the German page by page, including the order of the formulas and the page marks from 41 through 50, and checked by inspection for balanced braces and matching LaTeX environments. Translator's notes use `\ensuremath` for their inline mathematics to keep them separate from the formula sequence being compared.

The printed roman text in (I) on p. 47 (`u.` = “and,” `oder` = “or”) and the roman ordinal endings `ten` on p. 48 are retained because `chunks.py` treats `\mathrm` contents as part of the formulas. A TeX comment joins the lines inside `oder`; this preserves the formula tokens and prevents the rough prose scan, which does not mask `\weq` bodies, from counting the printed connective as running prose.

Both `python chunks.py check de_II_041_050.tex en_II_041_050.tex` and the `pdflatex` compilation are run on the receiving side. Neither was executed in the API response.

## 24_GORDAN_II_051-060

Page numbers are the printed page numbers. The readings below are proposed in footnotes only; the formulas in the translation retain the readings of the supplied German text.

| Statement ID | Page and locus | Misprint and proposed reading |
| --- | --- | --- |
| p51.n47.symbolic-det | 51, symbolic determinant before (II) | The last entry of the bottom row is `x_2^2`; read `x_1^2`. Expansion in that row then gives `(ab)a_xb_x`, and the row agrees with (II). |
| p51.n48.doubled-J | 51, display for `+2(f,\varphi)` | The bottom row should be `(x_1^2,+2x_1x_2,x_2^2)`: interchanging the end columns of no. 47 (II) swaps the two squares. |
| p52.n48.square-product | 52, determinant product preceding (I) | The two bottom rows should be `(x_2^2,-x_1x_2,x_1^2)` and `(x_1^2,2x_1x_2,x_2^2)`. The printed rows reverse the end entries of both. The corrected row pairings give `f` and `\varphi` in the product. |
| p52.n48.mixed-product | 52, determinant product preceding (II) | The same reversal occurs in the mixed product. Use `(x_2^2,-x_1x_2,x_1^2)` and `(x_1^2,+2x_1x_2,x_2^2)` for the two bottom rows; the pairings then give the four forms in the product. |
| p54.n50.I | 54, (I) | The last row should be `(x_2{}^2,-x_1x_2,x_1{}^2,0)`. This is the row that pairs with the first three transformed rows to give the last row of (III). |
| p54.n50.II | 54, (II) | The last row should be `(x_1{}^2,+2x_1x_2,x_2{}^2,0)`. Its pairings with the first three original rows give the last column of (III). The two row corrections are noted together in the translation. |
| p54.n50.expansion | 54, expansion of (III) | Read `\sum_{k,i=1}^{3}` for `\sum_{4i}`. Both indices are summed in the row-and-column expansion; the printed subscript leaves `k` unbound. |
| p55.n51.difference | 55, difference display between (1) and (2) | With the terms numbered in the displayed order of (1), read `G_0-G_1` for `G_1-G_2`. The right-hand side is the first symbolic term minus the second. |
| p57.n53.before-1 | 57, multiplier immediately before (1) | Read `r_x^{p-1}` for `r_x^{n-1}`. One factor of the order-`p` form is used in the bracket; the multiplier in (1) itself is correct. |
| p57.n53.product-theorem | 57, product theorem display | Read `(ar)^2` for `(ar)_x^2`. It is the square of the bracket in the term `(ar)\alpha_x` of the linear identity being squared. |
| p57.n53.substitution | 57, substitution immediately after the product theorem | The first bracket in the expression being substituted is `(a\alpha)`, not `(\alpha a)`, by (1) and the sign of the bracket. |
| p57.n53.expansion | 57, first line of the expanded substitution | The last term in braces should be `-(\alpha r)^2\alpha_x^{n-2}r_x^{p-2}\cdot f`. Multiplying the negative square of the product theorem by the remaining linear factors gives this term, which is the one represented in the subsequent transvectant expression. |
| p58.n54.cubic-H | 58, cubic Hessian display | Read `\bar a_1` for the unbarred `a_1` in the mixed coefficient. The normalized second derivatives give `\bar a_0\bar a_3-\bar a_1\bar a_2` as the coefficient of `x_1x_2` before the factor 2. |
| p59.n55.binary-theorem | 59, quoted binary Hessian theorem | The pure power has exponent `m`, not `n`. This is the order of the ground form and the exponent obtained at the end of the proof. |
| p59.n55.square-expansion | 59, second line of the expansion after (1) | Read `a_x{}^2 b_y{}^2` for `a_x{}^2 b_x{}^2`. The first term of the binomial being squared is `a_x b_y`. |
| p59.n55.before-2 | 59, inline equality before (2) | Read `b_x^{m-2}` for `b_x^{n-2}`. The second polar of `b_x^m` uses two factors of `b_y`, leaving `m-2` factors of `b_x`. |
| p59.n55.5 | 59, (5) | The last factor is `\psi_y{}^2`, not `\psi_y`. Both polarizations in this term act on `\psi_x^\sigma`. |
| p60.n56.phi-expansion | 60, coefficient expansion of `\varphi` | Read `\bar\alpha_0 x_1^n` for `\bar\alpha_0 x^n` and `x_1^{n-2}x_2{}^2` for `x_1^{n-2}x_2` in the third term. The monomials must be the same as in the coefficient expansion of `f` immediately above. |
| p60.n56.author-footnote | 60, author's starred footnote | The appropriate polar is `\varphi_{y^k}`, not `\varphi_{yk}`. The index `k` indicates how much of the order of `\varphi` is transferred from `x` to `y`. |

## Validation

The English was reread against the German page by page. Formulas, equation labels, page marks 51–60, and brace and environment pairing were checked by reading. Mathematics in the added footnotes uses `\ensuremath` rather than the delimiters tracked by `chunks.py`.

- `python chunks.py check de_II_051_060.tex en_II_051_060.tex` is run on the receiving side.
- `pdflatex` compilation in the minimal wrapper is run on the receiving side. The chunk retains the edition's `\weq` and `\weberpage` commands and the source's `\glqq` and `\grqq` quote commands.

No external source was fetched.

## 25_GORDAN_II_061-070

The English retains the printed readings. The notes give corrections separately. Identifiers in the first column correspond to `CHECK_EVENTS.tsv`; where one footnote covers several statements, the statements are listed separately below.

| Statement ID | Printed page and location | Reading and reason |
| --- | --- | --- |
| 62.57.polar | 62, no. 57, first display | The factors in the differential power should be \(\bar\alpha_j\), not \(\bar a_j\). With the increments fixed, the power is \((\sum_j\bar\alpha_j\partial/\partial\bar a_j)^k\) applied to \(i\), divided by the displayed falling factorial. In particular the printed direction at \(k=1\) would give \(i\) by Euler's theorem, not the polar in the \(\alpha\) direction. |
| 62.57.iteration | 62, no. 57, rule immediately after (II) and its stated solution | Divide the sum in the verbal rule by \(k\). The undivided first-order operation iterates on the factorial-scaled coefficients \(k!\delta^k i\); (II) defines \(\delta^k i\) itself with the factorial in the denominator. |
| 62.58.invariant | 62, no. 58, quadratic invariant \(i\) | Under the normalization of the mixed transvectant used on p. 63, read \(i=\tfrac12(f,f)^2\). In the mixed expression, putting \(\varphi=f\) produces twice the ordinary coefficient determinant. |
| 62.58.expansion | 62, no. 58, direct expansion of \(J\) | In the coefficient of \(\lambda\), read \(\bar a_0\bar\alpha_2\) for \(\bar a_0\bar a_2\), and \(\bar a_2\bar\alpha_0\) for \(a_2\alpha_0\). These are the two mixed products from the two binomials in the first line. |
| 63.58.second-polar | 63, no. 58, display for \(p_\alpha^2\) | Its last member should be \(\tfrac12(\varphi,\varphi)^2\): applying the fixed-direction differential operator twice and dividing by \(2\) yields the determinant of the second quadratic. The printed square of the differential expression is read as an iterated operator. |
| 63.58.J | 63, no. 58, concluding expansion | Read \(\tfrac12(\varphi,\varphi)^2\) as the coefficient of \(\lambda^2\), consistently with the direct expansion on p. 62. |
| 63.59.determinant | 63, no. 59, expansion of the determinant | Read \(-\bar a_2^3\) for \(-a_2^3\). The reverse diagonal has three entries \(\bar a_2\) and negative sign. |
| 64.59.third-polar | 64, no. 59, last equality for \((p_a^3)_{\alpha^3}\) | With \(j\) written as the determinant, supply \(1/6\) before the last transvectant. The top polar of the cubic determinant is that determinant evaluated on the increments; the bracket invariant is six times the determinant by no. 60, (1). |
| 64.59.J | 64, no. 59, displayed \(J\) after the polar formulas | Multiply the constant and cubic transvectants by \(1/6\) in the determinant normalization. Equivalently, for \(J\) in the bracket normalization, multiply both intermediate determinant sums by 6. Expansion by multilinearity in the columns requires the same normalization in all four coefficients. |
| 64.60.coefficient-rows | 64, no. 60, three ordinary-coefficient expansions of \(f\) | Read \(4\bar c_1\) for \(4c_1\), and \(\bar r_i\) for \(r_i\) at the right of the brace. These are ordinary coefficients in the common form, as is also indicated by the diagonal identification used in (2). |
| 65.60.first-replacement | 65, no. 60, prose immediately following (3) | The original \(\bar j\) is linear in the \(\bar a_i\), not the \(\bar\alpha_i\). The first sum in (3) replaces the former coefficient family by the latter. |
| 65.60.delta-j | 65, no. 60, display for \(\delta j\) | Supply 3 before the middle transvectant. Each of the three replacements yields a single copy of the same symbolic expression. |
| 65.61.second-replacement | 65, no. 61, first line of opening display | Supply 3 before \(\big((\varphi,\varphi)^2,f\big)^4\). It represents one of the three choices of two families, not their sum. |
| 65.61.linear-families | 65, no. 61, lists following the opening display | The first list starts with \(\bar\alpha_i\), not \(\bar a_i\), by the definition of \(k_a\) from (3). |
| 66.61.mixed-sums | 66, no. 61, first display | Read \(\bar\alpha_i\bar\beta_\varkappa\) in all three summands. Substitution of \(k_a,k_b,k_c\) into their derivatives leaves the first increment \(\bar\alpha_i\) unchanged. |
| 66.61.third-product | 66, no. 61, last bracket product in the paragraph after the first display | Read \((\alpha\beta)^2(\alpha a)^2(\beta a)^2\). The third mixed derivative replaces the \(b,c\) families and leaves \(a\). |
| 66.61.diagonal-derivative | 66, no. 61, equality after “But we have” | Omit 2 before the sum of second partial derivatives of \(j\). Both orders of each pair of families are already counted in the second derivative on the diagonal, so it equals \(2!\delta^2j\) by (II) of no. 57. |
| 66.61.delta2-j | 66, no. 61, display beginning \(\delta^2j=\tfrac12\sum\partial k_r\) | Supply 3 before the last transvectant. The transvectant contracts the indicated pair of forms just once, giving the bracket product shown immediately before it without its numerical factor. |
| 66.61.delta3-j | 66, no. 61, display for \(\delta^3j\) | Omit \(1/(3\cdot2)\) if only the printed \(a,b,c\) ordering is summed over; with that prefactor, all six orderings must be included. The last transvectant should carry superscript 4, giving order zero from two quartics. |
| 66.61.J | 66, no. 61, expansion of the example's invariant | Supply \(\lambda^3\) before the last term, which replaces all three coefficient families. |
| 66.61.general | 66, no. 61, general display for \(\delta^\varrho i\) and its verbal rule | The printed subscripts are schematic: there must also be an independent sum over the coefficient index in each selected family. Here \(n\) counts the symbol families, called \(\nu\) in no. 57. Ordered selections contribute \(\varrho!\) copies when the increment families represent the same form, giving the unordered rule in the text. |
| 67.62.expanded | 67, no. 62, expanded \(\delta\{\delta i\}\) | Read \(\bar\alpha_0\bar\alpha_2\) in the term with the mixed partial with respect to \(\bar a_0,\bar a_2\). The two increment indices are the two derivative indices. |
| 67.62.summed | 67, no. 62, summed \(\delta\{\delta i\}\) | The second term is \(\sum_{k=0}^n(\partial i/\partial\bar a_k)\sum_{\sigma=0}^n(\partial\bar\alpha_k/\partial\bar a_\sigma)\bar\alpha_\sigma\). This is the part of the product rule in which the increment belonging to \(k\) is differentiated. |
| 67.62.increment | 67, no. 62, definition of the differentiated increment | In the barred notation read \(\delta\bar\alpha_i\), because the operand on the left is \(\bar\alpha_i\). |
| 67.62.recursion2 | 67, no. 62, recurrence for \(2!\delta^2 i\) | Read \(\partial\bar a_k\) in the denominator to pair the first derivative with \(\delta\bar\alpha_k\). |
| 67.62.recursions | 67, no. 62, higher recurrence block | Read \(\partial^2 i\), \(\partial^3 i\), \(\partial^{k-1}i\) in the correction numerators; read \(n\) for \(u\) in the second sum and use barred coefficients throughout. The differentiated Taylor expression has \(k-1\) interchangeable increment factors; differentiating one leaves a derivative of \(i\) of order \(k-1\). |
| 68.63.eq2 | 68, no. 63, (2) | Read \(2(f,Q)^2\) for \((f,Q)^2\) in the chain of equalities. The two symbolic replacements give equal contributions, each \((aQ)^2a_xQ_x\). |
| 68.63.eq3 | 68, no. 63, (3) | Restore the opening parenthesis in \(\big((f,\Delta),\Delta\big)\). The term is \((Q,\Delta)\) with \(Q=(f,\Delta)\). The first transvectant upon eliminating \(\Psi\) is \(2\big(f,(f,Q)^2\big)\), by (2). |
| 68.63.delta-Q | 68, no. 63, display after the Jacobian identity | The same factor 2 is required before the first transvectant. This term vanishes by (5), so the correction does not change (II) on p. 69. |
| 68.63.eq4 | 68, no. 63, (4) | The outer transvectant in the last member needs superscript 2. Substitution of the corrected \(\Psi=2(f,Q)^2\) also makes the last prefactor 4. |
| 69.64.recursion3 | 69, no. 64, recurrence for \(3!\delta^3 Q\) | Read \(\partial^2 Q\) in the numerator and \(\delta\bar Q_i\) as the last factor. Differentiating the two increments in \(2!\delta^2 Q\) gives two equal contributions after interchanging the dummy indices. |
| 69.64.substitution | 69, no. 64, first line after substitution in that recurrence | Read \(\partial^2 Q\) in the numerator. The next line already writes the second derivative as a derivative of a first derivative. |
| 70.64.Euler | 70, no. 64, opening display | Read \(\bar a_i\) for \(a_i\), since Euler's theorem multiplies the derivative in each ordinary coefficient by that same coefficient. |
| 70.66.combinant | 70, no. 66, theorem defining the comparison \(J\) | Read \(f+\lambda\varphi\) and \(\varphi\) for the arguments of \(J\). The zero derivative in no. 65 gives invariance along the line of first arguments with the second argument fixed. |

## Checks

The ten pages were compared by reading the English against the supplied German, including the sequence of formulas and labels, the ten `\weberpage` marks, and the balance of braces and LaTeX environments. Translator's notes are outside the displays; formulas in the notes use `\ensuremath` so they are not additional entries in the chunk comparison. No external sources were used.

The final `chunks.py check` and `pdflatex` compilation are both run on the receiving side. Neither program was run in this batch response.

## 26_GORDAN_II_071-080

The German chunk is the authority. The printed readings below are retained in the English LaTeX; the proposed readings appear in footnotes. The IDs match `CHECK_EVENTS.tsv`.

| ID | Printed page and location | Reading and check |
| --- | --- | --- |
| `II.67.expansion` | 72, coefficient expansion of the fundamental combinant | Read `\binom{n}{i}` for the first `\binom{n}{1}`. In the first monomial in braces, read `x_1^{n-i}x_2^i y_1^{n-k}y_2^k`. The minor on columns \(i,k\), taken in that order, subtracts the product with \(x\) from column \(k\) and \(y\) from column \(i\) from the product with \(x\) from column \(i\) and \(y\) from column \(k\). Both products carry the binomial factors indexed by \(i\) and \(k\). |
| `II.67.quadratics` | 72, last line of the determinant product for three quadratics | Read \(2(ab)(ac)(bc)(xy)(xz)(yz)\). For rows \((u_1^2,u_1u_2,u_2^2)\) the determinant is the homogenized Vandermonde product on the three row pairs. The second determinant shown has an additional factor of 2 in its middle column. |
| `II.68.minor` | 73, coefficient determinant preceding the quoted theorem | Read \((p)\), not \((n)\), for the last superscript. The superscript labels a form, and the theorem immediately below gives the corresponding minor with \((p)\). |
| `II.70.mixed-derivative` | 75, first recurrence after no. 70 (I) | The mixed derivative in the correction sum has numerator \(\partial^{k-1}i\). It is the derivative in the \(k-1\) slots of the preceding Taylor coefficient, one of whose direction factors has been differentiated. |
| `II.70.contraction` | 75, three-line calculation before no. 70 (II) | The factor contracting the outer derivative in the first line is \(\overline a_{i_{k-1}}\), from the displayed substitution for \(\delta\overline\alpha\). The inner derivative in the first line and the derivative in the second line each have numerator \(\partial^{k-2}i\). The Euler contraction multiplies that derivative by \(\nu-k+2\), its degree in the coefficients. |
| `II.70.II` | 75, no. 70 (II) | Read \(\delta^k i\), not \(\delta i^k\), for the left-hand side. Simplifying \((k-1)(k-2)!/k!\) to \(1/k\) in the preceding display gives the printed right-hand side. The recurrence is for \(k\ge 2\); \(\delta i=0\) is the initial hypothesis. |
| `II.70.coefficient-4` | 75, explicit fourth coefficient following no. 70 (II) | Notational reading: the printed \(\delta^2M\) here has to be the iteration \(\delta(\delta M)\) for the formula to follow from (II). Applying \(\delta/4\) to the displayed third coefficient gives \(-(\nu/24)i\,\delta(\delta M)\) because \(\delta i=0\). This reading does not assume that the shorthand itself was a printer's error. |
| `II.70.multiplier` | 76, sentence concluding no. 70 | Read \(M\) for \(H\). The displayed coefficients involve \(M\) and its successive derivatives; the Hessian \(H\) belongs to the earlier quartic example. |
| `II.71.condition` | 76, opening differential equation of the second proof | Read \(\delta i=0\) for \(\partial i=0\). This is the original condition transformed in no. 72, where the corresponding operator on the new form is denoted by \(\overline{\partial}\). |
| `II.71.coefficient-3` | 76, explicit third coefficient after no. 71 (I) | The same notational reading of \(\delta^2M\) applies. Substituting the displayed second coefficient into the recurrence with \(k=3\) gives \(f\,\delta(\delta M)/6\) and leaves the printed coefficients of \(fM^2\) and \(\varphi\,\delta M\) unchanged. |
| `II.72.chain-rule` | 77, regrouped chain rule before no. 72 (II) | Read \(\lambda_2\overline{\alpha}_1\), not \(\lambda_2\overline{\alpha}_2\), in the second denominator of the term multiplying \(A\). In both braces the partial derivatives are with respect to the same coefficients \(c_j=\lambda_1\overline a_j+\lambda_2\overline\alpha_j\). |
| `II.73.euler` | 78, Euler normalization of \(A,B\) | The divisor is the parameter degree of \(g\), hence \(\varrho+1\) with the notation of no. 71 (I). The Jacobian in the preceding display has parameter degrees \(1\) and \(\varrho\) in its two arguments, respectively. To check the normalization, write \(g_{\lambda_j}\) for a partial derivative. Combining the differential equation with \(g=\lambda_1B-\lambda_2A\) gives \(g\,g_{\lambda_1}=B(\lambda_1g_{\lambda_1}+\lambda_2g_{\lambda_2})\) and \(g\,g_{\lambda_2}=-A(\lambda_1g_{\lambda_1}+\lambda_2g_{\lambda_2})\). Euler's theorem gives the divisor on cancelling nonzero \(g\). |
| `II.74.term-count` | 79, count following (1) | The \(n+1\) in the explanation of the number of \(x\)-terms should be \(m+1\). The two exponent ranges in (1) give the printed total \((n+1)(m+1)\). |
| `II.74.coefficient-cube` | 79, cube of coefficient (2) | Read `s_1^{(3)n-\lambda}` in the third copy of (2). Each copy uses its own superscript on all four symbols. |
| `II.75.single-set` | 80, specialization of (4) before the display for \(E\) | Read \(h=l=0\), not \(k=l=0\). These are the exponents on the \(y\)-factors; with them zero the two degree conditions give \(g=m-\lambda\) and \(k=n-\lambda\), as required in \(E\). |
| `II.75.elementary-count` | 80, introduction to the list of elementary covariants | Read \(n+1\) for the \(n\) in “the \(n\) forms.” The list includes the exponent zero as well as the exponents 1 through \(n\). |

## Validation

The formulas, labels, page marks 71–80, and LaTeX delimiters and braces were reviewed by inspection against the supplied German chunk. The only translated text within a formula is the ordinal suffix in `\text{th}`. Mathematics added in footnotes is set with `\ensuremath{...}` so that it is not counted as part of the printed formula sequence.

- `python chunks.py check de_II_071_080.tex en_II_071_080.tex` is run on the receiving side.
- The `pdflatex` compilation with the edition's wrapper macros is run on the receiving side.

## 27_GORDAN_II_081-090

The printed readings are retained in the English LaTeX. The adjacent footnotes give the following corrections.

| Printed page and location | Statement ID | Correction and grounds |
| --- | --- | --- |
| 83, no. 79, equation (2) | `79.2` | The second term on the right should be \(\varphi_{y_1}\psi_{x_2}\), not \(\varphi_{y_2}\psi_{x_1}\). Differentiating \(\varphi\psi_{x_2}\) with respect to \(y_1\) gives the former cross term. The printed term is repeated from (1). |
| 84, no. 80, substitution into no. 79 (II) | `80.II-substitution` | Substitute \(m-k\) and \(n-k\) for \(\varrho\) and \(\sigma\). These are the orders of the polar alone; \(m-\lambda\) and \(n-\lambda\) are the orders after multiplication by \((xy)^{k-\lambda}\). The factor in (IV) agrees with the former substitution. |
| 85, no. 80, equation (V) | `80.V` | Read \(\sum C_{\lambda+1,k}\) for \(\sum_{\lambda+1,k}\). The substitution in (III) changes the coefficient's first index and leaves the coefficient in the summand, as required in (VI). |
| 85, no. 81, third line of the displayed recurrence substitutions | `81.recurrence-line-3` | Read \(C_{k-3,k}\) for \(C_{\lambda-3,k}\). Substituting \(\varrho=3\) into the recurrence gives the first index \(k-3\) on the right. |
| 86, no. 81, equation (VIII) | `81.VIII` | Read \(r_x^m s_y^n\) for \(r_y^m s_y^n\) on the left. This is the product in (III) at \(\lambda=0\), also written in the preceding display. |
| 87, no. 83, opening displayed product | `83.initial-product` | Read \(s_y^n\) for \(s_y^m\). The subsequent differentiation uses \(m\) for the total number of factors belonging to \(r\), and leaves the \(n\) factors belonging to \(s_y\) unchanged. Equation (IX) uses these same indices. |
| 87, no. 83, differentiated form of (VIII) and the following order condition | `83.differentiated-VIII` | Read \(m-k-1\) for the second factor \(m-k+1\). Differentiation in the direction \(y\) leaves the bracket fixed and produces the descending product from the polar of order \(m-k\) in \(x\). Equality \(\varrho=m-k\) is permitted; a larger value makes that term zero. |
| 90, no. 87, displayed equations following (3) and their introduction | `87.recurrence-substitutions` | The reference is to (3), not (2), and the substitutions run from index \(0\) to \(k-1\). The first equation should begin \(-m\cdot n=C_1(m+n)\), by (3) at index zero with \(C_0=1\). The sign in the ensuing product agrees with the corrected first line. |

On p. 89, the unbarred bracket notation where the text names an elementary covariant has been read as shorthand for the full covariant. In no. 87 (2) the following equality explicitly identifies the polar in question. The supplied German ends in the middle of no. 88, at the page break after `darzu-`; the English retains the continuation marker and does not close the sentence with a period.

## Validation

The English was reviewed against the supplied German page by page, including the formulas and their order, equation labels, page marks 81–90, brace balance, and LaTeX structure. Mathematics in the translator's footnotes uses `\ensuremath` to keep it separate from the source-formula comparison. No external source was fetched.

- `python chunks.py check de_II_081_090.tex en_II_081_090.tex` is run on the receiving side.
- The `pdflatex` compilation with the edition macros and supporting packages in a minimal wrapper is run on the receiving side.

## 28_GORDAN_II_091-100

The printed formulas are retained in the translation. The footnotes identify the following slips.

| Statement ID | Page and location | Printed reading and correction |
| --- | --- | --- |
| `p91.89.third-polar` | 91, no. 89, expansion before (I) | Before specialization to two symbols of the same quartic, the `k=1` term uses `(ba)` with `(xy)`, not `(ab)` with `(xy)`. The evaluated term should read `\frac{2}{4}[(ab)^2(ba)a_xb_x]_{y^2}(xy)`: the polar index is `2-k+1=2`. Subtracting the normalized third polar from the left-hand side gives half of `(ab)^2 a_y b_y(b_xa_y-a_xb_y)`, confirming both the bracket order and the polar. The odd covariant and its polar vanish here. |
| `p92.89.VIII` | 92, no. 89, expansion by (VIII) before (4) | Read `(\overline{ab})^k_{y^{3-k}}` in the sum. With the external bracket the power is `1+k`; `k=1,3` give the displayed coefficients `3/2,1/4`. |
| `p94.91.ordering` | 94, no. 91, ordering inequality | Read `\mu\geqq\varkappa\geqq\lambda`. Relabelling cannot change a tie for the largest exponent; no. 92 uses such ties. |
| `p95.92.4.k` | 95, no. 92, case 4, first alternative | Read `\varkappa` for `k`, the middle exponent of (I). |
| `p95.92.5.k-at-4` | 95, no. 92, case 5, clause with `\mu=4` | Read `\varkappa=\lambda=0` for `k=\lambda=0`. |
| `p95.92.5.k-at-3` | 95, no. 92, case 5, clause with `\mu=3` | Read `\varkappa=1` for `k=1`. The same footnote covers all three occurrences. |
| `p95.92.P4-average` | 95, no. 92, half-sum for `P_4` | The brace should be `(ac)b_x-(bc)a_x`, not `(ac)b_x-c_x(ab)`. Interchanging `a,b` gives the corrected second term; the brace is `(ab)c_x`, yielding `fi/2`. |
| `p95.92.P5` | 95, no. 92, first line for `P_5` | Read `c_x^3` for `c_x`. Two bracket occurrences and three linear occurrences give the required five occurrences of `c`. The cyclic average agrees with this reading. |
| `p96.92.P6` | 96, no. 92, inline restatement of `P_6` | Read `a_x` for `a_x^3`, as in the definition on p. 95 and in the transvectant calculation that follows. |
| `p96.92.P10-to-P11` | 96, no. 92, case 6, asserted reduction to `P_{11}` | The slip is in the stated averaging identity, not in the expression for `P_{11}` itself. The `b,c` half-difference, not the half-sum, is `-P_{11}/2`. The corrected reduction, `p96.92.P10-to-P11.corrected`, is `P_{10}=P_8`, obtained by the `a,b` half-sum as in the footnote. The printed inference cannot hold: for `f=x_1^5+x_2^5`, one gets `P_{10}=x_2^5-x_1^5` but `P_{11}=0`. The list of independent forms is unaffected. |
| `p97.92.P13-ab` | 97, no. 92, first half-sum for `P_{13}` | Read `\frac12(i,f)^2` at the end: the product before it is half of `P_{12}`. |
| `p97.92.P13-bc` | 97, no. 92, second half-sum for `P_{13}` | The last term should be `-\frac12(ab)^2(ac)^2(bc)^2a_xb_xc_x`, by the bracket identity on p. 92. |
| `p97.92.P14` | 97, no. 92, conclusion for `P_{14}` | Read `P_{14}=-2P_{13}=-(i,f)^2=(ab)^2(ac)^2(bc)^2a_xb_xc_x`. The two corrected half-sums give these values. |
| `p97.93.quintic-list` | 97, no. 93, list of six quintic covariants | The point after `f\cdot i` should be a comma. The six entries are those listed on p. 94. |
| `p98.93.factorial` | 98, no. 93, count in the symmetrization | Read `m!` for `\mu!`, since there are `m` roots to permute. |
| `p98.93.third-root` | 98, no. 93, third root of the cubic | The minus sign should be an equals sign, in agreement with the general root formula and the first two specializations. |
| `p100.94.VIII-y2` | 100, no. 94, first use of (VIII) after (11) | Read subscript `y^2` for `y2`. The first term is the second polar of the cubic, of bidegree `(1,2)` in `x,y`. |
| `p100.94.cubic` | 100, no. 94, hypothesis immediately after that expansion | Read `p_x^2\alpha_{1x}=B_x^3` for `p_x^2\alpha_x=B_x^3`, by (3). |

The spelling slip in the German heading of no. 89 is already marked in the source comment and is translated as “transvectants.”

## Checks

The formula sequence, equation labels, page marks 91–100, braces, and LaTeX structure were reviewed by inspection against the supplied German. The final `chunks.py check` and `pdflatex` compilation are run on the receiving side.

## 29_GORDAN_II_101-110

The English retains the readings of the supplied checked German transcription. Corrections are proposed only in notes, not in the translated formulas. No outside source was fetched. Unnumbered expressions are identified below by their place in the argument and have local IDs in the check log.

| Page and locus | Statement ID | Reading and reason |
| --- | --- | --- |
| 101, polar expansion and substituted display in the derivation of (14) | `II.101.14.proof` | The first polar is \((\alpha_{1y}p_{1x}^2+2\alpha_{1x}p_{1x}p_{1y})/3\). Subtracting it from the indicated polar term gives \(+\frac13(\alpha_1p_1)p_{1x}(xy)\), not the printed \(\frac12\) multiple. After the substitutions the coefficient of \((B\Delta)^2(\alpha_1p_1)(p_1B)\) is \(+\frac13\), not \(-\frac12\). The term vanishes in either case, so (14) is unaffected. |
| 101, no. 95, schematic product \(\overline Q\) | `II.101.95.Qbar` | Use separate labels for the exponents of the linear factors. The requirement stated in the text is equality of total degrees in the roots, not equality of selected bracket and linear exponents. |
| 103, no. 96, sum for \(G_i\) | `II.103.96.Gi` | A varying transvectant superscript is understood, as in (2); the cited decomposition does not restrict the order to one. |
| 103, no. 97, definition of \(N\) | `II.103.97.N` | Read \(b_x^{n-\mu}\) for \(b^{n-\mu}\), as the substitution and the display on p. 104 require. |
| 104, no. 97, input for \(N\) before (VIII) | `II.104.97.N-input` | Read \(b_y^\mu\) for \(b_y\); the substitution makes \(\mu\) brackets. The displayed application of (VIII) already has this power. |
| 104, no. 97, input for \(N_1\) | `II.104.97.N1-input` | Read \(\alpha_1\) in the bracket and \(\alpha_{1y}\) for the final linear factor. The stated substitution produces \((-1)^{\mu+1}N_1\), since \((ab)^\mu(\alpha_1 b)=(-1)^{\mu+1}(ba)^\mu(b\alpha_1)\). |
| 104, no. 97, second application of (VIII) | `II.104.97.N1-polar` | The denominator \(n-k+3\) should be \(n-k+2\): the total order being polarized is \((n-k+1)+1\). |
| 104, no. 97, application of no. 96, (4) | `II.104.97.eq4-use` | Substituting \(k-1\) for \(k\) in (4) gives \(\frac{n+1}{n-k+2}(A\alpha_1)^{k-1}A_x^{n-k+2}\). Both the denominator and the exponent differ from the printed replacement. |
| 104, no. 97, (1) | `II.104.97.1` | The term in \(N\) on the left is \(+\frac{n-k-\mu+1}{n-k+2}N\), since \((xy)\) gives \(-b_x\) before the term is transferred. On the right use the denominator \(n-k+2\) and the exponent \(n-k-\mu+1\) on \(A_x\), from polarizing the corrected replacement \(\mu+1\) times. |
| 104, no. 97, (2) | `II.104.97.2` | Read \((-1)^{\mu+1}N+\frac{n-\mu}{n+1}N_1=(Aa)^{\mu+1}(a\alpha_1)^{k-1}A_x^{n-\mu}a_x^{n-k-\mu}\). This follows by moving the term in \(N_1\) from the right to the left of the earlier display for \((-1)^{\mu+1}N\). |
| 106–107, no. 98, proof of (II) | `II.106-107.98.II` | In the starting product use \(a_y^{2\mu+1}a_x^\lambda\) in place of \(a_y^{2\mu+\lambda+1}\). After one \((yx)\) factor has been taken out, the first surviving polar then has the required order \(2\mu\) in \(y\). In the resulting congruence use \((ac)^{2\mu+1}a_x^\lambda\) in place of \((ac)^{2\mu+\lambda+1}\); this also restores degree \(n\) in \(c\). Insert the missing \(\equiv\) before “Const.” and the missing \(0\) in the following inline congruence. |
| 107, no. 98, reference back to (I) in the proof of (III) | `II.107.98.III.ref` | The earlier term is \(G_0\), with polar term \(\bar G_0\). The doubly barred symbol denotes the different polar term introduced on p. 107. |
| 107, no. 98, \(P\) and congruence in the proof of (III) | `II.107.98.III` | In both expressions the exponent of \(b_x\) should be \(2\mu+1-\varrho\), as in the polar term. Substitution for \(y\) leaves this exponent unchanged; the printed power makes the degree in \(b\) two too small. |
| 108, no. 98, congruence for \(G\) following (IV) | `II.108.98.IV.G` | Read \(G-U\) rather than \(G-\dot U\). The preceding appeal to no. 44 and the following use of (IV) both concern \(U\). |
| 108, no. 98, congruence explaining the display for \(U_1\) | `II.108.98.U1` | Supply \(\equiv\) between \(G-U_1\) and \(0\) in the inline justification. In the displayed formula for \(U_1\) itself, \(\equiv\) is already supplied in the German transcription on the basis of a faint printed trace. |
| 108, no. 99, (3) | `II.108.99.3` | Read \(\lambda\alpha_x^2\) for \(\lambda\alpha^2\); the expression is the square of the linear form, as the conclusion on p. 109 states. |
| 108, no. 99, Jacobian in the proof of (3) | `II.108.99.3.Jacobian` | The quadratic in the prose has bracket exponent \(n-2\), not \(n-1\). In the displayed Jacobian the last linear factor is \(a_x\), not \(\alpha_x\): the first transvectant uses one of the two factors of \(a_x\), leaving the other. The resulting product vanishes by (2). |
| 109, no. 99, ratios in the proof of (3) | `II.109.99.3.ratios` | Restore the bars on the \(c_i\) in the ratios, which are formed from the barred coefficients in the two preceding equations. |
| 109, no. 99, expansion by (VIII) | `II.109.99.VIII` | The numerator of the coefficient of \((yx)^3\) is \(\binom{n-1}{3}^2\), not the square of \((n-1)/3\). Both remaining blocks have order \(n-1\) and contribute a binomial coefficient for the index 3. |
| 109, no. 99, last displayed identity | `II.109.99.elimination` | Read \(6\) for \(\sigma\). The order in \(x\) of that summand is \(n+10-2\sigma\), which must equal \(n-2\). |
| 110, no. 100, recovery of the covariant | `II.110.100.recovery` | Exact recovery with \((\Phi,g^m)^m\) uses \(x_1=g_2,\ x_2=-g_1\), since \((ag)=a_1g_2-a_2g_1\). The printed sign choice recovers \((-1)^m\Phi\) instead of \(\Phi\), which does not affect representability. |
| 110, no. 100, coefficient \(\bar A_2\) of \(F\) | `II.110.100.F` | Read \(y_1^{n-2}y_2^2\) for \(y_1^{n-2}y_2\). Choosing the \(y_2\) term twice in the binomial expansion gives the missing square and preserves order \(n\). |

## Validation

The translation was reread against the German page by page. The formula sequence, page marks, brace balance, and LaTeX syntax were checked by inspection. Mathematics in the translator's footnotes uses `\ensuremath` to keep it separate from the source formula sequence.

- `chunks.py check`: run on the receiving side; not executed in the Batch API.
- `pdflatex` in the minimal wrapper: run on the receiving side; not executed in the Batch API.

## 30_GORDAN_II_111-120

The formulas retain the supplied German readings. The proposed corrections appear only in translator's footnotes. The IDs below correspond to `CHECK_EVENTS.tsv`.

| Printed page and location | Statement ID | Proposed reading and reason |
| --- | --- | --- |
| 111, no. 100, display in the assertion after (I) | `II.100.p111.claim` | Read \(i=\chi(\bar a)\) in the notation of the preceding definition: \(\chi\) takes the actual coefficients as its arguments. |
| 111, no. 101, replacement list before (1) | `II.101.p111.replacement-list` | Read \(r_\xi, t_\xi\) as two entries, the respective images of \(r_1,t_1\), not as a product. |
| 111, no. 101, (1) | `II.101.p111.eq-1` | Read \(s_\xi^{n-\nu}s_\eta^\nu\). The preceding \(G_k\) has \(s_2^\nu\), and the substitution changes the subscript but not the exponent. |
| 111, no. 101, shorthand display after (1) | `II.101.p111.shorthand` | Read \(\bar G_k=\lambda_k m^\varrho_{k,\xi}n^\varrho_{k,\eta}\) when the numerical factor is kept separate. Equation (1) includes the factor, and (2) sums the terms with it outside the symbolic powers. |
| 112, no. 101, (2a) | `II.101.p112.eq-2a` | Read the second parenthesis as \((\nu_1n_\eta^{(1)}+\nu_2n_\eta^{(2)}+\cdots+\nu_sn_\eta^{(s)})\). The expressions for \(q_1,q_2\) on p. 113 give this sum on forming \(q_\eta\). |
| 112, no. 102, count immediately after (III) | `II.102.p112.term-count` | Read “the first \(\varrho\) terms,” not “the first \(\varrho-1\) terms”: the absent terms have indices \(0,\ldots,\varrho-1\). |
| 113, no. 103, final display | `II.103.p113.omega-right` | With the unnormalized operator defined in no. 103, the left member is \(i\,\Omega((\xi\eta)^\varrho)\). For \(\Delta=(\xi\eta)\), the difference of the two products of first derivatives is \(\Delta\), and the difference of the two mixed second derivatives is \(2\). The product rule gives \(\Omega(\Delta^\varrho)=\varrho(\varrho+1)\Delta^{\varrho-1}\) without an additional prefactor. |
| 114, no. 103, first display | `II.103.p114.omega-left` | Read \(\Omega(p_\xi^\varrho q_\eta^\varrho)\) at the left, with no prefactor. Differentiating once in each parameter set already produces \(\varrho^2\). |
| 114, no. 103, factorial identity | `II.103.p114.iterated` | Read \((pq)^\varrho\) in place of \((pq)^2\). Each application lowers both powers by one and contributes one factor \((pq)\). |
| 114, no. 103, formula for \(i\) after the factorial identity | `II.103.p114.solved` | Read \(i=(pq)^\varrho/(\varrho+1)\), not a bracket with second entry \(\varrho\). Cancelling the factorials gives the coefficient \(1/(\varrho+1)\); the bracket remains \((pq)\). |
| 114, no. 104, symbolic expression for \(f\) | `II.104.p114.original-form` | Use a single equality sign before “etc.” to continue the chain of symbolic representations. |
| 114, no. 104, display for \(F\) following (I) | `II.104.p114.transformed-form` | Raise the parenthesized linear expression to the \(n\)-th power and use a single equality sign before “etc.” Substitution (I) sends \(a_x\) to the linear expression, and thus sends \(a_x^n\) to its \(n\)-th power. |
| 116, no. 105, (2) | `II.105.p116.eq-2` | Read \(\varrho\) for \(\varphi\) in the second term. Differentiating the product in the preceding display leaves the prefactor \(\varrho\) on the term where the derivative falls on \(\partial\Delta/\partial\xi_1\), as in (3) with interchanged indices. |
| 117, no. 106, heading | `II.106.p117.heading` | Read \(\lambda\) and \(\tau\) as the two constant parameter sets. The differentiation already involves \(\xi,\eta\), and (8)–(9) introduce differentiation in \(\zeta\). |

## Validation

The translation was reviewed against the German page by page. Formula order, `\weq` labels and arguments, `\weberpage` marks, brace balance, and LaTeX environments were checked by reading. Mathematical expressions in translator's footnotes use `\ensuremath` so they are not counted as source formulas by the comparison script.

- `python chunks.py check de_II_111_120.tex en_II_111_120.tex` is run on the receiving side.
- Compilation with `pdflatex` in a minimal wrapper is run on the receiving side.

## 31_GORDAN_II_121-130

The equations retain the German reading. The following entries identify the proposed readings and the checks behind the LaTeX footnotes. The two bracket orders are distinguished using \((ap)=a_1p_2-a_2p_1\).

| Statement ID | Page and location | Printed reading and proposed reading |
| --- | --- | --- |
| `II.108.p122.setup` | 122, no. 108, equations \(A_1=0\) through \(A_4=0\) and quadratic example | “Right-hand side” should be “left-hand side”: subtracting \(\varrho i\) puts zero on the right. The displayed \(-2i\) in the example is valid for the first power of the discriminant. For the \(m\)th power, the diagonal operator gives \(2mi\), and the term would be \(-2mi\). |
| `II.108.p123.commutator` | 123, no. 108, expanded commutator and its reduction | In the last line of the long display, the second brace lacks the factor 2 on its first term if one merely collects the preceding printed lines. There are also earlier errors in the calculation. Write \(D_1=2\bar a_0\partial_{\bar a_0}+\bar a_1\partial_{\bar a_1}\), \(D_2=2\bar a_1\partial_{\bar a_0}+\bar a_2\partial_{\bar a_1}\). The first operator is \(D_1-2\), not \(D_1-2i\). The product rule on the coefficient factors gives \([D_1,D_2]=-D_2\); the second derivatives and the terms from the constant \(-2\) cancel. The resulting equation is \(0=-A_2\), not \(0=2(1-i)A_2\). The stated example of closure still holds. |
| `II.109.p124.IV` | 124, coefficient list and (IV) | The list and the coefficient factors \(a_0^{(\lambda)},a_1^{(\lambda)}\) in the third row need bars, as the equations use the normalized coefficients. The order appearing in the first two rows of the \(\lambda\)th summand is \(n_\lambda\), not a fixed \(n\). These are the four operators of (III) summed over the separate coefficient sets. |
| `II.109.p125.V` | 125, (V) | Read \(n_\lambda\) wherever \(n_s\) occurs in the inner limits or factors: the inner sum is over the coefficients of the \(\lambda\)th form. |
| `II.109.p125.weight` | 125, weight formula following (V) | The first sum is \(\sum_{i=1}^s\mu_i n_i\), not \(\sum_{i=1}^s\mu_i\nu_i\). Adding the diagonal operators yields \(n_i\) times the coefficient Euler operator of the \(i\)th form, and the variable Euler operators give the subtracted \(\sum\nu_i\). The printed specialization to one form also confirms this. |
| `II.110.p126.references` | 126, no. 110, three references to (I) | These references should point to (II), the differential system in \(\xi,\eta\). The transformation identity (I) is the conclusion being proved, not a second formulation assumed at the outset. |
| `II.110.p126.1` | 126, side-by-side systems, last row of the \(J\) system (1) | The derivative paired with \(\eta_2\) is \(\partial J/\partial\eta_2\), not \(\partial J/\partial\eta_1\). The corrected row is the diagonal \(\eta\) equation of (II) and agrees with the parallel \(K\) row. |
| `II.110.p127.identity` | 127, no. 110, identity specialization before \(L=i\) | The last condition should be \(\eta_1=0\), not the second, contradictory condition on \(\eta_2\). This gives the identity substitution and \(\Delta=1\). |
| `II.111.p127.Euler` | 127, no. 111, Euler identity | The second denominator is \(\partial\bar a_1\), not \(\partial a_1\); each coefficient is paired with its own partial derivative. |
| `II.112.p128.discriminant` | 128, no. 112, cubic discriminant | In the final term inside the bracket, \(a_2^2\) should be \(\bar a_2^2\), the square of the normalized coefficient. |
| `II.112.p128.evectant` | 128, no. 112, expanded cubic evectant | Bar all the coefficient letters in the expansion and put a minus sign before the parenthesis multiplying \(x_1^3\), by the \(k=3\) term of no. 111. The symbolic last line also needs a minus sign: replacing \(d\) in \((ab)^2(cd)^2(ad)(cb)\) as in no. 111 gives \(-(ab)^2(cb)c_x^2a_x\). The bracket factors are preserved under the symbol relabelings \((ac)(bd)\) and \((ab)(cd)\), including their signs; the four substitutions give equal terms. |
| `II.113.p128.evectant` | 128, no. 113, symbolic substitutions and repeated cubic formula | In the component order \((a_2,a_1)\), or the corresponding order for another symbol, the replacement pair for the convention of no. 111 is \((-x_1,x_2)\). Reversing both signs does not affect the quadratic replacement but negates the cubic one. The repeated cubic formula accordingly needs \(-4\), not \(4\). |
| `II.114.p129.VI` | 129, (VI), first and fourth rows | Factoring the preceding binomial sum gives \(na_1p_2(ap)^{n-1}\); in the fourth row the same calculation gives \(-na_2p_1(ap)^{n-1}\). Expressing these in the printed order \((pa)\) requires multiplying the printed right-hand sides by \((-1)^n\). The zero equations are unchanged in content. |
| `II.114.p129.VII` | 129, (VII), first row and statement following it | The bracket in the first row is \((ap)^n\). Its expansion is the coefficient Euler sum, and hence equals \(\mu i\) in the normalization of no. 111. The statement that the transvectant recovers \(i\) is therefore up to a numerical factor in this normalization, just as the quadratic example recovers \(2f\). The zero in the second row is unaffected by bracket order. |
| `II.115.p129.2` | 129, no. 115, (2) | The two vanishings come from the two different cross derivatives in (1). With \(p\) the evectant in the \(f\) coefficients and \(q\) the evectant in the \(\varphi\) coefficients, read \((p\alpha)^n=(qa)^n=0\). With \(p\) fixed, \((ap)^n=\mu_f i\) by Euler's theorem and need not vanish. |
| `II.115.p130.derivatives` | 130, no. 115, substitution in the resultant evectant | For normalized coefficients the derivative at a common root is proportional to \(\binom nk\xi^{n-k}\), not \((-1)^k\xi^{n-k}\). Differentiate the product of the evaluations of \(f\) at the roots of the fixed form \(\varphi\). At a common root only the derivative of the vanishing factor can survive; if several factors vanish, all terms are zero. The displayed evectant then becomes \(c(\xi x_2-x_1)^n=\bar c\,\xi_x^n\). The argument on this locus is not by itself a proof of the combinant identity for arbitrary \(f,\varphi\). |
| `II.115.p130.evaluation` | 130, no. 115, evaluation of \((\varphi,p)^n\) | The homogeneous evaluation is \(\varphi(\xi_2,-\xi_1)\). With the stated affine coordinate, this is \((-\xi_1)^n\varphi(\xi,1)\); if \(\varphi(\xi)\) is read affinely the displayed equality omits that factor. It does not affect the vanishing or the subsequent argument for \(\chi\). |

## Verification

Read the English against the supplied German page by page. Checked the source formulas in sequence, including display labels, subscripts, overlines, signs and inline formulas; ordinal suffixes in `\text{...}` are translated. Checked the ten `\weberpage` marks, braces and environments, and the pairing of the source `\footnotemark` and `\footnotetext`. The last sentence remains a continuation. Mathematics introduced by translator's notes uses `\ensuremath` to keep it separate from the source formulas in the comparison.

- `python chunks.py check de_II_121_130.tex en_II_121_130.tex`: run on the receiving side.
- `pdflatex` with the minimal wrapper and edition macros: run on the receiving side.

No external source or translation was fetched.

## 32_GORDAN_II_131-140

- **II.117 — p. 134, display after “we obtain” and the following sentence.** The printed polar subscript `y^\mu` should read `y^n`, and the ensuing `P_y^\mu` should read `P_y^n`. The preceding display for `\mathbf{N}` has the `y^n` polar, and adding `\mathbf{M}` changes only the multiple of `(xy)`. The evectant defined on p. 132 is of order `n` in `y`; `\mu` is the degree of the original relation in the coefficients. Both printed occurrences are retained.
- **II.120.I — p. 137, (I); II.121 — p. 138, opening reference to (I).** The unbarred `a_0` and `a_1` in (I) should be read as `\overline{a}_0` and `\overline{a}_1` in the notation of no. 119. At `y=(1,0)`, the quadratic gives `f(y)=\overline{a}_0`, its first polar gives `f_y=\overline{a}_0x_1+\overline{a}_1x_2`, and `(xy)=-x_2`. The unbarred denominator in no. 121 carries over the same notation. The expressions are retained as printed.

## Verification

- Compared the English with the German page by page, including the continuation across page boundaries. Checked the formula sequence, equation labels, all ten `\weberpage` marks, braces, and LaTeX environments by inspection. The footnotes are outside the source formulas.
- The final `python chunks.py check de_II_131_140.tex en_II_131_140.tex` run and the `pdflatex` compilation in the minimal wrapper are both run on the receiving side.

## 33_GORDAN_II_141-150

The printed readings are retained. The corrections below are given in footnotes in the translation.

| Statement ID | Printed page and locus | Misprint and correction |
| --- | --- | --- |
| `II.143.128.product` | p. 143, no. 128, display after multiplication of the two equations | The first term on the right should be \(a_x^2\alpha_y^2\), not \(a_x^2\alpha_x^2\). The product of the sum and difference gives \(a_x^2\alpha_y^2-a_y^2\alpha_x^2\), in agreement with the opening display on p. 144. |
| `II.145.129.det` | p. 145, no. 129, Remark, determinant after (2) | The last two entries in the second row should be \(\bar\alpha_1,\bar\alpha_2\), not \(\alpha_1,\alpha_2\). Expansion along the last row then gives the three coefficients stated immediately below the determinant. |
| `II.146.130.expansion` | p. 146, no. 130, first line of the Jacobian expansion after (I) | \(\lambda_2 s_x^3\) should be \(\lambda_2 s_x^2\), the term in (I) used in the bilinear expansion on the next line. |
| `II.146.130.1.ref` | p. 146, no. 130, reference introducing (1) | The reference “no. 126 (2)” should be to no. 127, (2), which lists the two vanishing relations proved in no. 125, (7). |

The translation was checked against the German page by page, including formula order, equation labels, page marks, and LaTeX brace and environment balance. The `chunks.py check` command and the `pdflatex` compilation are both run on the receiving side; neither was executed here.

## 34_GORDAN_II_151-160

The printed readings are retained in the translation. The proposed corrections are in translator's footnotes.

| Printed page and location | Statement ID | Proposed reading and check |
| --- | --- | --- |
| 152, no. 135, first identity in the elimination | `II.135.elimination.1` | Read \(\bar a_2x_2^2\), not \(a_2x_2^2\). The expansion of \(f\) in its barred coefficients gives the first row of the determinant on p. 153. |
| 153, no. 135, first determinant for the minor multiplying \(f\) | `II.135.cofactor.1` | Read \(y_2{}^2\) in the first position of the bottom row. Deleting the first row and last column preserves the bottom row's first three entries, \((y_2{}^2,-y_1y_2,y_1{}^2)\). |
| 153, no. 135, substitution immediately before (IVa) | `II.135.IVa.substitution` | Read \(a_1(=b_1)\) for the replacement of \(y_2\). With \(y_1=-b_2\), the required bracket is \(x_1b_1+x_2b_2=b_x\). |
| 154, no. 135, first determinant before (V) | `II.135.V.det-x` | The bottom right entry is \(x_1{}^2\), not \(x_2{}^2\). The minor for \(\vartheta_1(y)\) on p. 153 gives the row after replacing \(y\) by \(x\). |
| 154, no. 135, second determinant before (V) | `II.135.V.det-y` | The first two entries of the top row are \(\overline{\alpha_2}\) and \(-2\overline{\alpha_1}\). Reversing the columns of the determinant for \(\vartheta_1(y)\) and multiplying the middle column by \(-2\) gives the entire determinant for \(2\vartheta_1(y)\), with the bars intact. |
| 154, no. 135, first horizontal border before (VI) | `II.135.VI.border-x` | Read \((x_2{}^2,-x_1x_2,x_1{}^2)\). Its scalar product with the reversed and scaled coefficient row \((\bar a_2,-2\bar a_1,\bar a_0)\) gives \(f(x)\); its scalar product with the \(y\)-border gives \((xy)^2\). |
| 156, no. 137, definitions of the conjugate Jacobians | `II.137.jacobians` | Read \(\vartheta_1=(f_2,f_0)\) to retain the cyclic order of no. 136 and the equalities used in no. 138. With the printed order, the middle invariant in the chain for \(R_{012}\) takes the opposite sign. The vanishing argument of no. 137 itself is unaffected. |
| 157, no. 138, condition immediately before the pencil \(F\) | `II.138.pencil.coeff` | Read \(\bar\alpha_1=0\). Substituting \(\bar a_0=\bar a_2=0,\ \bar a_1=1\) gives \(A_{f_0f_1}=-2\bar\alpha_1\). |
| 157, no. 138, condition \(A_{f_1f_2}=0\) | `II.138.pencil.transvectant` | Read \(\bar\alpha_0\bar\alpha_2'+\bar\alpha_0'\bar\alpha_2=0\) on the right. The term involving the middle coefficients vanishes for two members of the pencil. |
| 158, no. 138, numerical determinant for \(R_{012}\) | `II.138.constants.det` | The last row is \((i,0,i)\), from the printed \(f_2\) on p. 157, and the last member of the chain is \(-2c_2\), not \(-2c_3\). The printed row is proportional to the second row and gives zero; the corrected determinant gives \(2i\). |
| 158, no. 138, displayed values of the constants | `II.138.constants.value` | The cyclic convention gives \(c_0=c_1=c_2=-i\), from \(2i=-2c_j\). Direct normalized Jacobians of the three displayed forms give the same values. With the printed order of the middle Jacobian, the values are instead \(c_0=c_2=-i,\ c_1=i\). |
| 160, no. 140, reduced determinant in \(\sigma\) | `II.140.reduced-det` | Row 3, column 4 is \(0\). After scaling the original matrix by \(1/\varrho\), subtraction of the first column from columns 2–4 and extraction of \(1-\sigma\) from each of them gives \(-I_3\) in the lower right. The corrected reduced determinant is \(-(\sigma+3)\), yielding the printed vanishing equation. |
| 160, no. 141, five coefficient conditions obtained from (I) | `II.141.conditions-I` | Multiply each of the first four invariant labels on the left by \(1/2\). Those four equations have been divided by two, unlike the fifth. The subsequent coefficient values and equations (II) follow from the normalized equations. |

## Verification

The formulas, page markers, braces, and LaTeX structure were checked by reading the translation against the supplied German, page by page. Both `python chunks.py check de_II_151_160.tex en_II_151_160.tex` and compilation with `pdflatex` are run on the receiving side; neither was executed in this Batch response.

## 35_GORDAN_II_161-170

The supplied German TeX is the authority. The readings below are given in notes, not substituted for the printed mathematics. The repeated no. 142 is retained. No external source was consulted. The suffix `.R` in the check log identifies the reading explained here in place of, or as a clarification of, the printed one.

| Statement ID | Page and location | Reading and check |
| --- | --- | --- |
| `II.161.W` | 161, display for \(W\) | Read \(-7x^3y^3\) for \(-8x^3y^3\). After the indicated substitution the first quadratic is \(3xy\); the other three have product \((x^3-8y^3)(x^3+y^3)\), by taking products over the three cube roots of unity. |
| `II.162.I-parameter` | 162, first Remark, parameter of (I) | The prose has \(C\) where the displayed equation uses \(c\). They denote the same parameter. |
| `II.162.resolvent-roots` | 162, first Remark, roots of the resolvent | In the variable \(z\) of the cubic introduced on p. 161, the roots are \(\varphi_{ik}^2\), not the pair sums \(\varphi_{ik}\) themselves. |
| `II.166.icosahedron-factored` | 166, first display | Read \(x_1^5\) for both occurrences of \(x^5\). Put \(s=\varepsilon+\varepsilon^4\), \(t=\varepsilon^2+\varepsilon^3\); then \(s+t=-1\) and \(st=-1\). The scaled quadratics on p. 165 factor as \(\varepsilon^j(x_1-s\varepsilon^{-j}x_2)(x_1-t\varepsilon^{-j}x_2)\), \(0\le j\le4\). |
| `II.166.icosahedron-expanded` | 166, second display | The middle term in the parentheses is \(11x_1^5x_2^5\). Expanding the corrected factors gives this coefficient from \(s^5+t^5=-11\) and the final minus sign from \((st)^5=-1\). |
| `II.166.3` | 166, identity (3) | The sixth power sum does not vanish identically for the displayed forms. With \(B=x_1x_2\), \(\psi_0=\sqrt5 B\) and \(\psi_{j+1}=\varepsilon^j x_1^2+B-\varepsilon^{-j}x_2^2\), summing the sixth powers over the latter five retains only exponents \(0,\pm5\) of \(\varepsilon\). The contributions are \(205B^6\) and \(30B(x_1^{10}-x_2^{10})\), respectively. Adding \(\psi_0^6=125B^6\) gives \(30B(x_1^{10}+11B^5-x_2^{10})=6\sqrt5\prod_{i=0}^5\psi_i\). |
| `II.166.4` | 166, identity (4) | The coefficient should be \((\sqrt5-5)/25\). Summing the five cubes over the nonzero indices gives \(-25B^3\), and \(\psi_0^3=5\sqrt5 B^3\). The sum inside the parentheses on the right is \(5B\). |
| `II.166.sextic-z` | 166, expanded sextic in \(z\) | Equations (1) and (2) give zero coefficients for \(z^5\) and \(z^4\), as printed. Newton's identities give the coefficient of \(z^3\) as \(-\frac13\sum\psi_i^6=-2\sqrt5\prod\psi_i\), not zero. Thus the polynomial should read \(z^6+dz^3+az^2+bz+c\), with \(d=-2\sqrt5\prod\psi_i\). |
| `II.166.5` | 166, equation (5) | For nonzero \(a\), the stated rescaling gives \(y^6+(d/a^{3/4})y^3+y^2+b'y+c'=0\), with powers taken using the chosen fourth root. The corrected coefficients have \(c'=(d/a^{3/4})^2/20\), since \(c=(\prod\psi_i)^2\). The printed omission in (5) follows from the omission in the preceding sextic, not from the rescaling. |
| `II.167.theta-polars` | 167, five equalities for the polars and the ensuing identification | Polarizing the five scaled quadratics on p. 165 gives a mixed term \((x_1y_2+x_2y_1)/2\). With the printed assignments this yields the correction in the footnote, while the equality for \(f_{0y}\) holds. To identify the series with individual polars up to numerical factors, one could instead set \(A_1=(x_1y_2+x_2y_1)/2\); the five series then equal \((\sqrt5/2)f_{j+1,y}\), and \(\Theta(q^{25})=\tfrac12 f_{0y}\). |
| `II.167.143-cubic` | 167, no. 143, first display | Read \(3\bar a_1x_1^2x_2\) for \(3\bar a_1x_1x_2\), and \(c_x^3\) for \(c_x^5\). Both corrections follow from homogeneity of order three and the symbolic representation of the same cubic by each letter. |
| `II.169.144-pi` | 169, conclusion of no. 144 | The immediate reduction on p. 168 is that of \(\Pi\). The lowercase \(\pi\) is reducible in turn, so the printed conclusion is true even though it uses the symbol for the mixed polar rather than the form directly reduced. |
| `II.170.146-polar3` | 170, introduction to no. 146, equation (3) | The form being polarized is \(\Delta_x^2\), not \(\Delta_x\). Equation (3) itself agrees with polarization: the two terms of the normalized polar of \((ab)^2a_xb_x\) are equal by interchange of \(a\) and \(b\). |

The corrected readings for the power sums, the sextics, and the theta-polars are calculations from the displayed forms. They do not presume that the discrepancies can all be attributed to the compositor.

## Verification

The English was reread against the German page by page. The formulas, equation labels, page marks, brace nesting, and LaTeX structure were checked by inspection. The `chunks.py check` command and the `pdflatex` compilation are run on the receiving side; neither was executed in this run.

## 36_GORDAN_II_171-180

The English TeX retains the supplied readings in the formulas. The footnotes identify the following corrections and normalization qualifications.

| Statement ID | Printed location | Note |
| --- | --- | --- |
| `II.171.147.polar` | p. 171, no. 147, first polar of \((f,Q)^2\) | The normalized polar is \(\tfrac12(aQ)^2(a_xQ_y+Q_xa_y)\). In the quadratic \(a_xQ_x\), the coefficient of the increment is the sum of the two terms, and the normalized polar is half that coefficient. Both expressions vanish here, so the subsequent addition is unaffected. |
| `II.172.147.reducent` | p. 172, conclusion of no. 147 | Read \((QQ')\) for the bracket factor called a reducent. The comma in the printed \((Q,Q')\) denotes a transvectant, whereas the heading and the argument concern the bracket. |
| `II.174.151.f1` | p. 174, no. 151, display defining \(f_1\) | Read \(f_1=a_1a_x^2\). The normalized first derivative of \(a_x^3\) in \(x_1\) is quadratic, as is the displayed \(f_2\). |
| `II.174.151.jacobian` | p. 174, no. 151, second symbolic display for \(\vartheta\) | Read \(-(ab)a_xb_x b_1a_2\). Interchanging \(a,b\) reverses the bracket and sends \(a_1b_2\) to \(b_1a_2\). Adding the two expressions then yields \(2\vartheta=(ab)^2a_xb_x\), as in the next display. |
| `II.176.153.scale` | p. 176, no. 153, comparison with no. 152 after the two cube equations | The factor relating the new linear forms to the earlier ones is \(\sqrt[3]{1/2}\), up to a cube root of unity. The equations halve the cubes, not the linear forms. |
| `II.177.153.cubic` | p. 177, no. 153, cubic in \(a,b,c,d\) | Read \(3bx_1^2x_2\) for the first middle term. With this reading the normalized second derivatives in the two variables are \(ax_1+bx_2\), \(bx_1+cx_2\), and \(cx_1+dx_2\) (each divided by six relative to the corresponding ordinary second derivative). Their Hessian determinant gives the next display. |
| `II.177.153.hessian_factorization` | p. 177, no. 153, factorization of \(\tfrac12\Delta\) below the quadratic formula | The quadratic has leading coefficient \(ac-b^2\), whereas the product of the two displayed linear factors has leading coefficient \(\mu_1\mu_2\). The prefactor is therefore \((ac-b^2)/(\mu_1\mu_2)\), or \(1/(2\mu_1)\) when both denominators are used as printed. The printed \(1/\mu_1\) is valid if \(\mu_2\) is normalized to \(ac-b^2\). |
| `II.180.158.1` | p. 180, no. 158, equation (1) | The right-hand side should be \(-\tfrac32(\Delta,\Delta)^2-\tfrac14i\cdot\Delta\) with the printed left-hand side. The substitution giving \(b_y=(b\Delta)\) gives \((xy)=-\Delta_x\); the first and third powers of \((xy)\) both contribute a minus sign. Alternatively, reverse the bracket on the left and keep the printed right-hand side. |

## Validation

- The formulas, labels, page marks, braces, and LaTeX structure were compared by inspection.
- `python chunks.py check de_II_171_180.tex en_II_171_180.tex` is run on the receiving side.
- Compilation with `pdflatex` is run on the receiving side.

## 37_GORDAN_II_181-190

The formulas and references in the English body retain the supplied readings. The corrections below are proposed in footnotes rather than made in the formulas.

1. **P. 181, no. 158 (2) — `II.158.2`.** The right-hand side should be \(-jf/2\). With \(y=(a_2,-a_1)\), one has \(b_y=(ba)\) and \((yx)=a_x\). Applying this substitution to (1) and multiplying by \(a_x^3\) gives \(jf/2\) with \((ba)\) on the left; the printed left-hand side uses \((ab)\). This correction does not change the independently recovered identity (3) on p. 188.

2. **P. 183, no. 162, determinant for \(2t^2\) — `II.162.det`.** The middle entry is \((\Delta,\Delta)^2=jf/3-i\Delta/6\), by no. 158 (3), not \(jf/6-i\Delta/6\). Expansion with the corrected entry gives the following printed expression for \(2t^2\).

3. **P. 184, no. 164 (1) — `II.164.1`.** The bracket power is \((ab)^2\), without the subscript \(x\). It is the result of substituting \(y_1=b_2,\ y_2=-b_1\) in \(a_y^2\) in no. 163 (III).

4. **P. 184, no. 164, substitution before (2) — `II.164.subst-2`.** Read \(y_1=\Delta_2',\ y_2=-\Delta_1'\). This is the preceding substitution with the symbol \(b\) replaced by the symbol \(\Delta'\).

5. **P. 184, no. 165, first two displays after (5) — `II.165.symbolic` and `II.165.transvectant`.** The right-hand side of the first display is \(3(tt')^2 t_x^4 t_x'^4\): in (II), the substitution for \(y\) turns \(t_y^2\) into the square of the symbolic bracket, while \((yx)\) contributes one factor \(t_x'\) and the remaining three come from multiplication by \(t_x'^3\). The right-hand side of the second display must therefore be \(3(t,t')^2\), not \((t,t')^2\). The line leading to (6) already uses the factor \(3\).

6. **P. 185, no. 167, series expansion at the start — `II.167.series`.** The summand should end in \((f,\Delta)^{k+1}_{y^{3-k+1}}(yx)^k\). One way to recompute it is to expand \((a\Delta)\Delta_x^3a_y^3\) and polarize once from \(x\) towards \(y\). The normalized polarization leaves \((xy)^k\) unchanged and supplies \((3-k)/3\) on the polar factor, changing one \(\binom{3}{k}\) to \(\binom{2}{k}\). The bracket factor is \((a\Delta)(\Delta a)^k=(-1)^k(a\Delta)^{k+1}\). The sign is absorbed by writing \((yx)^k\) rather than \((xy)^k\). This yields the two terms printed immediately below the sum.

7. **P. 185, no. 167, fourth self-transvectant before (12) — `II.167.self-fourth`.** The right-hand side of the display should be \(3(tt')^4t_x^2t_x'^{\,2}=3(t,t')^4\). The explicit powers of \(t_x\) and \(t_x'\) belong with the symbolic bracket \((tt')^4\), not with the already formed transvectant.

8. **P. 185, no. 167, vanishing transvectants before (12) — `II.167.zero-ref-11`.** In the explanation of vanishing, read \((\Delta,t)^4=0\) for \((\Delta t)^4=0\). Equation (11) gives the transvectant with the arguments in reverse order; interchanging the arguments of a fourth transvectant leaves its sign unchanged. The bracket power itself is not asserted to vanish.

9. **P. 186, no. 168, sixth self-transvectant and the value announced just before no. 168 — `II.168.self-sixth`.** By no. 166 (7) and the odd order of that transvectant, \(4(f,t)^3=jf-i\Delta\). Consequently the middle expression after \(-((f,t)^3,\Delta)^4\) should have a plus sign, and the value is \((i^3/6-j^2)/4\), not its negative. As a check, \(f=x_1^4+x_2^4\) gives \(i=2,\ j=0,\ t=x_1^5x_2-x_1x_2^5\); its normalized sixth self-transvectant is \(1/3\).

10. **P. 187, no. 169 (4) — `II.169.4`.** The penultimate expression should use \((i/3)\cdot(f,f)\), not \(i\cdot(f,f)\). This follows by inserting \(\delta\Delta=(i/3)f\) from (2). The final zero is unchanged.

11. **P. 188, no. 169, example after (5) — `II.169.recovery`.** The reference to the value of \((\Delta,\Delta)^4\) should be to \((\Delta,\Delta)^2\). Applying \(\delta\) to the identity for \((f,\Delta)^2\) gives \((\Delta,\Delta)^2+(i/3)(f,f)^2=(j/3)f+(i/6)\Delta\), the displayed calculation recovering no. 158 (3).

12. **P. 190, no. 172, Jacobian for \(q_g\) and its expansion — `II.172.qg-det` and `II.172.qg-expanded`.** Both instances of \(i\lambda/6\) in these two displays should read \(i^2\lambda/6\). Differentiating the printed \(\tau_g\) yields \(\partial_\lambda\tau_g=-(2/3)(kj+i^2\lambda/6)\). The corrected expansion gives \(q_g=-j_\varphi/3\), as stated in the next display.

## Validation

The formula sequence, page marks, braces, and LaTeX body were checked by reading against the supplied German. The automated `python chunks.py check de_II_181_190.tex en_II_181_190.tex` check and the `pdflatex` compile are both run on the receiving side.

## 38_GORDAN_II_191-200

The English retains the German readings in the text and formulas. Corrections and qualifications appear in translator's footnotes.

| Statement ID | Page and location | Reading and basis for the note |
| --- | --- | --- |
| `II.174.p193.ref1` | 193, reference to the factorization in no. 174 | The reference to equation (I) should be to (1), the immediately preceding displayed product of three factors. |
| `II.175.p195.polar-D` | 195, specialization after the display for \(-D_y\) | Read \(y_1=0\), not \(y=0\), with \(y_2=1\). The polar of \(\ell(x)^2\) is \(\ell(x)\ell(y)\); substituting the zero vector cannot recover a linear factor. |
| `II.177.p197.coeff` | 197, coefficient relations after the Hessian calculation | The preceding display defines \(\Delta=\varrho f\), so with that same \(\varrho\) the relations are \(\overline{\Delta_i}=\varrho\,\overline{a_i}\) for \(0\le i\le4\). The printed relations and the ensuing converse use the reciprocal proportionality constant. |
| `II.177.p197.first-polar` | 197, display for \(f_y\) after (I) | The directional derivative on the right requires the factor \(1/4\). In (I) the first polar of \(a_x^4\) is \(a_x^3a_y\), while differentiation in the direction \(y\) gives \(4a_x^3a_y\). The missing factor does not affect the vanishing argument. |
| `II.178.p198.j` | 198, display giving \(i,j\) in the canonical form | Read \(j=6m(1-m^2)\), not \(6m(1-m)^2\). Substitution of \(1,0,m,0,1\) gives determinant \(m-m^3\), agreeing with no. 180, (1), on p. 200. |
| `II.179.p199.1` | 199, (1) read with (2)–(4) | The shapes in (1) require separate nonzero scalar factors if the square normalizations in (2)–(4) are kept. For example, at \(m=0\), take \(k_1=0,\ k_2=-1,\ k_3=1\). The prescribed squares are \(2x_1^2x_2^2,\ -(x_1^2-x_2^2)^2,\ (x_1^2+x_2^2)^2\). With \(r_x,s_x\) linear factors of the first square's square root, the last two expressions in (1), when squared, would give the same coefficient of \(x_1^4\), not opposite coefficients. The subsequent vanishing calculations do not depend on the missing scalars. |

## Verification

The translation was reread against the German page by page. The formula sequence, equation labels, ten page marks, braces, and LaTeX environment boundaries were checked by inspection. No external source was fetched.

- `chunks.py check`: run on the receiving side.
- `pdflatex` compilation: run on the receiving side.

## 39_GORDAN_II_201-210

The printed mathematics is retained in the translation. The identifiers below are also used in `CHECK_EVENTS.tsv`.

- **II.202.182.syzygy — p. 202, identity for \(-2t^2\).** Read \(+(j/3)f^3\) for \(+(i/3)f^3\). The very next display, obtained by substituting the identity into the squared differential relation, has \(j/3\). The quartic \(x_1^4+x_2^4\) also distinguishes the readings: at \((1,0)\), \(f=1\) and the Hessian and Jacobian vanish, while \(i=2\) and \(j=0\).
- **II.202.182.substitution — p. 202, last display after \(y=(j/i)z\).** The radicand on the right is the same sum as in the preceding display. Read \(\bar a_0x_1^4+4\bar a_1x_1^3x_2+\cdots+\bar a_4x_2^4\). Substitution for \(y\) changes only the left side.
- **II.203.183.cross-ratio — pp. 203–204, cross-ratio display and the ensuing substitution for \(\lambda\).** Dividing the numerator and denominator of \((1+k)^2/(1-k)^2\) by \(k\) gives \((k+1/k+2)/(k+1/k-2)\), not the printed final fraction. The latter is a different quantity \(v=(\varrho+1)^2/(4\varrho)\). The printed relations \(\varrho=3\lambda/(3\lambda-1)\) and \(\lambda=\varrho/[3(\varrho-1)]\) apply to \(v\), not to the cross-ratio \(\varrho\). For the cross-ratio the substitution is \(\lambda=(\varrho+1)^2/[3(\varrho-1)^2]\).
- **II.204.183.eq2 — p. 204, (2).** Even with the auxiliary \(v\) in place of the cross-ratio, the middle denominator is missing the square on \(v/[3(v-1)]-3\). Substitution into (1) gives \(6(4v-3)^3/[v(9-8v)^2]\), not the printed expression with coefficient \(18\). With the actual cross-ratio, (1) instead gives
  \[
  24\,\frac{(\varrho^2-\varrho+1)^3}{(\varrho+1)^2(2\varrho-1)^2(\varrho-2)^2}.
  \]
- **II.204.183.count — p. 204, inference after (2).** For a generic value of the invariant there are three values of \(\lambda\) and of the auxiliary \(v\), but six cross-ratios. Also \((k+1/k)^2=12\lambda\) gives \(k^4+(2-12\lambda)k^2+1=0\); the six values counted in the text are values of \(k^2\), or of \(k\) up to sign.
- **II.207.186.binomial-difference — p. 207, second binomial difference in the derivation of (III).** In its first right-hand side the prefactor should be \(\binom m{\lambda+1}\binom m{\lambda+2}\). With that prefactor the two terms in braces are the ratios obtained from the left side (the printed \(+1\) and \(-1\) cancel), and the next line follows.
- **II.208.187.nu3 — p. 208, evaluation of the coefficient of \(C_3^2\).** Read \((n-4)(n-2)\) for \(-3(n-4)(n-2)\). With \(m=n-4\), the binomial difference is \(3m^2-2m(m-1)=m(m+2)\). The stated zeros are unchanged.
- **II.208.187.nuNminus3 — p. 208, two-term reduction of (I) for \(\nu=n-3\).** Read \(C_{n-3}^2\) for \(C_{n-8}^2\) in the first term: for \(\lambda=n-4\), both \(\lambda+1\) and \(2n-7-\lambda\) are \(n-3\). The next display already has the correct index.
- **II.209.187.nuNminus2 — p. 209, specialization of (I) for \(\nu=n-2\).** Read \(C_{2n-5-\lambda}\) for \(C_{2n-5+\lambda}\) in the second product. Its index must add to \(\lambda+1\) to give \(2n-4\).
- **II.209.188.index-sum — p. 209, induction in no. 188.** The assertion \(k>\nu\) for the partner index does not follow from the sum \(\nu+1\). The needed statement is that, except for \(C_1C_\nu\), there is a factor with \(i<\nu\) and \(i\ne1\). Indeed, choosing the smaller index gives \(i<\nu\) in the induction range \(\nu\ge3\), and \(i=1\) pairs only with \(k=\nu\). At the starting value \(\nu=3\), (2) on p. 210 gives \(-4C_3=0\) directly; the next two displays, which divide by \(\nu-3\), apply from \(\nu=4\).

## Validation

The translation was read against the German page by page, checking the formula sequence, page marks, braces, and LaTeX structure by inspection. `python chunks.py check de_II_201_210.tex en_II_201_210.tex` and the `pdflatex` build are both run on the receiving side; neither was executed here.

## 40_GORDAN_II_211-220

The German readings are retained in the translation. The corrections below are stated in the translator's footnotes; the identifiers are shared with `CHECK_EVENTS.tsv`.

## No. 190 — The icosahedral form

- **`II.212.190.row6` — p. 212, table, row \(\varrho=6\).** The coefficient of \(C_1C_9\) is \(8\binom{8}{5}-4\binom{8}{6}=448-112=336\), not \(344\). The conclusion \(C_9=0\) is unaffected.
- **`II.212.190.expanded` — p. 212, expanded display for \(f\).** The coefficient of \(x^6y^6\) is \(\binom{12}{6}C_6=12\cdot11\cdot7C_6\); the printed square on this \(C_6\) is extraneous.
- **`II.212.190.factored` — p. 212, display for \(f/12\).** The last term in parentheses is \(-49C_6^2y^{10}\), without the printed \(x\). Multiplying by the outside \(xy\) gives the preceding term in \(xy^{11}\).
- **`II.212.190.substitution` — p. 212, change of variable before the page break.** Read \(y_1=\sqrt[5]{7C_6}\,y\), not \(\sqrt[5]{7C_5}\,y\). This gives \(y_1^5=7C_6y^5\), and \(C_5\) was found to vanish.
- **`II.213.190.normal` — p. 213, first display.** The prefactor on \(f\) is \(\sqrt[5]{7C_6}/12\), not \(\sqrt[5]{7C_0}/12\). Substituting for \(y\) in the factored expression gives \(1/\sqrt[5]{7C_6}\) from the outside factor \(xy\); clearing it gives the stated prefactor. The supplied German breaks off at *be-* before this display. The English renders the transition as “the familiar [form],” with the supplied noun bracketed.

## Nos. 191–193 — The regular solids and their parameters

- **`II.213.191.note-II` — p. 213, equation (II) in the Halphen footnote.** The first subscript is \(1\), by parallelism with \(\varrho_2\) and \(\varrho_3\), not the printed \(i\).
- **`II.214.191.orders` — p. 214, closing sentence of no. 191.** The announcement of forms of the sixth and eighth orders should say sixth and fourth. No. 194 treats the sextic, and no. 195 treats the quartic.
- **`II.214.192.H`, `II.214.192.parameter`, `II.214.192.reduced` — p. 214, Hessian and both octahedral parameter displays.** For the printed \(f=xy(x^4+y^4)\), the second-derivative determinant is \(-25(x^8-14x^4y^4+y^8)\). Keeping that sextic and absorbing the scalar normalization into the parameter, the Hessian and the first denominator need the middle term \(-14x^4y^4\); the reduced denominator needs \(-14\) in place of \(+14\). The printed middle sign of the Hessian would instead go with \(xy(x^4-y^4)\), up to scale.
- **`II.214.192.variable` — p. 214, assertion after the first parameter display.** The quantity satisfying the equation of degree twenty-four is \(\xi=x/y\), as in (III); \(\varrho\) is the prescribed parameter.
- **`II.215.192.I`, `II.215.192.II`, `II.215.192.III` — p. 215, equations (I)–(III).** These adjustments follow from the same Hessian sign correction, not from separate slips in solving the printed parameter equation. For \(S=x^4/y^4+y^4/x^4\), the corrected parameter is \((S+2)^2/(S-14)^3\). Thus (I) should be \(S=\eta+14\), (II) should be \((\eta+16)^2=\varrho\eta^3\), and the numerator of the inner fraction in (III) should be \(\eta_i+14\pm\sqrt{\eta_i^2+28\eta_i+192}\).
- **`II.215.192.multiplier` — p. 215, immediately after (III).** The multipliers of the fourth radical are \(1,-1,i,-i\). The printed \(\pm\sqrt{\pm i}\) have fourth power \(-1\).
- **`II.215.193.sign` — p. 215, evaluation of the left-hand side of (1).** With the printed choice \(\varepsilon-\varepsilon^2=i\sqrt3\), substitution of \(u,v\) gives \(-((x^2-y^2)/(x^2+y^2))^2\), the reciprocal of the displayed quotient. The single change \(\varepsilon-\varepsilon^2=-i\sqrt3\) (choosing the conjugate primitive root) makes the displayed quotient and the subsequent radicals consistent. With that choice the formula on p. 216 needs no change: the sign chosen for each inner square root is linked between numerator and denominator, with the sign of the denominator term in \(\sqrt{\varepsilon^2\sqrt[3]{\varrho}-\varepsilon}\) reversed.

## Nos. 194–195 — The general equations

- **`II.217.194.proportional` — p. 217, first proportionality after (5) of no. 194.** The right-hand side needs \(mC'f'^4(\eta+\lambda\beta)\), as follows from (5) and is confirmed by the cubic factor in the first coefficient equation.
- **`II.219.195.C` — p. 219, definition of \(C\) after (7).** For the degree-zero parameter \(j_F F^3/H_F^3\), substitution of the stated Hessian gives \(C=j_{\Delta+\lambda_1 f}/[\lambda_1(\lambda_1-\lambda_2)]^3\). The Hessian's scalar multiplier must be cubed as well.
- **`II.219.195.beta0` — p. 219, display giving \(\beta\) when \(\varrho=0\).** Read \(\beta=\vartheta(\varphi(\alpha))=\vartheta(0)\), not \(\vartheta(\varphi(0))\). The root used in the argument of \(\varphi\) is \(\alpha\).
- **`II.219.195.polar` — p. 219, first-polar display.** The left denominator should read \(\Delta(\xi)+\lambda_2 f(\xi)\), as in the quotient immediately preceding it evaluated at \(\xi\).
- **`II.219.195.betaC` — p. 219, inline relation for \(\beta\) when \(\varrho=C\).** Read \(\beta=\vartheta(C)\), not \(\vartheta(\varphi(C))\), because (7) gives \(\varphi(\alpha)=C\) at a root of \(f\).

## Checks

The translation was reread against the German page by page. The formulas, equation labels, ten `\weberpage` marks, braces, and LaTeX environments were checked by inspection. No external source was fetched.

- `python chunks.py check de_II_211_220.tex en_II_211_220.tex` is run on the receiving side.
- The `pdflatex` compile is run on the receiving side.

## 41_GORDAN_II_221-230

The formulas are retained as transmitted. The notes on the three transvection bounds correct the bracket count in the proofs, not the statements of the completeness theorems.

| Statement ID | Printed page and formula | Reading and reason |
| --- | --- | --- |
| `II.199.p224.addition` | 224, first line of the unnumbered solution-addition display | Read \(\nu=\nu_1+\nu_2\), not \(\nu'=\nu_1+\nu_2\). The coordinate of \(L\) in question is \(\nu\), and it was already equated to \(\nu_1+\nu_2\) immediately before the display. |
| `II.201.p226.bound` | 226, bound in the display for \((\overline U,\overline V)^\varrho\) | Read \(\varrho\leqq\nu+q\), where \(q\) counts the mixed \(A\)–\(B\) convolutions already used to form the factors of \(\Gamma\) and \(\Gamma'\). The new convolutions contribute at most \(\nu\) further mixed brackets. |
| `II.203.p228.bound` | 228, bound in the display for \((\overline U,\overline V)^\varrho\) | Read \(\varrho\leqq\nu+q\) for the same reason. Relative completeness does not change which brackets are counted. |
| `II.204.p229.H` | 229, the display of \(f,H,t\) | Read \(H=(ab)^2a_x^4b_x^4\). Each of the sextic symbols \(a,b\) occurs twice in the bracket power and must occur four more times in the linear factors. The printed powers give only four occurrences of each symbol in total. |
| `II.204.p229.B5` | 229, formula (B), entry \(B_5\) | Read \(B_5=((k,k)^2,k)^4\). Both arguments have order four. The transvectant of index \(r\) has order \(8-2r\), hence index four, not two, gives the cubic invariant. |
| `II.204.p230.bound` | 230, first line of the two-line display preceding (3) | Read \(\varrho_i\leqq\nu+q\), with \(q\) counting the mixed convolutions already used in forming the factors. The subsequent expansion into lower transvectants does not increase that bound. |

For the three bounds, the term before expansion has mixed index \(q+s\), where \(s\) is the number of mixed convolutions among the \(\nu\) new ones. For example, start with the first transvectant of a linear form and a quadratic, then convolve its remaining quadratic symbol with a second copy of the linear form. There are two mixed brackets although the new convolution has index one. With the linear form \(x_1\) and the quadratic \(x_2^2\), this term is nonzero.

## Verification

- `chunks.py check`: run on the receiving side. The formula sequence, page marks, and braces were checked here by reading. The German display on p. 228 embeds an authorial footnote in its math delimiters. Because the checker treats that entire display as one formula, the source footnote argument is retained there as an unused comparison string. A locally scoped footnote mark and the matching English footnote text typeset only the translation.
- `pdflatex` in the minimal wrapper: run on the receiving side. The fragment was reviewed by hand with the edition's macros supplied by the wrapper. No compilation was run here.

## 42_GORDAN_II_231-240

The displayed readings are retained as supplied. The following are the proposed corrections or notational clarifications. An ID ending in `.reading` in `CHECK_EVENTS.tsv` denotes the corrected reading at the corresponding locus below.

| Printed page and locus | Statement ID | Reading and reason |
| --- | --- | --- |
| 231, no. 205, count of classes | `II.205.classes` | Read \(g+1\) classes. The sequence \((A^{(0)}),\ldots,(A^{(g)})\) includes both endpoints. |
| 233, no. 207, (3) | `II.207.eq3` | Read \(\overline V^{(k)}\equiv F(B_i^{(k)})\ \mathrm{mod.}\ (ab)^{2k+4},\ (ab)^{2k+6},\ldots\). The paragraph states a congruence for the images, not the models. Pp. 234–235 identify \(\overline V^{(k)}\) and \(B_i^{(k)}\) as the respective images and give the congruence in those letters. The scan comment is inherited from the supplied transcription. |
| 234, no. 207, first display, rewriting (2) | `II.207.eq2-recast` | Read \(\overline U^{(k)}-F(\overline A_i^{(k)})=0\). Moving the right-hand side of (2) to the left does not change the barred symbols for the lower-order models. |
| 234, no. 207, next two displays | `II.207.image-index` | Read \(F(B_i^{(k)})\) in both displays. The superscript labels the image-system stage, as in nos. 206–207; it is not a power. |
| 234, no. 207, expansion of \(\varphi^\varrho\) after (5) | `II.207.power` | Continue the right-hand side to \(\varrho\) copies: \(\prod_{j=0}^{\varrho-1}(a_jb_j)^{2k+2}a_{jx}^{n-2k-2}b_{jx}^{n-2k-2}\), with \(a_0=a\) and \(b_0=b\). The two printed copies have coefficient degree four; the power on the left has coefficient degree \(2\varrho\). |
| 235, no. 207, first display, second correction sum | `II.207.higher-image` | The general image construction guarantees the factor \((ab)^{2k+2}(aa_1)^{2k+2}\) in this sum as in the preceding one. Further convolutions can be absorbed into \(\overline W'\). The printed \((ab)^{2k+4}(aa_1)^{2k+4}\) is not guaranteed: at \(n=4k+4\), each of the two symbols in a copy of \(\varphi\) has just \(2k+2\) linear factors available. For example, at \(n=4,\ k=0\), four convolutions between two copies can give \((ab)^2(a_1b_1)^2(aa_1)^2(bb_1)^2\); they cannot all use \(a\) and \(a_1\). |
| 235, no. 209, three occurrences of \((A^{(\varrho)})\) | `II.209.terminal` | In the notation of no. 205 the terminal system is \((A^{(g)})\). No. 209 identifies the system denoted here with the complete system, not an intermediate stage. |
| 238, no. 211, display defining \(t\) for the calculation | `II.211.t-sign` | Read \(t=(cd)^2(ec)c_x^2d_x^3e_x^4\) if using the sign of \(t\) fixed on p. 237. Relabelling \((a,b,c)\mapsto(c,d,e)\) sends \((ca)\) to \((ec)\). The printed product represents \(-t\), which does not affect the reduction argument. |
| 238, no. 211, isolated factor and product-theorem identity | `II.211.product` | Read \((ci)(ce)i_xe_x=\tfrac12\{(ci)^2e_x^2+(ce)^2i_x^2-(ie)^2c_x^2\}\), and use the same \(i_xe_x\) in the isolated factor. The linear bracket identity \((ie)c_x=(ce)i_x-(ci)e_x\) gives this formula on squaring. For the odd transvectants below the ninth, the convolutions can be chosen to leave an \(e_x\) factor: at order seven, for instance, use one \(c_x\), three \(d_x\), and three \(e_x\). |
| 240, no. 212, display continuing the example from p. 239 | `II.212.example` | Read \((f,i^3)^5\) for the second transvectant. The two blocks in \(i^6\) are both \(i^3\); the second contributes five of its six linear factors. In contrast, \(i^2\) has order four. The fifth transvectant in the list on p. 237 and in no. 213 has the corrected reading. |

On p. 235, the isolated `ab` in the phrase `vom dritten Terme links incl. ab` is a German particle, not an algebraic factor. It is translated as “onward”; the inline token is retained in the attached note to preserve the formula sequence.

## Verification

- `chunks.py check`: run on the receiving side. The English was compared by reading against the German page by page, including the formula order, equation numbers, page marks, and braces. Translator's algebra not present in the source uses `\ensuremath` so it does not enter the chunk check's formula sequence.
- `pdflatex`: run on the receiving side. The LaTeX was reviewed by reading as a body fragment for the edition wrapper, with the original `\weberpage`, `\weq`, `\gesperrt`, `\glqq`, and `\grqq` commands retained. No program was executed here.

## 43_GORDAN_II_241-250

The formulas are retained as printed. The TeX footnotes give the readings below. For unnumbered expressions, the paragraph number and the description locate the formula.

| Statement ID | Location | Reading and reason |
| --- | --- | --- |
| `II.242.214.eq2` | p. 242, no. 214, (2), second entry | Read \((f,f)^2\) for \((f,f)\). The first self-transvectant vanishes by antisymmetry. The inherited quadratic-in-the-coefficients form has the bracket factor \((ab)^2\), as in the table in no. 221. |
| `II.243.215.coeff3` | p. 243, no. 215, third coefficient equation, first term on the right | Read \(\overline{a_2}\,\overline{\psi_3}\) for \(\overline{a_2}\,\psi_3\). In the third row the leading symbolic monomial is \(a_1^3a_2^2\psi_2^3\), which gives these two barred coefficients. |
| `II.245.219.beta-source` | p. 245, no. 219, the entry cited immediately before (2) | The system's entry with \(f\) first is \((f,i^3)^5\). For the equality asserted with (2), read \((i^3,f)^5=-(f,i^3)^5\). The quadratic \(i\) in the printed \((f^3,i)^5\) cannot supply five factors; the reversed transvectant has the sign exhibited in the ensuing calculation. |
| `II.245.219.gamma-term` | p. 245, no. 219, the displayed term selected from \((t,i^4)^8\) | As a literal term of the stated transvectant, the product retains \((ca)\), not \((ac)\), from \(t\); the eight convolutions concern its linear factors. The printed \(\gamma\) is the negative of this term. Its sign as a chosen generator is consistent with (3), which needs no change. |
| `II.246.219.beta-bracket` | p. 246, no. 219, inline expression ending in \(=\beta_x\) | Read \((i_3c)^2\) for \((i_3c^2)\). Substituting the indicated letters in \(\beta=(i,\alpha)\) yields \((i_2c)^2(i_3c)^2(i_4c)i_{4x}\). |
| `II.246.219.delta-bracket` | p. 246, no. 219, first line of the display preceding (4) | Read \((ia)^2\) for \((ia^2)\). Introducing the symbol for \(\beta\) leaves the factor \((ia)^2\) unchanged from the preceding product for \(\delta\), and the second line explicitly retains that square. |
| `II.249.225.cube` | p. 249, no. 225, first term of the last display | Read \(b_x^3\) for \(b^3\). Cubing \((ab)j_x=(aj)b_x-(bj)a_x\) gives \((aj)^3b_x^3\) as the first term. |
| `II.250.225.third-product` | p. 250, no. 225, explanation after the three-term expansion of \(-\tfrac23Aj\) | The product identified as \((i,j)^2i=-\alpha i\) is the product being **subtracted in the third term**, not the second term. With its displayed minus sign it contributes \(+i\alpha\), as in the next formula. |

The prose in no. 219 on p. 246 calls \(\delta\) a “linear invariant.” This wording is translated as printed. The display has one remaining variable factor, and the next sentence calls \(\delta\) a covariant.

## Validation

The formula sequence, the ten `\weberpage` marks, braces, and LaTeX structure were reviewed by reading against the German. The `chunks.py` check and the `pdflatex` compilation are both run on the receiving side; neither program was run in this batch response.

## 44_GORDAN_II_251-260

The printed readings are retained in the LaTeX. The statement IDs below correspond to `CHECK_EVENTS.tsv`. Page numbers are printed page numbers.

| Statement ID | Location | Reading and reason |
| --- | --- | --- |
| II.252.227.1 | p. 252, no. 227 (1) | Delete the stray dot before \(B\). The expression in braces is \(B\cdot i-A\cdot\tau\); the leading dot has no left-hand factor. |
| II.253.229.identity | p. 253, no. 229, determinant identity before (I) | Read \(\alpha_x(a\beta)\) for \(\alpha_x(\alpha\beta)\). Expansion of the two-by-two determinants gives \(a_x(\alpha\beta)=\alpha_x(a\beta)-\beta_x(a\alpha)\). |
| II.253.229.expansion | p. 253, no. 229, binomial expansion before (I) | On the right, the powers of \((\alpha\beta)\) should be powers of \((a\beta)\); the left-hand side is unchanged. In particular the first two powers on the right are \((a\beta)^n\) and \((a\beta)^{n-1}\). This is the expansion of the corrected identity, consistent with (I). |
| II.255.230.first-display | p. 255, no. 230, display immediately before (1) | Omit the second \(i_x\) in the first term on the right. Transvecting \(p_x^3i_x\) once with \(\alpha\) can leave at most the original one factor \(i_x\); the term is cubic in \(x\), as in (1). |
| II.255.230.3 | p. 255, no. 230 (3) | Read \((aj)^2a_x^2j_xa_y\) on the right. Polarizing \((aj)^2a_x^3j_x\) changes only the linear factors in the variables, not the exponent on the bracket. |
| II.255.230.4 | p. 255, no. 230 (4) | Replace the final centered multiplication dot with a full stop. The calculation yields the two complete terms shown, with no further factor. |
| II.256.231.alpha3beta2 | p. 256, no. 231, explanation of the value of \((f,\alpha^3\beta^2)^5\) | Read \(-(j,\alpha^3)^3\), equivalently \(-(j\alpha)^3\), for \(-(j,\alpha)^3\). The third transvectant is with the cube of the linear form, as confirmed by no. 232, item 1. |
| II.256.231.beta5 | p. 256, no. 231, last line for \((f,\beta^5)^5\) | Read \(-AM(\frac{A}{2}N-\frac{B}{2}M)\) for the printed positive term. The preceding line has multiplier \(-AM\), and the earlier evaluation of \((f,\alpha^2\beta^3)^5\) supplies \((f,\beta\alpha^2 i)^5=\frac A2N-\frac B2M\). |
| II.256.232.expansion | p. 256, no. 232, opening binomial expansion | In the third term on the right, read \(\alpha_x\delta_x^2\) for \(\alpha_x\delta_x\). This term uses the second summand of the binomial twice. |
| II.257.233.3 | p. 257, no. 233 (3) | Read \(m_3^2\) for \(m_3^3\), and omit the prefactors 5 and 10 in the second and third lines. For \(p_i=\delta-m_i\alpha\), the normalized complete transvectant is \((p_i^5,\alpha^{5-s}\delta^s)^5=(p_i\alpha)^{5-s}(p_i\delta)^s=-\mathbf R^5m_i^s\); there is no binomial multiplier. |
| II.259.235.6a | p. 259, no. 235 (6a), second line | Read \(c_2(\delta\alpha)^4(\varrho\delta)\) for \(5c_2(\delta\alpha)^4(\varrho\delta)\). Only one of the five equally weighted pairings of the single \(\delta\) in the second argument survives, cancelling the factor 5 in (6). This does not change the coefficient in the first line. |
| II.259.235.before9 | p. 259, no. 235, last line of the aligned display before (9) | Read \((\vartheta,\alpha^2)^2\) for \((\vartheta,\alpha)^2\). The preceding line has second argument \(\alpha^2\), and the transvectant with this argument is \(\mathbf R\). |
| II.259.235.10 | p. 259, no. 235 (10), second line | Read \(\frac32\mathbf B c_2\) for \(\frac{15}{2}\mathbf B c_2\), by substitution into the corrected (6a). The corrected system gives \(c_3=-\frac23\mathbf A^2m\mathbf R\) and \(c_2=c_1=\frac16\mathbf Bm\mathbf R\), the values printed in the subsequent text. |
| II.260.235.substitution | p. 260, no. 235, substitution for Hermite's normal form after (11) | The printed definition \(\mathbf Z=5\mathbf B/(-4\mathbf A^2)\) gives \(t^5+t+1/(5\sqrt[4]{\mathbf Z})=0\) upon substitution into (11) at \(f=0\). To obtain the Hermite equation as printed, define \(\mathbf Z=5\mathbf B/(4\mathbf A^2)\) instead. |

## Validation

The translation was read against the German page by page. Formula order, labels, page marks, braces, and LaTeX environments were checked by inspection. The translator's notes use `\ensuremath` for their added notation, separate from the source formula sequence.

- `python chunks.py check de_II_251_260.tex en_II_251_260.tex`: run on the receiving side.
- `pdflatex` compilation in the wrapper: run on the receiving side.

No external sources were fetched.

## 45_GORDAN_II_261-270

Page numbers are the printed numbers. The translation retains the source formulas as supplied. The identifiers below also identify the checks in `CHECK_EVENTS.tsv`.

| Statement ID | Page and formula | Reading and reason |
| --- | --- | --- |
| II.261.third-factor-a | 261, first factor of the third term in the resultant expansion | Read `((j,i)^2,r)` for `((j,i),r)`. Two contractions are with `i` and the third is with `r`; `(j,i)^2=-\alpha`. |
| II.261.third-factor-b | 261, second factor of the same term | Read `(j's)^2(j'r)` for `(j's)^2(jr)`. The factor must retain the three occurrences of the same symbol `j'` in the resultant expansion. |
| II.262.237.F | 262, factorization of `F` at the start of the page | The overall `(rs)` in each of the last three expressions should be `-(rs)`: the bracket identity gives `(jr)s_x-(js)r_x=-(rs)j_x`. The sign is absorbed by the unspecified constant in the following formulas. |
| II.262.237.scale | 262, factor suppressed before the display beginning `+3(\alpha i,\tau)^2` | If `Const.` is the multiplier in the immediately preceding equality, read `-\frac13\cdot\text{Const.}` for `-\frac32\cdot\text{Const.}`. The term involving `j` vanishes, leaving `-\text{Const.}\,(\alpha i,\tau)^2` before rescaling. |
| II.264.239.reduction | 264, inline reduced product between (2) and (3) | The product, apart from the minus sign already preceding the term on the right, should be `\tau_x^2(ai)(aj)^2(ji)a_x^2`. Substituting for `(ai)j_x` adds a third `(aj)` only in the term that vanishes. |
| II.265.239.det-factors | 265, first determinant in the factorization of (4) | Exchange the first and third entries of the `\tau`-row and of the `i`-row. For example, contraction of the corrected `\tau`-row with the first row of the second determinant then gives `(a\tau)^2`, the upper entry of the first column of (4). |
| II.265.239.det-value | 265, value of the first determinant and subsequent value of the right-hand side of (4) | With the corrected rows, the first determinant is `-\tau_x(\tau i)i_x`. The three pairwise brackets of the row vectors `(\tau_2,-\tau_1)`, `(x_1,x_2)`, and `(i_2,-i_1)` are `\tau_x`, `(\tau i)`, and `-i_x`. The product displayed for the right-hand side of (4) must also take a minus sign. |
| II.265.240.linear | 265, bracket identity introducing no. 240 | The coefficient of `\alpha_x` on the right should be `(a\gamma)`, not `(\alpha\gamma)`, by the three-letter bracket identity. |
| II.265.240.NM | 265, display for `N` and `M` citing nos. 221 and 226 | Read `(\tau,\alpha^2)^2` and `(i,\alpha^2)^2`. Both contractions use two copies of the linear form `\alpha`; in particular `(i,\alpha^2)^2=(\alpha^2,i)^2=M`, as on p. 261. |
| II.266.240.alpha3gamma | 266, calculation of `(a\alpha)^3(a\gamma)^2` | Supply superscript 4 on `(\tau^2,\alpha^3\gamma)`, since replacing `(f,\gamma)` by `\frac32\tau^2` does not change the transvectant index. |
| II.266.240.alpha2gamma2 | 266, calculation of `(a\alpha)^2(a\gamma)^3`, last summand in the first brace | Read `(\tau'\alpha)^2(\tau\gamma)^2` for `(\tau'\alpha)^2(\tau'\gamma)^2`. In this summand both `\alpha` contractions use `\tau'`, leaving the two `\gamma` contractions for `\tau`. |
| II.266.240.gamma4 | 266, calculation of `(a\gamma)^5` | Supply superscript 4 on `(\tau^2,\gamma^4)`, for the same reason as in the calculation of `(a\alpha)^3(a\gamma)^2`. |
| II.266.240.fifth-power | 266, fifth-power identity before substitution of the coefficients | Read `\{\alpha_x(a\gamma)-\gamma_x(a\alpha)\}^5` on the right, by raising the corrected identity on p. 265 to the fifth power. |
| II.266.240.expansion | 266, expansion of `-\frac{A^5 C^5}{32}f` | The final term is `+\frac23 A^2 R\gamma^5`: it comes from `-(a\alpha)^5\gamma^5` and the value of `(a\alpha)^5` in the preceding calculation is negative in this convention. |
| II.266.240.normal-form | 266, final displayed normal form | With `s=\sqrt{-3C/2}`, division by `A^2 C^2\gamma^5` and substitution of `\alpha/\gamma=\xi/s` give leading coefficient `1/(24s)`. Monic normalization thus gives `-3A^3 C^3 s f/(4\gamma^5)=\xi^5-10\xi^3+45\xi+16sR/C^2`, using the corrected sign of the preceding expansion. |
| II.267.241.derivatives | 267, two partial derivatives of the specialized form | With the preceding normalization of `f`, the left sides should be `\partial(6R^4 f)/\partial\delta` and `\partial(6R^4 f)/\partial\varrho`. The right sides are obtained by differentiating the scaled form at fixed invariants. The omission of a common non-zero scalar does not affect the equations set equal to zero. |
| II.269.243.icosahedral | 269, icosahedral equation in no. 243 | For the usual icosahedral `f` of order 12 and Hessian `H` of order 20, with scalar `C_2`, read `C_2 f^5/H^3`. Homogeneity in `x_1,x_2` requires orders \(5\cdot12=3\cdot20\); the printed exponent 3 on `f` does not give a function of `x_1/x_2`. The cited no. 192 is outside the supplied slice. |
| II.270.244.alpha | 270, first list of skew invariants | Read `(f,\alpha^5)^5` for `(f,\alpha)^5`. The second argument must supply five linear factors; this is the end coefficient already used in no. 240. |
| II.270.244.gamma | 270, second list of skew invariants | Read `(f,\gamma^5)^5` for `(f,\gamma)^5`, for the same reason. |
| II.270.244.F | 270, inline `F` after the two expansions | Read lowercase `f`: division by the non-zero scalar on each left-hand side gives an expansion of `f`. |

The expressions \(64B-A^2\) on p. 267 and \(A^2-64B\) on p. 269 differ by an overall sign. The elimination in these passages determines the equation of vanishing and does not fix that overall normalization; the sign difference is not treated as a misprint.

## Verification

The translation was read against the supplied German page by page. The formulas and equation labels, the sequence of `\weberpage` marks from 261 to 270, and LaTeX grouping were checked by inspection. No outside source was used. The final `chunks.py check` and the `pdflatex` compilation are run on the receiving side.

## 46_GORDAN_II_271-280

The printed formulas, tags, and cross-references are retained in the LaTeX. The footnotes give the readings below.

- **P. 271, no. 245, displays following (12)** (`II.245.cubic-contraction`, `II.245.third-transvectant`, `II.245.repeated-vanishing`). In three places the inner `(f, α²)` should be `(f, α²)²`: in the equality with `(f, ϱα²)³`, on the left of the display obtained by transvecting, and in the repeated vanishing identity. The symbolic product for the first equality is `(aα)²(aϱ)a_x²`, which contracts two factors against α and one against ϱ. The reference printed as “(10)” in this step calls for (12) in its just-displayed form with `τ = cα²`.
- **P. 272, no. 246, half-sum following (13)** (`II.246.half-sum`). The second term in the expanded half-sum should carry a minus sign. The difference of the bracket products in the preceding line is `−a_x(jj₁)`; it multiplies a sum. The two terms are equal after interchanging `j` and `j₁`, and their sum is `−(f, τ)`.
- **P. 272, no. 246, equations rewriting (13) and concluding the argument** (`II.246.rewrite-13`, `II.246.product-rewrite`, `II.246.final-vanishing`). With the value of `c₁` in (13), the first rewrite should be `(f, τ) − c₁τ(j, τ) = 0`, by antisymmetry. The product rewrite, the ensuing prose, and the final equation should then use `f − (5/3)c₁τj` in place of `f + c₁τj`. The factor `5/3` compensates for `(τj, τ) = (3/5)τ(j, τ)` under the normalized first transvectant. The scalar `c₂` in the factorization on p. 273 is arbitrary at this step and absorbs the change.
- **P. 275, no. 249, identity preceding (4)** (`II.249.derivation-4`). The identity needed for (4) has the multiplier `a_x b_x` in both places, as in (1), rather than `(bϱ)a_x`. With the printed multiplier every expanded term already vanishes by (3). With `a_x b_x`, the only term not killed by (3) is `6{(aϱ)²a_x³}²`. The left-hand side vanishes since `i = 0`, giving (4).
- **P. 277, no. 254, substitution in (1)** (`II.254.substitution-1`). The dotted `y` should be undotted: (1) is polarized in `y`, and that is the variable replaced by the symbol `k`.

The repeated numerical tags in nos. 247–249 have been retained. In no. 247 the instruction to substitute in (2) refers to the immediately preceding polar identity. The calculation at the end of no. 246 uses `A ≠ 0` and `τ ≠ 0`; the cases `B = C = 0` are taken up separately in the following paragraphs.

## Checks

The formula sequence, the ten `\weberpage` marks, and the LaTeX delimiters and braces were checked by inspection. No external source was consulted.

- **Formula and page check:** `python chunks.py check de_II_271_280.tex en_II_271_280.tex` is run on the receiving side.
- **Compilation:** `pdflatex` is run on the receiving side, with the edition's `\weberpage` and `\weq` definitions supplied by the wrapper. Neither command was executed in this run.

## 47_GORDAN_II_281-290

The mathematical readings below are proposed in notes only. The English text retains the supplied formulas and labels. Statement IDs correspond to `CHECK_EVENTS.tsv`.

- **281.T1.3 — p. 281, third line of the display of \(T^{(1)}\).** Read \(a_x^3 b_x^3 c_x^4\) on the left, and \((ab)^2a_x^2b_x^2c_x^4\) as the factor after the braces in the middle expression. The term of \(T\) before the convolution has linear factors \(a_x^3b_x^4c_x^5\); a convolution of \(b_x\) and \(c_x\) leaves \(a_x^3b_x^3c_x^4\). For \(X=(ab)c_x\), \(Y=(ac)b_x\), \(Z=(bc)a_x\), the bracket identity gives \(Y=X+Z\), hence \(Y^2+Z^2-X^2=2YZ\). With the corrected common factor, the two positive terms each give \(kf/2\) by the preceding line and interchange of \(a,b\), and the subtracted term is \(kf\), before the overall factor \(1/2\).
- **282.260.odd.2 — p. 282, no. 260, second term in the last display.** Read \(l_{1x}\) for \(l_x\). The bracket \((al)^2\) uses both slots of \(l\); \((al_1)\) uses one slot of \(l_1\), leaving the other slot of \(l_1\) free.
- **283.260.product — p. 283, no. 260, displayed example of the product theorem.** Insert a factor 2 on the left of the first equality and read \(-f\cdot(k,l)^2\) for the final term. Squaring \((al)k_x-(ak)l_x=(kl)a_x\) and collecting the mixed product gives \(2(ak)(al)k_xl_x\). The negative term, after multiplication by \(a_x^4k_x^2\), is \(-(kl)^2a_x^6k_x^2=-f\cdot(k,l)^2\).
- **283.261.2 — p. 283, no. 261, item 2.** Insert a comma after \((k,l^2)^3\). Both it and \((f,l^3)^5\) have order two; their product would have order four and would leave only five entries.
- **285.263.odd-k and 285.263.odd-f — p. 285, no. 263, first two lines of the display after (4).** In the symbolic product for \((k,l^2)^3\), read \(l_{1x}\) for \(l_x\); in that for \((f,l^3)^5\), read \(l_{2x}\) for \(l_x\). In each case the copy contributing the free slot is the one with one bracket, not the first copy, whose two slots are already contracted.
- **288.266.4 — p. 288, no. 266, (4), second and third lines.** Collecting the terms of the evaluation on p. 289 gives
  \[
  (f,mn)^4=\left(\frac{A_{ln}}2+\frac{BC}9\right)l+
  \left(\frac{B^2}6+\frac{AC}9\right)m+
  \left(\frac{AB}{18}-\frac{A_{ll}}6\right)n.
  \]
  Collecting the terms of the evaluation on p. 290, with the transvectant index corrected as noted below, gives
  \[
  (f,n^2)^4=\left(\frac{A_{mn}}2-\frac{C^2}9\right)l+
  \left(\frac{A_{ln}}2-\frac{CB}{18}\right)m+
  \left(\frac{B^2}{18}-\frac{A_{lm}}3\right)n.
  \]
  For example, in the third line the prefactor \(1/2\) multiplies both \(A_{ln}m\) and \(-2A_{lm}n/3\) in the first group of terms on p. 290. The first line of (4) agrees with its evaluation on p. 289.
- **288.266.6-label — pp. 288–289, reference to (6).** The supplied text omits the label on the last display of p. 288. The reference on p. 289 points to that display: it is where \((l^2,k)^2\) occurs in the middle term on the right, and substituting for it yields the display immediately before (7).
- **289.266.II — p. 289, no. 266, (II).** Read \(l_x^2l_{1y}^2\) on the left. In symbolic evaluation,
  \[
  (l^2)_{y^2}=\frac{2l_x^2l_{1y}^2+4l_xl_y l_{1x}l_{1y}}{6},
  \qquad
  A_{ll}(yx)^2=2(l_x^2l_{1y}^2-l_xl_y l_{1x}l_{1y}),
  \]
  where the second equality follows by squaring the bracket identity and interchanging the two copies of \(l\). These give the stated coefficient \(1/3\) for the corrected left-hand side. The substitution of \(k\) for \(y\) in the next display likewise uses a full quadratic in \(y\).
- **289.266.mn.1 and 289.266.mn.2 — p. 289, no. 266, two displays in the calculation of \((f,mn)^4\).** Both occurrences of \((l^2,n)\) should be \((l^2,n)^2\). In the first display the operation is the second transvectant of (5) with \(n\); in the second it is the substitution in (II), which contracts the two \(y\)-slots with \(n\). A first transvectant would have order four rather than two.
- **289.266.mn.eval — p. 289, no. 266, evaluated expression for \((f,mn)^4\).** Read the terminal centered dot as punctuation. There is no factor after it.
- **289.266.n2 and 290.266.n2 — pp. 289–290, no. 266, last display on p. 289 and evaluated expression on p. 290.** Read \((f,n^2)^4\) for \((f,n^2)^2\) in both displays. The second transvectant of (7) with \(n\) gives \(((f,n)^2,n)^2=(f,n^2)^4\), exhausting the slots of both quadratics. Each term on the right is quadratic, whereas the printed second transvectant would have order six.
- **290.267.Ann — p. 290, no. 267, last equality in the calculation of \(A_{nn}\).** Read \(m\), not \(l\), as the second argument of the last transvectant. Substituting no. 265 (1) in \(((k,n)^2,m)^2\) leaves the second argument unchanged and gives \(BA_{mm}/2+CA_{lm}/3\), as required by (2).

## Verification

- Manual comparison against the supplied German: checked the English page by page, including the formula sequence, equation labels, page marks 281–290, and brace and environment pairs. The translated words inside `\text{...}` and the translator's footnotes are separate from the retained mathematics.
- Final `chunks.py check de_II_281_290.tex en_II_281_290.tex`: run on the receiving side.
- `pdflatex` compilation in the edition wrapper: run on the receiving side. The manual LaTeX check assumes the supplied edition's definitions of its macros.
- No external source was fetched.

## 48_GORDAN_II_291-300

The formulas are retained as supplied. The identifiers below also locate the check events for the unnumbered formulas.

- **`II.269.(3)-derivation` — p. 292, expression cited after (3).** Read \((a\alpha)^5a_x\) in place of \((a\alpha)^4a_x\). The cited expression must be the vanishing product from (1). To check the derivation, let \(H\) be the fourth polar of \((f,f)^2\) evaluated at the dual of \(\alpha\), \(U=(k\alpha)^2k_x^2\alpha_x^2\), \(V=A\alpha_x^4\), and \(W=(ab)^2(a\alpha)^4b_x^4\). Expansion of \(W\) gives \(W=H+\frac{12}{7}U+\frac15V\). Substituting \(b\) into the vanishing product and multiplying by \(b_x^5\) gives \((ab)(a\alpha)^5 b_x^5=0\); its expansion, after removing the common factor \(\alpha_x\), gives \(0=\frac52H+\frac{25}{14}U+\frac16V\). Eliminating \(H\) gives (3) as printed. The correction is to the expression cited in the prose, not to (3) itself.
- **`II.271.9D-substitution` — p. 294, substitution immediately before the expansion of \(9D\).** Both bracket powers cited in the prose are fourth powers, not squares. The preceding identity has factors \((\varDelta\alpha)^4\) and \((k\alpha)^4\). Substituting their stated values, \(-\frac65 A\lambda^2\) and \(6\lambda^2\), and expanding the two coefficient braces reproduces the printed \(9D\) formula.
- **`II.272.(I)` — p. 296, schematic lower-transvectant relation.** As a numerical-coefficient identity, the printed sum is missing the possibility of a term with later elementary covariants in both entries. Whether this is a printing omission or shorthand in the exposition cannot be determined from the excerpt. For two quartics, \((F,\varPhi)^2\) is the only term in the printed sum of the requisite order, but the corrected relation in that case is (IV), or \(0=(F,F)^4-\frac25(F,\varPhi)^2-\frac4{25}\varPhi^2\). For example, with \(f=x_1^4\), taking \(\varphi=x_2^4\) gives the ratio \((F,F)^4/(F,\varPhi)^2=-2/15\); taking \(\varphi=x_1x_2^3\) gives \(6/5\). Thus a single numerical coefficient cannot repair the printed sum even in the example that follows.
- **`II.273.pre-(II)-polar` — p. 297, display after the three bracket identities.** Read \(90a_x^2a_y^2a_z^2\) for \(90a_x^6a_y^2a_z^2\). The coefficient of \(\lambda_1^2\lambda_2^2\lambda_3^2\) in the sixth power on p. 296 is \(6!/(2!2!2!)\) times \(a_x^2a_y^2a_z^2\); regrouping the right-hand side cannot change that coefficient on the left.
- **`II.273.between-(1)-(2)` — p. 297, expanded transvectant between (1) and (2).** In \((rs)(r_x^3s_x^3,p_x^2)^3\) the outer superscript should be \(2\). The choices of two factors from the two triples give multiplicities \(3,3,9\), with total \(15\), reproducing the coefficients in the printed braces. The same note identifies a local notation switch: from this display through no. 274, \(f\) in these transvectants is the sextic \(F\), not the quartic \(f\) at the start of the example. In particular, **`II.273.(2)`** uses this reading; the transvectant on its left has order four, as do the terms on its right.
- **`II.274.pre-(V)-transvectant` — p. 298, expansion of \((k,p)^2\) before (V).** The expression \((a_x^2b_x^2,\,p_x^2)\) is missing its superscript \(2\). The bracket expansion contracts two factors, with multiplicities \(1,4,1\) before the two equal end terms are combined by symmetry in \(a,b\).

The second reference to “relation (4)” in no. 270, when taking the fourth transvectant with \(k\) on p. 293, refers to (4) of no. 269, as does the reference at the start of no. 270. The immediately preceding (4) of no. 270 is an invariant and is not the relation transvected there.

## Verification

The English was checked against the supplied German page by page by reading, including the formula sequence, the ten `\weberpage` marks, the braces, and the LaTeX structure. Wording inside the three `\text{…}` cross-references on p. 300 was translated. No external source was fetched.

- **Formula checker:** `python chunks.py check de_II_291_300.tex en_II_291_300.tex` is run on the receiving side.
- **Compilation:** `pdflatex` in a minimal wrapper with the edition's macros and packages is run on the receiving side.

## 49_GORDAN_II_301-310

The English retains the formulas and labels of the supplied German transcription. The readings below are proposed in footnotes, not substituted into the formulas. The IDs identify the corresponding entries in `CHECK_EVENTS.tsv`.

| Printed page and location | ID | Reading and reason |
| --- | --- | --- |
| 301, no. 277, display for \(\psi\) | `301.277.psi` | The last bracket should be \((yx)^3\). The polar of the quadratic \(\Phi\) is of bidegree \((1,1)\); a single bracket makes the term \((2,2)\), not the required \((4,4)\). The first term on the right already has bidegree \((4,4)\). |
| 303, no. 279, expansion of the five-by-five determinant | `303.279.expansion` | In the constant determinant read \(m_y^2\) at \((2,5)\) and \(A_{nn}\) at \((3,3)\), not \(n_y^2\) and \(A_{nm}\). Only the two entries in the lower-right block that contain the expansion variable are set to zero. |
| 303, no. 279, coefficient following that expansion | `303.279.coefficient` | Read “coefficient of \(-2(yx)^2\),” or equivalently change the sign of the stated value if “coefficient of \(2(yx)^2\)” is retained. The bordered determinant is multiplied by \(-2(yx)^2\). With the stated value for that determinant, the first two terms of the expansion sum to \(+2R^2(yx)^4\), as required for the following equation. |
| 303, no. 280, label (I) | `303.280.I` | The label (I) has already been used on p. 302. Both references to (I) in the paragraph on p. 304 are to the expansion on p. 303. The duplicate label is retained. |
| 304, no. 280, (II) | `304.280.II` | The first two entries of the third row are \(A_{ln}\) and \(A_{mn}\), not \(l_{ln}\) and \(l_{mn}\). Renaming the bordering variables of the conic in no. 278 leaves its symmetric block unchanged. |
| 304, no. 281, identity cited as no. 135, (V) | `304.281.identity` | Read Latin \(v\) as Greek \(\nu\), the Jacobian of \(l,m\); that is the symbol used for the same form when the identity is cubed. |
| 304, no. 281, expansion in \((xy)^2\) | `304.281.expansion` | The same reading of \(v\) applies, including in \(A_{vv}\). Read \(A_{lm}\) for \(l_{lm}\) in position \((1,2)\): separating the bottom-right entry does not change this position. |
| 305, no. 281, expansion of the product of three factors | `305.281.product` | The last determinant should have \((m_i a)^2\) as its bottom-middle entry. The product term selects the determinant in each factor of the first line without changing its entries. |
| 305, no. 281, (III) | `305.281.III` | Read \((m_i a)^2\) again as the bottom-middle entry of the determinant under the product sign. Removing the first and third terms of the preceding expansion does not alter the surviving product. |
| 305, no. 281, (IV) | `305.281.IV` | Read \(2\nu^2\) in place of \(-2\nu^2\). In the first identity on p. 304, setting \(y=x\) makes the bottom row \(l,m,0\) and gives \(2\nu^2\) on the left. |
| 306, no. 281, formula cited from no. 264 | `306.281.264` | Read \(AA_{lm}/3\) for the last term \(A_{lm}/3\). The coefficient degrees of \(l,m,n\) are \(3,5,7\), so \(A_{ln}\) has the required degree ten and \(A_{lm}\) needs a factor of degree two. A normalized-transvectant specialization to \(f=x_1^3x_2^3\) confirms the missing factor: \(A=-1/20\), \(B=1/3750\), \(l=x_1x_2/250\), \(m=-l/75\), and \(n=l/5625\). After division by \(A_{ll}\), the left-hand side is \(1/2500\) and the first two terms give \(4/22500\). The difference is \(1/4500\), exactly \(AA_{lm}/(3A_{ll})\). |
| 308, no. 284, determinant cited as no. 135, IV\(_{\mathrm b}\) | `308.284.relation` | Read \(c_1l+c_2m+c_3n\). The coefficient on \(n\) is its own cofactor, rather than the cofactor on \(m\). In this subcase the \(n\)-cofactor itself vanishes; the inference about \(n\) uses the linear dependence given by \(R=0\) and the independence of \(l,m\), not division by that cofactor. |
| 308, no. 284, bracket identity in the author's footnote | `308.284.identity` | Read \(a_x(\alpha\beta)=(a\beta)\alpha_x-(a\alpha)\beta_x\), as in no. 278. Expansion of the two brackets on the right gives the left-hand side. |
| 309, no. 284, calculation proving (3) | `309.284.proof3` | The \(r_x\) and \(s_x\) factors drop out in the printed transition to transvectants. The first pair should be \(r_x(k,\alpha^3s)^4-s_x(k,\alpha^3r)^4\); the corresponding factors accompany both terms throughout the remaining equalities. The final difference is \(r_x(n\alpha)^2-s_x(m\alpha)^2\), still zero by (2). |
| 310, no. 286, theorem and (2) | `310.286.theorem`, `310.286.2` | Read \(A_u\) as \(A_{ll}\) throughout. The proof identifies its vanishing with the square condition on \(l\); thus the subscript refers to the self-pairing of \(l\). The assertion in the theorem and the equation cited from no. 267 must use the same invariant. |

## Verification

The final `chunks.py check` and the `pdflatex` wrapper compilation are run on the receiving side. Neither command was executed for this return. The formula sequence, labels, page marks 301–310, page continuations, and TeX grouping were checked by reading against the German.

On p. 308, a local TeX definition renders the nested citation as “cf. no. 135, IV” with the original subscript. It retains the citation's source tokens in the display because `chunks.py` does not mask a `\text` argument that contains a nested brace group. The definition is scoped to that display. No external source was fetched.

## 50_GORDAN_II_311-320

The German formulas are retained as supplied. The following corrections are proposed in footnotes, not entered into the formulas. The page numbers are printed page numbers.

| Statement ID | Page and formula | Proposed reading and reason |
| --- | --- | --- |
| II-287-p312-m | 312, display for \(m\) following (1) | Omit `\varrho` before the final `(k,\alpha\beta)^2`. The initial proportionality gives \(l=\alpha\beta\); substituting this in the second slot introduces no additional scalar. |
| II-287-2b | 312, (2b) | Supply the superscript \(4\) on both transvectants. These are scalar contractions of quartics; no. 289 also cites them as fourth transvectants. In the first contraction, after multiplication by `(\alpha\beta)^2` and expansion of `(kk_1)^2(\alpha\beta)^2`, each term contains one of the vanishing contractions from (2a) in the symbols \(k\) or \(k_1\). The second contraction follows by interchange. |
| II-287-p312-bracket | 312, bracket identity preceding (4) | Replace `(b\alpha)(b\beta)` in the braces by `(b\alpha)(a\beta)`. The determinant identity pairs one \(a\) and one \(b\) in each product. The supplied source comment confirms that the erroneous reading is in the print. |
| II-288-p313-square | 313, expansion after multiplying the square by `(a\alpha)^4` | The middle term should read `-2(a\alpha)^5(a\beta)\alpha_x\beta_x`. It is twice the product of the two summands of the binomial, multiplied by the stated factor. |
| II-289-p314-k-alpha-beta | 314, display beginning `(k\alpha)^3(k\beta)` | Omit the factor \(2\). For the coefficient with three alpha slots and one beta slot, each pair of slots supplies two choices for the beta slot. Interchanging \(a\) and \(b\) makes the two contributions equal. The normalized polarization divides the resulting sum by four, leaving the product on the right without a factor \(2\), as on p. 312. |
| II-290-p315-sextic | 315, three-term sextic expansion | On the right read `(a\beta)^6` and `(a\beta)^3` in place of `(\alpha\beta)^6` and `(\alpha\beta)^3`. The surviving terms select the second summand zero, three, and six times. |
| II-292-p316-delta-k | 316, second transvectant of `\varDelta+(A/3)k` with \(k\) | Read `(B/6)k` for `(B/6)f`. The quartic identity gives the former; \(f\) is of the wrong order. The following deduction is unaffected, since \(B=0\) in this case. |
| II-292-p317-mixed | 317, addition after multiplication by `\alpha_x` and `-\beta_x` | Read `-(a\alpha)\beta_x` in the braces. Direct substitution from the two preceding equations gives this sign and bracket order, and the braces then equal `(\alpha\beta)a_x`. |
| II-292-p317-identity | 317, sixth-power identity after the mixed product vanishes | The first term inside the braces should be `(a\beta)\alpha_x`. This is the first summand of the bracket identity for `(\alpha\beta)a_x`; the bracket does not involve only \(\alpha\) and \(\beta\). |
| II-292-p317-binomial | 317, reduction to a binomial | The left-hand side should be `a_x^6(\alpha\beta)^6`, and the last term on the right should have a plus sign. The left-hand side is unchanged from the preceding identity, and the two surviving terms are sixth powers. To see that no mixed term survives, expand `a_x^4(a\alpha)(a\beta)=0` in the independent linear forms \(\alpha_x,\beta_x\) using the same bracket identity. Its five coefficients are precisely the five mixed symbolic factors, up to nonzero numerical factors and powers of the nonzero bracket. |
| II-292-p318-converse | 318, first line of the display for `\alpha^4(k\alpha)` | Read `a_xb_x^2` for `\alpha_x\beta_x^2`. In the first transvectant of the symmetric quartic product `(ab)^4a_x^2b_x^2` with the linear factor, contracting an \(a\)-slot or a \(b\)-slot yields the same expression after interchanging the dummy symbols. This gives the first-transvectant factor `(a\alpha)a_xb_x^2` used on p. 311 and in the next line of the display. |

For the quartic identity on p. 316, write \(k\) with binomially weighted coefficients \(a,b,c,d,e\). The first three binomially weighted coefficients of \(\varDelta=(k,k)^2\) are \(2(ac-b^2)\), \(ad-bc\), and \((ae+2bd-3c^2)/3\). The leading coefficient of \((\varDelta,k)^2\) is then \(a(2ae-8bd+6c^2)/6=aB/6\). This computation holds in any determinant-one coordinate system, giving the quartic identity.

Two readings left as notation rather than treated as misprints: the dot-separated scalar factors in (4) on p. 312 may use the same dummy symbol independently; the stacked comparison in the first case on p. 317 is retained, where the argument requires \((\alpha\beta)\ne0\). In the lead-in to (3) on p. 312, the second relation follows by interchanging the linear factors.

## Validation

Compared the English against the German page by page by reading, including the sequence of formulas, the ten page marks, and the brace and environment structure. The final `chunks.py check` and the `pdflatex` compilation are run on the receiving side; neither was run in this batch. No additional source was fetched.

## 51_GORDAN_II_321-330

The printed formulas are retained. The proposed readings below are given in translator’s footnotes. Statement IDs identify the checks in `CHECK_EVENTS.tsv`; they are not new equation labels.

| Statement ID | Page and location | Proposed reading and check |
| --- | --- | --- |
| `II.321.296.UV` | 321, no. 296, displayed reduction of the problem | Read the last factor as \(Q^\mu\), with \(\mu=0\) or \(1\), to make its optional occurrence explicit. The identity for \(Q^2\) removes higher powers, and no. 297 immediately considers products in which \(Q\) is absent. |
| `II.323.300.replacement` | 323, no. 300, last sentence | Read \((f^2,Q)^3\) for \((f^2,\Theta)^3\). The displayed term is taken from the transvectant with \(Q\); the quadratic \(\Theta\) cannot supply three linear factors. |
| `II.324.300.table.1` | 324, no. 300, row 1) of the table | Read \(\varphi=\alpha_x^3\) and \(Q=(\alpha\Delta)\alpha_x^2\Delta_x\). These are the symbols of the cubic and its Jacobian already used in nos. 296 and 300. |
| `II.326.302.VI.rs` | 326, no. 302, (VI), last line | Read \((sr)\) on the left, or negate the entire chain to its right to retain \((rs)\). Since \(r=-(\Delta,p)\), equation (II)(2) gives \((rs)=-((\Delta,\Theta),p^2)^2=\tfrac12(A_{f\Delta}L-A_{\Delta\Delta}F)\). |
| `II.326.303.p-introduction` | 326, no. 303, inline product just before the closing display | Read \((a\alpha)^2(\alpha\beta)\beta_x^2\). The preceding display has two factors \(\beta_x\), and the substitution of \(p\) does not contract either of them. |
| `II.327.303.IX.r` | 327, no. 303, (IX), line for \(-r\) | Read \((\alpha\beta)^2(\beta p)\alpha_x\) and \((\alpha_x^3,(\beta p)\beta_x^2)^2\). The first expression results from one convolution with the quadratic \(\Delta\); the second has \(\Theta\) as its quadratic argument. |
| `II.327.303.IX.L` | 327, no. 303, (IX), line for \(L\) | Add superscript \(2\) to the transvectant of the two quadratic arguments. Two bracket contractions yield \((\alpha\beta)^2(\alpha p)(\beta p)\); the first transvectant of \(\Theta\) with itself vanishes. |
| `II.327.303.IX.proof` | 327, no. 303, proof of the last line of (IX) | Read \(((\alpha p)\alpha_x^2,a_x^2)\). The quadratic \((\varphi,p)\) is its first argument; the stated next expression follows by consuming one of its two linear factors. |
| `II.327.304.quadratic-expansion` | 327, no. 304, middle line of the expansion of \(F^2f\) | Read \((f,pq)^2\) for \((f,pq)\). The preceding expression contains \((ap)(aq)\), the result of two convolutions; (VII) gives its value as zero. |
| `II.327.304.quadratic-quotient` | 327, no. 304, display for \(Ff\) | Read \(p_x^2\) for \(p_x\). Division of the preceding line by \(F\) leaves the exponent unchanged, in agreement with (IV)(1). |
| `II.328.305.multiplied-identity` | 328, no. 305, display immediately after (2) | Read \((\Delta p)\) for \((Ap)\). The first parenthesis is the left-hand side of (1), before the substitution for \(y\). |
| `II.329.306.p` | 329, no. 306, second display representing \(p\) | Read \(((\alpha\lambda)\alpha_x^2,\mu)\). The condition at the start of no. 306 identifies the first argument with \(\lambda\nu\). |
| `II.329.306.F` | 329, no. 306, last summand in the expansion used for \(F\) | Read \(\tfrac14\mu^2(\lambda\nu)^2\). It is the square of the second summand of \(p\); the exponent belongs outside the bracket. |
| `II.330.306.AfDelta` | 330, no. 306, display preceding (2) | Read \(\alpha_x^2\) for \(a_x^2\) and \((\lambda\nu,\mu\nu)^2\) for \((\lambda\nu,\mu\nu)\). The stated condition gives \((\alpha\lambda)\alpha_x^2=\lambda\nu\), and the normalized second transvectant is \(\tfrac12[(\lambda\mu)(\nu\nu)+(\lambda\nu)(\nu\mu)]=\tfrac12(\nu\mu)(\lambda\nu)\). |

The notation \((\varphi,p)^2\) and \((\Theta,p)^2\) with \(p\) linear is retained as shorthand for two convolutions with \(p\): no. 303 makes this usage explicit, and no. 300 writes the same operation with \(p^2\) as the second argument. “Linear invariants” in the prose of no. 304 follows the German; the four forms meant there are the linear covariants.

## Verification

- **Manual comparison:** Read printed pp. 321–330 against the German in order, checking the formulas, labels, page marks, braces, and LaTeX environments. The terminal `\weberpage{331}` is retained as a boundary marker; no prose from p. 331 is included.
- **`chunks.py check`:** Run on the receiving side. No program output was produced in this run.
- **`pdflatex` compilation:** Run on the receiving side. No compiler result was produced in this run.

## 52_GORDAN_II_331-340

The readings below are given in notes only. The formulas and references in the translated text retain the supplied transcription. No additional source was fetched.

| Printed page and location | Printed reading and correction | Check |
| --- | --- | --- |
| 331, no. 309, case 2, list of six forms | Read $(\varphi,\Delta^2)^3$ for $(\varphi,\nabla^2)^3$ in the last entry. | The second pair is $\Delta,\varphi$, and the list of linear forms on p. 333 has the corrected entry. |
| 331, no. 309, case 4, first and second transvectant lists | Read $(K,\Delta)$ and $(K,\Delta)^2$ for $(Q,\Delta)$ and $(Q,\Delta)^2$, respectively. | Interchanging the two systems sends $Q$ to $K$ and $\nabla$ to $\Delta$. The second-order entry is listed on p. 333 and evaluated in no. 317, (2). |
| 332, no. 309, repeated display defining $G$ | Read $a_x\alpha_x$ for $\alpha_x\alpha_x$. | Both the original definition of $G$ and the ensuing bracket-product expansion have $a_x\alpha_x$. |
| 332, no. 309, list of third transvectants | Read $(K,f)^3$ for $(Q,f)^3$, and $(K,\Delta^2)^3$ for $(K,\nabla^2)^3$. | These are the images of $(Q,\varphi)^3$ and $(Q,\nabla^2)^3$ under interchange of the systems. The reduction that follows is explicitly for $(K,\Delta^2)^3$. |
| 332, no. 309, two-term expansion of $(K,\Delta^2)^3$ | Append $\Delta_{1x}$ to the second summand. | All three convolutions use the polar factors with argument $y$; neither summand can lose the remaining factor $\Delta_{1x}$. With it restored, the difference of the terms before weighting contains $(\alpha\nabla)^2$, by $(\alpha\Delta)(\nabla\Delta_1)-(\alpha\Delta_1)(\nabla\Delta)=(\alpha\nabla)(\Delta\Delta_1)$. |
| 332, no. 309, sentence following the squared binomial | The first term vanishes by $(b\Delta)^2$; the last vanishes by $(a\Delta)^2$, not by the same printed factor. | Squaring the second term of the binomial gives the latter bracket square, which vanishes by the same identity. |
| 333, no. 309, final reduction of $(K,\Delta^2)^3$ | Read $(f,(f,\varphi)^2)^2=(f,\Theta)^2$ for $(f,(f,\varphi))^2$. | The bracket-product expansion gives $b_x(b\Theta)^2$. The printed transvectant with $(f,\varphi)=\vartheta$ would be cubic rather than linear. |
| 333, no. 309, list of seven invariants | Read $(K,f)^3$ for the final $(Q,f)^3$. | Convolving $Q=(a\Delta)a_x^2\Delta_x$ fully with $b_x^3$ gives $(Q,f)^3=(a\Delta)(ab)^2(\Delta b)=-(ab)^2(a\Delta)(b\Delta)=-A_{\Delta\Delta}$ by no. 313, (7). The printed entry thus repeats an invariant already listed; the counterpart of $(Q,\varphi)^3$ is $(K,f)^3$. |
| 334, no. 311, (1) | The middle expression should read $-2\bigl((a\alpha)^2a_x\alpha_x,\Delta\bigr)$. The delimiter carrying the exponent in print closes too early. | The normalized first transvectant is $(\Theta,\Delta)=\tfrac12(a\alpha)^2\Delta_x\{(a\Delta)\alpha_x+a_x(\alpha\Delta)\}$. Multiplying by $-2$ gives the preceding display for $(f,p)$. |
| 336–337, no. 313, substitution just before the first display on p. 337 | Read $(\alpha\Delta)^2(ab)^2$ for $(a\Delta)^2(ab)^2$. | This is the product on the left of the squared bracket identity and the product present in the displayed expression for $p^2$. |
| 337, no. 313, reference immediately before (11) | Read no. 311, (1), for no. 310, (1). | No. 311, (1) identifies $-2(\Theta,\Delta)$ with $(f,p)$. |
| 338, no. 315, reference introducing the fundamental relation | Read no. 311, (5), for no. 310, (5). | No. 311, (5) is the fundamental relation written out symbolically here. |
| 339, no. 315, (3) | Read $(\alpha b)(\alpha p)\alpha_x b_x^2$ on the left, in place of $(\alpha b)(\alpha p)a_x b_x^2$. | Substituting $b$ for $a$ and $(p_2,-p_1)$ for $y$ in the preceding polar expansion leaves $\alpha_x$ unchanged. Reversing $(b\alpha)$ changes the sign, giving the second term of (2) and the stated right-hand side of (3). |

`CHECK_EVENTS.tsv` records the checks of the two numbered equations with misprints in their formulas. Checks of the unnumbered passages and cross-references are given above.

## Verification

The formula sequence, equation labels, page marks, and brace balance were checked by reading the translation against the German, and the LaTeX was reviewed without execution. Both `python chunks.py check de_II_331_340.tex en_II_331_340.tex` and the `pdflatex` compilation are run on the receiving side.

## 53_GORDAN_II_341-350

The transmitted formulas are retained in the English TeX. The readings below are supplied in translator’s footnotes; the identifiers correspond to `CHECK_EVENTS.tsv`.

| Statement ID | Page and location | Reading and reason |
| --- | --- | --- |
| `341.318.linear-list` | 341, second series of linear covariants | The first entry after the semicolon is \((\varphi,p^2)^2\). A first transvectant of a cubic and a quadratic has order three, not one. The intended entry is calculated in (5). |
| `342.318.expansion` | 342, opening display | In the braces read \(-a_x(p\alpha)+p_x(a\alpha)\); on the last line read \((a\alpha)^3p-(a\alpha)^2(p\alpha)a_x\). Expansion of the brackets gives \((ap)\alpha_x=(a\alpha)p_x-(p\alpha)a_x\). |
| `342.318.Jp` | 342, short identity immediately before (5) | Read \((\varphi,(ap)a_x^2)^2=Jp-(\Delta,\pi)\). The following evaluation of \((\alpha a)^2(p\alpha)a_x\) as \((\Delta,\pi)\) is correct; that term enters with a minus sign. |
| `342.318.5` | 342, no. 318 (5) | Read \(-J(\Delta,\pi)\) as the last term. Substituting the corrected short identity into the expansion of \((\varphi,p^2)^2\) gives this sign. |
| `342.318.6` | 342, no. 318 (6) | Read \(+J(V,p)\) as the last term. Interchanging the cubics interchanges \(\Delta,V\) and \(p,\pi\), and negates \(J\). |
| `342.318.nested-phi-p2` | 342, alternative expression for \((\varphi,p^2)^2\) | The intermediate expression is \(-((f,\pi),p)\), with no outer superscript 2. The two linear slots of \(p^2\) give successive first contractions with \(p\). |
| `342.318.nested-f-pi2` | 342, alternative expression for \((f,\pi^2)^2\) | The intermediate expression is \(-((\varphi,p),\pi)\), with no outer superscript 2, for the corresponding reason. |
| `343.319.3` | 343, no. 319 (3), middle line | Read \(\left(\Theta,(b\beta)^2b_x\beta_x\right)^2\). Both slots of the quadratic \((b\beta)^2b_x\beta_x\) have been contracted, giving the invariant \(A_{\Theta\Theta}\). |
| `346.322.IV` | 346, no. 322 (IV), second line | Read \(A_{VV}\Delta\) for \(A_{V\Delta}\Delta\), by interchanging the cubics in the first line. The printed term also has the wrong bidegree: \((4,2)\) instead of \((2,4)\). |
| `346.322.V` | 346, no. 322 (V), second through fourth lines | On the second line read \(A_{VV}p\), as in no. 318 (4). On the third and fourth lines read \(-J(\Delta,\pi)\) and \(+J(V,p)\), respectively, as in the corrected no. 318 (5) and (6). |
| `347.323.square` | 347, no. 323, first display | The final term is \((\Delta p)^2\pi^2\), from the square of \(-(\Delta p)\pi_x\). |
| `349.326.jF-derivation` | 349, no. 326, calculation preceding (3) | On the second line read \((\vartheta,\varphi p)^4\) in place of \((\vartheta,fp)^4\), by linearity. On the third line read \(((\vartheta,\varphi)^3,p)\): the fourth transvectant with \(\varphi p\) uses three contractions with \(\varphi\) and one with \(p\). The last line and (3) then follow as printed. |
| `349.326.j-condition` | 349–350, no. 326, condition referring to (3) | Read “the square of the invariant \((p\pi)\).” Equation (3) gives \(j_F=12\Omega^2=3(p\pi)^2\), not a constant multiple of \((p\pi)\). |
| `350.327.change-of-pair` | 350, no. 327, first display | Read \(-(p\pi)^3R_{F_1,F_2}\) on the left. The coefficient matrix for the displayed ordered pair has determinant \(-\pi_2p_1+\pi_1p_2=-(p\pi)\). In the Sylvester determinant there are three copies of the change of pair, one for each degree-two monomial multiplying the cubics. |
| `350.327.derivatives` | 350, no. 327, specialization to derivatives of \(F\) | The stated right-hand side \(R_{2\Omega\varphi,-2\Omega f}\) is correct for normalized first derivatives \(F_i=\tfrac14\partial_{x_i}F\). If “first partial derivatives” means ordinary derivatives, read \(R_{8\Omega\varphi,-8\Omega f}\). This scale does not affect the subsequent calculation up to numerical factors. |
| `350.327.discriminant` | 350, no. 327, discriminant display | Read \(6\cdot12^2\Omega^4+64\Omega^3J^3\). The minus in \(6j_F^2-i_F^3\) acts on \(i_F^3=(-4\Omega J)^3\). |
| `350.327.resultant` | 350, no. 327, final resultant display | At the scale printed there, read \(32\{27\Omega+2J^3\}\). The text sets aside an overall numerical factor, but that cannot change the relative sign. With the usual Sylvester normalization \(R_{x_1^3,x_2^3}=1\), the expression is \(J^3+\tfrac{27}{2}\Omega\). |
| `350.328.omega` | 350, no. 328, inline equality following the six linear covariants | Read \(2\Omega=(p\pi)\), as in no. 322 (VII). The vanishing assertion is unaffected. |

As a check on the signs in nos. 318 and 327, take \(f=x^3+y^3\) and \(\varphi=x^3+x^2y\). The normalized transvectants give \(\Delta=2xy\), \(V=-2x^2/9\), \(\Theta=xy+y^2/3\), \(p=-2x/3\), \(\pi=-2y/9\), and \(J=-1\). Then \((\varphi,p^2)^2=0\), whereas the printed right-hand side of no. 318 (5) gives \(4y/9\). Also \(2\Omega=(p\pi)=4/27\). The two cubics share \(x+y\), and the corrected resultant vanishes; the printed relative sign does not give zero.

The \(3C\) in the quartic display in no. 324 (p. 348) is not a forced correction. The usual binomial normalization would have \(6C_{\mathrm{norm}}\) there, but the text does not independently fix \(C\); the display can stand with \(C=2C_{\mathrm{norm}}\).

## Validation

- **`chunks.py check`:** Run on the receiving side. The formula sequence, `\weq` labels, and `\weberpage` marks were checked against the German by inspection.
- **`pdflatex`:** Run on the receiving side. Braces and environments were checked by inspection. The footnotes use `\ensuremath` for editorial mathematics, outside the transcribed formulas.

## 54_GORDAN_II_351-360

The readings below are suggested in footnotes; the formulas in the translation retain the supplied German TeX. The page numbers are the printed folios. The two unnumbered advertisement pages following p. 360 are translated in their supplied order, without adding page marks. No outside witness was fetched.

| Statement ID | Page and location | Misprint and reason for the proposed reading |
| --- | --- | --- |
| II.351.transvectant | 351, transvectant immediately after the relation preceding no. 330 | Read `\lambda\cdot(\varphi,\pi)` for `\lambda\cdot(\varphi,p)`. Since `p=\lambda\pi`, bilinearity identifies the corrected term with `(\varphi,p)`. |
| II.351.eq1 | 351, (1) preceding no. 330 | The left side should be `\pi`. Taking the second transvectant with `V` leaves `(f,V)^2=\pi`, since `(\varphi,V)^2=0`. |
| II.351.eq2 | 351, (2) preceding no. 330 | The left side should be `\lambda p`. Taking the second transvectant with `\Delta` leaves `\lambda(\varphi,\Delta)^2=\lambda p`, since `(f,\Delta)^2=0`. |
| II.351.quotient | 351, comparison of (1) and (2) | The corrected equations give `(\Delta r)^2\pi=\lambda(Vr)^2p`. In the displayed quotient, read `\pi` on the left and `p` in place of `\pi` on the right, when the denominator is nonzero. |
| II.352.product | 352, no. 330, first aligned display | The last two right-hand expressions lack a factor of 2. In the normalized first transvectant with `p`, contracting either linear factor of `\Delta_x\Theta_x` gives one term of the sum, and the sum is divided by 2. |
| II.352.jacobian | 352, no. 330, display immediately before the conclusion that `p` divides `f` cubically | Restore `1/2` before both `(f,p)` and `a_x^2(ap)` to agree with the identity from no. 322 quoted above. The vanishing conclusion does not depend on the scalar. |
| II.353.multiplier | 353, no. 331, four-row determinant used as multiplier | The second row should be `(\Delta_2,-\Delta_1,0,0)`. Contraction in the bracket gives `a_1\Delta_2-a_2\Delta_1`, the same ordering used for `V` in the fourth row. |
| II.354.cubic-symbol | 354, no. 331, first sentence | Read `\varphi=\alpha_x^3`, not `\varphi=a_x^3`. The determinant (1) pairs the coefficients of `\varphi` with `\alpha`, distinct from the coefficients of `f`. |
| II.355.f2 | 355, no. 333, normalized second coordinate derivative | Read `a_x^{n-1}a_2`. The exponent `n-2` is inconsistent with a single differentiation of `a_x^n` and with the subsequent use of Euler's theorem. |
| II.356.psi0 | 356, no. 334, display for `\psi_0` | The quotient written without a subscript in `f\cdot u` is `u_0` in this display, as the index of the form and the value specified at the end of the line indicate. |
| II.356.polar | 356, no. 334, polar display before (3) | Read `nf_yU_\varrho` for `nf_y`. Differentiating the product `f\cdot U_\varrho` in the direction `y` leaves the factor `U_\varrho` in the term in which `f` is differentiated. |
| II.357.y1 | 357, no. 335, substitution used to obtain `u_3` | Replace `y_1`, not `y`, by `f_2`, in agreement with the substitution made immediately before no. 334 (3). |
| II.357.u5 | 357, no. 335, display for `u_5` | Read `u_5=((f,f)^4,f)f^2-(f,f)^2((f,f)^2,f)`. The recurrence gives `u_5=H_4f^2-2u_2u_3`, with `2u_2=(f,f)^2` and `u_3=((f,f)^2,f)`. |
| II.358.typical | 358, no. 335, general typical representation | With the displayed substitution and modulus, insert `(-1)^k` in the term of index `k`. The inverse substitutions are `y_1=(x_1\xi-f_2\eta)/f` and `y_2=(x_2\xi+f_1\eta)/f`; thus `fa_y=a_x\xi-(af)\eta`. Raising this expression to the `n`th power and using `\psi_k=fu_k` gives the stated signs. |
| II.358.quartic | 358, no. 335, quartic example | The terms with `u_1` and `u_3` in the first line, and the term with `T` in the second, take minus signs by the same inverse substitution. The term with `u_1` vanishes in any event. |
| II.358.j | 358, no. 335, final expression for `j` | Read the trailing `\cdot` as a full stop. Expanding the substituted determinant gives the complete numerator shown, and the odd associated coefficient occurs only squared. |
| II.359.range | 359, no. 336, range and comparison of counts | The normalized transvectants use `1\le k\le\lfloor n/2\rfloor` for `G_{2k}` and `1\le k\le\lfloor(n-1)/2\rfloor` for `H_{2k}`. The latter needs `2n-4k>0`, the order of `G_{2k}`. With `f` there are `n` entries; the indexed list of associated forms also includes the two fixed values `u_0` and `u_1`. |
| II.359.theorem | 359, no. 336, quoted theorem | Read `n` in place of `(n+1)` for the number of indicated forms. The count is `1+\lfloor n/2\rfloor+\lfloor(n-1)/2\rfloor=n`; the statement concerns generation with powers of `f` allowed in the denominator, not independence of the generators. |
| II.359.symbolic-H | 359, no. 337, symbolic expansion of `H_{2k}` | Insert a closing parenthesis at the end of the penultimate line. The two terms inside it are the two contractions in the first transvectant of the product with `c_x^n`. |
| II.360.H-recurrence | 360, no. 337, collected recurrence for `H_{2k}` | The coefficient of `u_{k+1}u_k` should be `(-1)^k[\binom{2k}{k}-\binom{2k}{k-1}]`. The second contribution is at binomial index `k+1` and has the opposite sign. The examples at `k=2` and `k=3` accordingly give `2` and `-5`. |

## Validation

The English was collated by reading against the German page by page, including the formula sequence, page marks, braces, and display delimiters. The translator's footnotes are outside the source formulas and use `\ensuremath` for mathematical notation.

- `python chunks.py check de_II_351_360.tex en_II_351_360.tex`: run on the receiving side.
- `pdflatex` compilation in the wrapper: run on the receiving side.
