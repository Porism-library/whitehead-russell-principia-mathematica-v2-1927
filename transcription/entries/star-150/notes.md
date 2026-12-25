# Notes: star-150 (*150. Internal transformation of a relation)

## What was done

- **Pass 1.** I surveyed PDF pages 334–345 against the OCR text and wrote the manifest.
- **Pass 2.** I wrote `source/entries/star-150.ptx` one page at a time:
  - The prose comes from the OCR, checked against the page images.
  - Every formula was read from 300-dpi zooms. Doubtful glyphs were read again at 400–600 dpi.
  - The layout follows `star-122.ptx`:
    - Each proposition is a display that begins with its bold printed number and has the id `star-150-NNN`.
    - Proofs are `<em>Dem.</em>` followed by an aligned `md`, with hand tags for the steps.
    - Citations inside the mathematics are followed by `<!-- XREF -->` comments.
  - References in the prose to propositions of *150 are xrefs with `text="custom"`. A range such as "*150·32—·38" is two xrefs joined by an `mdash`.
- **Pass 3.** `./scan validate` reports the book clean, and every reference has its target.

Counts: 12 page comments, 83 propositions with ids, 143 `md` elements, one footnote (PDF 335).

## Conventions to add

- The semicolon of S;Q (*150·01) is `\semicol`, which is `\mathord{;}`. S† is `S{\dagger}`, as in star-113 and star-116.
- The sign ♀ of *38 with marks beneath it:
  - With ,, beneath (α ♀,, y): `\fsigndd`.
  - With a dot and a comma side by side beneath (Q ♀., y, *150·03): `\fsignsc`.
- The arrow with a dot and a comma beneath (Q ↓., ‘x, Q ↓., ;P) is `\dnsc`. It is the analogue of `\dnarr` (↓ with ,, beneath).
- An arrow or sign written before its argument (↓x;Q, ⥏λ;Q) is written `{\downarrow}\, x`, `{\fieldlim}\,\lambda`. These are ord forms, as in star-113.
- Every *150 proposition after *150·152 that is about S;Q needs these macros. The later entries of Part IV (*151 onwards) will use them constantly.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed; each zoomed to confirm)

- **PDF 341, *150·512.** It reads "α = C‘R . β = C‘Q . PRQ", where *150·51 and ·511 have P in that place (D‘P, ꓷ‘P). The page prints R (600 dpi).
- **PDF 343, *150·9, last line of the proof.** It reads "≡ . MQY", where the sense needs MQN. The page prints Y (600 dpi). In contrast, *150·91 on PDF 344 prints MQN.
- **PDF 338, *150·171, line [*13·22].** It reads "≡ . MQT", where the sense needs MQN. The page prints T.
- **PDF 345, *150·961, last line of the proof.** It begins with a two-bar "=" where the lines above begin with ≡ (600 dpi).
- **PDF 337 and PDF 338, *150·16, "R†(ṡ‘λ)".** It is printed without an inverted comma after R† (compare *150·1, "S†‘Q"). The same happens in "R†(P⥏λ)" in the proof of *150·17 (PDF 338).
- **PDF 334 and PDF 337, *150·02.** It prints "S†Q = S|Q|S̆" with no inverted comma. *150·1 then has both "S†Q" and "S†‘Q". All of these are kept as printed.

## For a reviewer to decide (the reading changes the mathematics)

- **PDF 344, *150·931.** The right side is printed "S ‘‘C‘‘C‘Q", with a clear gap between S and the double inverted comma and no visible subscript (600 dpi). Line (2) of the proof ends "= S_ε‘‘C‘‘C‘Q", so an ε may have dropped out of the print. I transcribed it as printed, `S\ \pldescf C\pldescf C\descf Q`, with a comment.
- **PDF 345, *150·95.** The statement ends "(S↾α)_ε;R = S;R". The page shows no ε on the second S (600 dpi), but the proof gives "(S↾α)_ε‘β = S_ε‘β" and then *150·35. I transcribed it as printed, with a comment.

## Faint or broken marks (kept at their sensible reading, with a comment)

- **Points not printed in star numbers:**
  - "*150 22" (PDF 335) and "*150 36" (PDF 336), both in the summary.
  - "*34 2" (PDF 337, proof of *150·13).
  - "*150 32" and "*43 5" (PDF 340), "*150 34" (PDF 340).
  - "*50 4", twice (PDF 341).
  - "*150 52" in the text (PDF 341).
  - "*150 6", "*150·4·601 6", "*150 73" and "*150 8" (PDF 342).
- **Specks:** several over or under words (PDF 334, 335, 336, 339, 341, 342, 344). Each is noted in a comment where it sits.

## Judgments

- The summary is a titled `paragraphs`, as in star-122. Its restated propositions are unnumbered displays with no ids. The ids go to the propositions after the rule.
- "the figure in the introduction to this section" (PDF 334) is an xref to the entry `part4-section-a`, with an XREF comment naming the figure on page 295 (PDF 331). That entry is still a placeholder, so the figure has no id yet.
- In the list on PDF 337 (∩, ∪, ∩̇, ∪̇, |, ↿, ↾, ⥏, ↑, ↓), the hook signs are read as follows:
  - ↿ (domain limitation) is `\upharpoonleft`.
  - ↾ (converse domain limitation) is `\upharpoonright`.
  - The barbed sign is `\fieldlim`.
  All three readings match star-122.
- Dotted against plain signs, each read on a zoom:
  - *150·201: Q ∪̇ Q̆ is dotted. In its proof, "Q‘‘ꓷ‘S ∪ Q̆‘‘ꓷ‘S" is plain.
  - *150·75: every ∪ is dotted (600 dpi).
  - *150·24: the outer ∃! signs are dotted, and those in the first line of the proof are plain.
- In *150·61, "u ♀ y" and "v ♀ y" carry no mark beneath ♀, so they are plain `\fsign`. The P ♀., of *150·601 and ·62 has the dot-and-comma mark.
- "z ≠ w" in *150·72 is printed as = with a stroke and is written `\neq`, as in star-113.
- The substitution brackets (*150·32, ·33, ·73, ·16, and the proofs of ·152, ·8, ·81, ·94) are written with `\frac`. Their columns are not aligned as the page sets them.
- Each cross-reference to an entry of this book (*164, *165, *151, *170, *176, *111, *116) is printed words with an XREF comment naming the entry, since those entries may not be transcribed yet. One exception: "*165" alone (PDF 342) is an xref to `star-165`. References to *1–*97 are marked Volume I, and those to *208 and *263 Volume III.

## Macros, settled when main was merged in

The macros `\semicol` and `\dnsc` this entry first added are now the book's `\rsemi` (from *152) and `\rdown` (from *165), the same printed signs. Only `\fsigndd` and `\fsignsc` are new. The names in the notes above and in the manifest are the ones first used.
