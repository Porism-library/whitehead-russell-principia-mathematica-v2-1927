# Notes: *215. Stretches (star-215)

Printed pages 665–673, PDF 701–709. The entry starts at the heading at the top of PDF 701 and
ends at the foot of PDF 709. *216 begins on PDF 710.

## What was done

- Pass 1: read every page image with the OCR beside it. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/star-215.ptx` in the house style of star-207 and star-208.
  Each proposition is a display that starts with its bold printed number, with
  `xml:id` `star-215-NNN` and a `<!-- Original: *215·NNN -->` comment before it. Proofs are
  "*Dem.*" followed by a display of several rows. Proof steps are `\tag{n}`, and the bracketed
  margin citations (and "Similarly") are row labels before `&amp;`. I took the prose from the
  OCR and checked it against 286-dpi zooms. All the mathematics comes from 286–400-dpi zooms,
  and I went to 600 dpi for the doubtful places listed below.
- Added one macro to `source/main.ptx`: `\ddcap` = `\mathbin{\underset{,,}{\cap}}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page (scan / file): PDF 701 7/7, 702 11/11, 703 8/8, 704 9/9 (the
  ninth is *215·21's Dem, which continues on 705), 705 5/5 plus that continuation, 706 6/6
  (counting the end of *215·24's Dem from 705 as a continuation), 707 9/9, 708 7/7, 709 3/3.
- Counts: 37 numbered propositions (*215·01 to *215·543), all with ids. Three of them
  (*215·165, ·166, ·543) are also restated in the summary as displays without ids.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

- **PDF 701, *215·01**: "str‘P = α (α ⊂ C‘P . ...)" has no circumflex over the first α. The
  summary's display of the same definition has α̂. A reviewer should decide whether this is a
  printer's omission. It changes the notation.
- **PDF 704, *215·17**: the statement prints "P“α ∩ P“β ∈ str‘P" with no breve over either P.
  The proof's step (1) gives "P“β ∈ sect‘P . P̆“α ∈ sect‘P̆", which would need P̆“α ∩ P“β.
- **PDF 707, *215·4 Dem, last line**: "≡ . α, β ∈ μ . α P_lc μ :. ⊃ ⊢ . Prop". "α P_lc β"
  might be expected.
- PDF 708, *215·53 Dem step (1): "P→‘limax_P‘α ⊂ P“α" is repeated unchanged from the line
  above after the citation [*211·1], while the second half becomes "⊂ β". It is true as
  printed, so I record it only as an asymmetry.

## Faint or broken marks (kept at their sensible reading, commented in the source)

- PDF 701: the summary heading prints "Summary of *215. ." with a second dot. Ignored.
- PDF 703, *215·164 Dem step (3): "*215·163" has a speck after the first 1, so it looks like
  "*215·1·63". Read as *215·163. There is also a speck under the last ∩ of the statement.
- PDF 705: a blot on the arrow in the [*22·68] line of *215·21. Specks in "*215·1" and
  "[*22·47·49]" (*215·22), and in "[*40·13]" and "[*22·49·69]" (*215·23). Ignored.
- PDF 706, top line: the 1 of "*215·1" is broken and looks like "?". Read as *215·1.
- PDF 706, *215·3: the label (6) is damaged and looks like "(β)". Read as (6), which the last
  line cites.
- PDF 707: specks on "Hp", "[*170·1]", "*170·102", "[*215·1]" and "[Transp.(1)]". Ignored.
- PDF 708: specks on the label (3) of *215·52 and above the β of *215·53. Also the damaged n
  of "min_P‘β" in *215·54 step (2) (OCR "miop"). Read as min.
- PDF 709, *215·541: a speck under the ≡. Ignored.

## Judgments for the reviewer

- The interval signs of *215·18, ·31, ·32 and ·33 are the book's macros: P(x ⟼ y) `\intcc`,
  P(x ⊢ y) `\intco`, P(x ⊣ y) `\intoc`, P(x − y) `\intoo`. *215·31 is ⟼ (`\intcc`), *215·32 is
  ⊢ (`\intco`) and *215·33 is − (`\intoo`), each read on its zoom (PDF 704, 706, 707).
- P_cl ⥏ μ and P_lc ⥏ μ (*215·4, ·41, ·42, PDF 707): at 600 dpi the sign is an upright stroke
  with a barb at the top and at the foot, so I wrote `\fieldlim`.
- *215·19 (PDF 704): P² ⋐ J is the dotted inclusion `\mathrel{\dot{\subset}}` (600 dpi).
- *215·16 (PDF 702): "(sect‘P) ∩„ “sect‘P̆" is a plain ∩ with a double inverted comma under it
  (600 dpi, no dot). I wrote it with the new macro `\ddcap`, on the model of `\ddcup`.
- *215·51 (PDF 708): "ῐ‘(α ∩ β)" has a breve over the iota. It is written `\breve{\iota}`.
- Arrows: max, min, seq, prec, lt and limax carry an arrow (`\overrightarrow{\mathrm{max}}_P`)
  exactly where the page prints one: in *215·164, ·166 Dem, ·2 and its Dem. In *215·166's
  statement, ·31, ·32, ·52, ·53 and ·54 they have none. Each was read on its zoom.
- "Similarly" before a proof row, and the substitution marks (4)(P̆/P), [(5)(P̆/P)] and
  (3)(P̆,β,α / P,α,β), are written as `\frac` in the row, as the page sets them.
- References in the prose: *215·16, ·52 and ·54 are `xref`s to this entry. "Section C" is an
  `xref` to `part5-section-c`, and *231 and *233 are `xref`s to `star-231` and `star-233`.
  The "(*215·161)" set inside the summary's display cannot be a link.
- XREF comments after the displays: the in-book targets are star-121, star-170, star-201,
  star-202, star-205, star-206, star-207 and star-211. *4, *10, *11, *22, *33, *37, *40, *50,
  *53, *84, *90 and *91 are marked "Volume I, not in this book".
- ∼ε is `\mathrel{{\sim}\in}`, and "∃ !" is `\exists !\,` (as in star-207). "E !" is
  `\mathrm{E}\,!\,`.

## Renumbered divisions

None.

## Conventions to add

- The cap with a double inverted comma under it (∩„, from *40·7) as `\ddcap`
  (`\mathbin{\underset{,,}{\cap}}`), beside the existing `\ddcup`.
- ῐ (iota with a breve) as `\breve{\iota}`.
- "Cl excl" as `\mathrm{Cl\,excl}`, on the model of star-208's `\mathrm{Cl\,ex}`.
- ∼ε as `\mathrel{{\sim}\in}`: other entries may write `{\sim}\in`, and the book should fix one form.
