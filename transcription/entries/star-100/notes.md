# Notes: *100. Definition and elementary properties of cardinal numbers (PDF 49–53)

## What was done
- Pass 1: read the five pages with the OCR text beside them and wrote `manifest.md`.
- Pass 2: transcribed the entry into `source/entries/star-100.ptx`. The prose comes from the OCR, checked against
  300 dpi zooms. All the mathematics was read from 300 dpi zooms, and from 600 dpi zooms for single marks.
  There are page comments for pp. 13–17 (PDF 49–53).
- Pass 3: `./scan validate` is clean and every reference has its target.
- The entry runs from the heading on PDF 49 to the foot of PDF 53. *101 begins on PDF 54.

## Structure
- "Summary of *100." (italic heading, PDF 49) is a `paragraphs` titled "Summary of *100" (`star-100-summary`).
  The propositions it quotes are displays without ids.
- Each numbered proposition or definition (PDF 50–53) is its own `md` inside a `p`. Its first words are the bold
  printed number, `{\ast}\mathbf{100{\cdot}31}.\quad`, the same form `note-cardinal-correlators` uses for quoted
  propositions. The `xml:id` is `star-100-` plus the printed digits after the point (`star-100-01`,
  `star-100-321`, …), and an `<!-- Original: *100·NN -->` comment comes before each. PreTeXt numbers none of them.
  - Schema: an `md` with an `xml:id` may not contain `mrow`s. For the propositions printed on two lines (*100·12,
    ·14, ·15, ·35) the id is on the first `mrow`.
- "Dem." is `<em>Dem.</em>` followed by one `md`. Each printed line is an `mrow`, and the step numbers (1), (2), (3)
  are `\tag{n}` on their line.
  - Layout of the proofs: lines that begin with ⊢ start at the alignment point. The bracketed references of
    continuation lines ([*100·1], …) stand to the left of that point, and the continuation itself is indented
    with `\qquad`.
  - In the original, the references are flush left in the same column as ⊢, and continuation lines are aligned
    under the sign they continue. The difference is typographic.
- The references printed after a proposition ("[*32·13 . *73·31 . (*100·01)]") stay in the display after a
  `\qquad`, as printed. For *100·12 and *100·14 they are on a second line, as printed.

## Display count (page by page; the file has the same number of `md`)
- PDF 49: 12. There are 12 summary lines: ·01, ·02, ·1, ·3, ·31, ·321, ·33, ·4, ·42, ·45, ·51, ·52, each its own `md`.
- PDF 50: 17. There are 13 propositions and the proofs of ·13, ·15, ·16 and ·21.
- PDF 51: 15. There are 8 propositions, the proofs of ·321, ·33 and ·35, the fallacious proof (3 lines), and three
  displays in the prose ("α sm β . ⊃ . ∃! …", "Cl‘(α ∪ −α) sm …", "∼∃! …").
- PDF 52: 13. There are 8 propositions and the proofs of ·42, ·44, ·5, ·51 and ·511.
- PDF 53: 13. There are 10 propositions and the proofs of ·521, ·53 and ·64.

## References
- In the prose, own-entry references are `xref`s with `text="custom"`: (*100·1—·16), (*100·6—·64), and
  *100·321·33·34 (three xrefs side by side, printed as one).
- "(*102)" → `xref` star-102. "the introduction to the present section" (PDF 50) → `xref` part3-section-a on
  "the present section".
- References inside the mathematics (brackets in proofs, "⊢ . *100·11 . *33·6 . ⊃") cannot be links. Each display
  that cites a proposition outside this entry is followed by one `<!-- XREF: … -->` comment listing them all. These
  are all Volume I. Own-entry citations inside displays are left unlinked and uncommented. **Reviewer check:**
  whether the book wants anything more for these.
- *10·1 in the prose (PDF 51) has an XREF comment (Volume I).

## Broken or faint print (kept at the sensible reading, commented in the source)
- **PDF 53, *100·521, Dem. line (1):** the page prints "⊃ : γ ∈ sm‘‘μ . ⊃   n‘‘sm‘‘μ = Nc‘γ". The point after the
  second ⊃ and the "s" of the first "sm" are missing (broken type, confirmed at 600 dpi). I supplied
  ". sm‘‘sm‘‘μ", which lines (3) and the proposition require, and kept an `UNREADABLE` comment.
- PDF 50, *100·13 Dem.: the points of "*73·1" and "*33·61" are faint.
- PDF 50, *100·22: the point of "*72·12" is not visible.
- Faint points in the numbers *100·15 (PDF 50), *100·31 (PDF 51), *100·521, *100·6, *100·621 and *100·63 (PDF 53).
- PDF 52, *100·51: there is a speck before the point after "NC" ("NC·."). Read as one point.
- PDF 52, *100·51 Dem. line (2): the point after ⊢ prints like a comma. Read as a point.
- PDF 53: a speck stands in the left margin before "*100·521". Ignored.
- PDF 53, *100·53 Dem., last line: in the substitution sign (3) with ν, μ over μ, ν, the bar is faint and broken.
  Written `(3)\frac{\nu, \mu}{\mu, \nu}`. **Reviewer check** that PM's substitution sign is wanted as a fraction.

## Looks wrong in the original (kept as printed)
- Nothing beyond the broken type above. The OCR's "eqnivalences" (PDF 51) is "equivalences" on the page.
- PDF 52, *100·41: "[*100·4·2 . *14·204]". Checked at 600 dpi: it really is "*100·4·2" (i.e. *100·4 and *100·2), not
  "*100·42".

## Judgments for the reviewer
- PDF 49/50: *100·01 and *100·02 are printed twice, once in the summary and once at the head of p. 14. Only the
  p. 14 copies carry the ids.
- PDF 50, *100·13 Dem. step 2: "D‘R = β", as printed.
- PDF 53, *100·61: "β = ι‘x ∪ ι‘y", with x free, as printed (checked at 600 dpi).
- PDF 53, *100·62 "x↓‘‘α" and *100·621 "↓x‘‘α": a plain down arrow, written `x {\downarrow} \pldescf\alpha` and
  `{\downarrow}\, x\pldescf\alpha` (as in note-cardinal-correlators).
- Paragraphing: text after a display that is printed indented starts a new `p`. Text set flush left would continue
  the paragraph, but none occurs in this entry.
- The "Dem." of *100·21 is printed on the same line as its first step. Here it is a paragraph with the display
  after it, like the others.

## Conventions used / to add
- Used as in note-cardinal-correlators: single dot `\mathrel{.}`, colon `:`, `\descf` and `\pldescf`, ε_Δ as
  `\epsilon_{\Delta}`, ↾ as `\upharpoonright`, breve `\breve{R}`, `\mathrm{Cls}^2\,\mathrm{excl}`.
- **Conventions to add** (choices this entry made):
  1. `:.` is written `:\mathrel{.}` and `::` is written `::`.
  2. "sm" as a relation between classes: `\alpha \mathrel{\mathrm{sm}} \beta`. →sm (*100·01): `\overrightarrow{\mathrm{sm}}`.
  3. Arrows over D and the reversed D (*100·13): `\overleftarrow{\mathrm{D}}`, `\overleftarrow{\convdom}`.
  4. β̂ (class abstraction): `\hat{\beta}\,`.
  5. ∃ ! as `\exists !\,`; E!! as `\mathrm{E}!!\,`; ⊃ with a subscript `\supset_{x,y}`; ≡ with a subscript
     `\equiv_{\gamma}`; disjunction `\vee`; negation `{\sim}`.
  6. Hp, Prop, Fact, Transp: `\mathrm{…}`. A typically determined Nc with its type: `\mathrm{Nc}\,(\alpha)`.
  7. Layout of a star chapter: the summary as a `paragraphs` "Summary of *NNN"; one `md` per numbered proposition
     with the bold printed number inside and the id `star-NNN-digits`; proofs as `<em>Dem.</em>` plus an `md` with
     `\tag{n}` steps and the bracketed references left of the alignment point. Later star entries should agree.

## Macros added
None. Only existing macros are used (`\descf`, `\pldescf`, `\convdom`).

## Renumbered divisions
None.
