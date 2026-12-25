# Notes: star-114, *114. The arithmetical product of a class of classes

PDF 155–165, printed pages 119–129. File `source/entries/star-114.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 155 165`) and each page's line boxes
  (`./scan lines N`), and wrote `manifest.md`.
- Pass 2: transcribed page by page. Prose comes from the OCR, checked against 300-dpi zooms
  of each paragraph. Every formula was read from zooms, and doubtful glyphs from 600-dpi zooms.
  The markup follows the transcribed sibling star-110: the summary is a `paragraphs` block, and each
  proposition is a display headed by its bold printed number, with `xml:id` `star-114-NNN`.
  A `Dem.` is followed by a display with one `mrow` per printed line, and the
  bracketed references at the left margin go before the `&`. Proof steps carry `\tag{n}`. Page
  comments `<!-- page N (PDF M) -->` are placed where each printed page begins.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Macro added to `source/main.ptx`: `\newcommand{\bardownarrow}{\mathord{\overline{\downarrow}}}`.

Note: the line boxes from `./scan lines` are in points. Zoom boxes are in 150-dpi pixels, which is
the points × 2.083. Coordinates estimated by eye from the page image as displayed were wrong,
so all zoom boxes were computed from `lines`.

## References

- Whole entries: `*113` → `xref` star-113 (3 times), `*111` → `xref` star-111.
- Inside this entry, prose references are `xref`s with `text="custom"`. These are the ranges in
  the summary, *114·54, *114·6, *114·31, *114·301, *114·601, *114·621 and *114·63.
- References inside the mathematics cannot be links. Each display is followed by `XREF`
  comments that name entries in this book (star-100, star-101, star-111, star-113) or Volume I.
- In prose: *85·44 (PDF 156), *113·54 (PDF 160) and *74 (PDF 165) are printed words with
  `XREF` comments.

## Renumbered divisions

None.

## Conventions to add

- **ε as a relation**: the relation ε that is restricted or used as a term (`ε↾λ`, `(ε↾κ)_Δ`, the
  suffix of `T_ε`, `ε ↧“κ`) is written `\epsilon`, not `\in`. This matches `\breve{T}_{\epsilon}` and
  `\epsilon_{\Delta}` as used in other entries. Membership between terms stays `\in`.
- **ε_Δ**: `\epsilon_{\Delta}`. **Π of a product**: `\Pi\mathrm{Nc}\descf\kappa`.
- **Mult ax**: `\mathrm{Mult\,ax}`.
- **Double similarity**: `\mathrel{\mathrm{sm}\,\mathrm{sm}}`. Its barred form is
  `\mathrel{\overline{\mathrm{sm}}\,\overline{\mathrm{sm}}}`.
- **Relational inclusion** (⊂ with a dot inside, "S ⊂̇ sm"): `\mathrel{\dot{\subset}}`, the form
  already used in an earlier entry.
- **Dotted cup of relations** (∪̇): `\mathbin{\dot{\cup}}`. **Dotted existence sign** (∃̇!P):
  `\dot{\exists} !\,`.
- **Domain-limiting sign** (α ↿ R, *35): `\upharpoonleft`. Its partner R ↾ β is `\upharpoonright`.
- **Down arrow with a bar at the top** (ε ↧“κ, *85·5 ff.): new macro `\bardownarrow`.
- **Substitution brackets** (`(1) λ,κ / κ,λ`, `*82·43 ε,T_ε / P,Q`, `[*114·63 I/S]`): `\frac{..}{..}`.

## Kept as printed (possible misprints in the original), for the reviewer

- **PDF 159, *114·501 Dem.**: the proposition and line (1) have λ (`R ∈ ε_Δ‘λ`). The last two
  lines print κ instead: `R ∈ ε_Δ‘κ` and `(T‖T̆_ε)↾ε_Δ‘κ = (S‖S̆_ε)↾ε_Δ‘κ`. Confirmed on 600-dpi zooms.
- **PDF 165, *114·631**: the right-hand side is printed `ε_Δ‘α × ε_Δ‘α`, where the text on
  PDF 161 has `ε_Δ‘γ × ε_Δ‘γ`. Confirmed on a 600-dpi zoom.
- **PDF 163, *114·61 Dem., lines (4) and (5)**: the × of `S_×‘α` is printed raised, as a
  superscript (`S^×‘α`), in two places. It is kept as `S^{\times}`.
- **PDF 160, *114·57 Dem.**: the arrow in `ΠNc‘ε ↓“κ = ΠNc‘ε ↓“λ` is a plain down arrow. In
  *114·56, ·561, ·562 the same expression has the barred arrow. Kept as printed (`\downarrow`
  here, `\bardownarrow` there). **A reviewer should decide whether the two are one sign.**
- **PDF 155**: "commonly understood by a product" has no full stop. Kept, with a comment.

## Faint or broken marks (sensible reading, with a comment in the source)

- Raised points not visible in star numbers: "[*111 5]" (PDF 160), "[*85 44]" (PDF 160),
  "*114 605" and "Hp *114 604" (PDF 163), "*72 2·181·13·131" (PDF 163), "*114 604" (PDF 164).
  These are read as *111·5, *85·44, *114·605, *114·604 and *72·2·181·13·131.
- The suffix of ×_c is often printed small and nearly closed, like an "o". Examples are *114·31
  in the summary (PDF 156) and items (2) and (3) on PDF 160. It is read as c.
- "Thus e g." (PDF 161): the first point is not visible. It is read as "e.g.".

## Judgments a reviewer should check

- PDF 156, summary: the run of chief propositions is kept inside the summary `paragraphs`, as
  displays without ids, as star-110 does. The ids belong to the propositions proper.
- PDF 160: the four forms of the associative law are an `ol` with `marker="(1)"`. Item (4) ends
  "may be explained as follows." and the next paragraph continues it.
- PDF 160–161: the paragraph that begins "Suppose we have a number of pairs" runs across the page
  break into "where γ is the class of all the α's". It is kept as one `p`, with the page comment
  inside it.
- PDF 162, *114·602: "Dem." stands alone and is followed by the prose line "As in *114·601, we
  prove". Both are kept as printed.
- PDF 158, *114·5 Dem. line (2): `s‘D“ε_Δ‘λ ⊂ s‘λ . s‘ꓷ“ε_Δ‘λ ⊂ λ` was read on a 600-dpi zoom:
  first D, then the reversed D.
- The `\bardownarrow` glyph (PDF 159, zoomed at 1200 dpi) is a down arrow with a short stroke at
  its top that runs to the left. Its meaning was not checked against Volume I (*85·5).
- The lines of each multi-line display follow the page's own breaks: a reference bracket set on
  its own line under a proposition is its own `mrow`. Two exceptions: the long proof lines on
  PDF 157 and 158 (for example *114·3 (1) and (3)) stay single `mrow`s as printed, and they may be
  wide in the PDF build.
