# Notes: *160. The sum of two relations (star-160)

PDF 377–382, printed pp. 341–346.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-160.ptx`. The prose is from the OCR, checked against the page
  images. All the mathematics is from zooms (278–600 dpi). The style follows the transcribed
  entries of this book (star-120, star-125): each proposition is a display that begins with its bold
  printed number and has an id `star-160-NNN`. Each "Dem." is an `md` with `mrow`s, the bracketed
  references in the left column and hand `\tag{n}` for the steps. References in prose to this
  entry's propositions are `xref`s with `text="custom"`. References inside the mathematics
  cannot be links, so each display that cites another entry is followed by an XREF comment.
- Page comments for pp. 341–346 (PDF 377–382).
- Display count checked page by page against the scan (summary: 11 printed formula lines grouped
  into 8 `md`s; PDF 377 propositions 4; PDF 378 13 propositions + 4 Dem.; PDF 379 9 + 3;
  PDF 380 7 + 6; PDF 381 5 + 4; PDF 382 1 + 1).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Macros added to main.ptx (Conventions to add)

- `\relsum` = `\mathbin{\text{⤉}}`. This is the sign of the sum of two relations (*160·01): a plus
  whose upright stroke ends in an arrow-head. U+2909 (UPWARDS ARROW WITH HORIZONTAL STROKE) is the
  closest character. The following entries (*161–*166, *180 ...) use the same sign and should
  reuse this macro.
- `\ddrelsum` = `\mathbin{\underset{,,}{\text{⤉}}}`: the same sign with a double comma beneath it,
  as in λ ⤉,, R (*160·41, ·412). It follows the pattern of `\ddown` and `\ddcup`.
- **Render risk for the reviewer:** the `latex-image-preamble` of main.ptx, which I may not change,
  maps only ꓷ, ♀, ℵ, ₀ and ⥏. Whether ⤉ prints in the PDF build depends on the font. If it is
  missing, a `\newunicodechar{⤉}{...}` line (built, say, from `\uparrow` and `-` with `\ooalign`)
  would be needed there.

Other choices that conventions.md does not make yet:
- `S;P` (*150) is written `S{;}P`.
- Dotted ∪, ∩, ⊂ for relations are `\mathbin{\dot{\cup}}`, `\mathbin{\dot{\cap}}` and
  `\mathrel{\dot{\subset}}`, as other entries write them. In each place I compared the dotted and
  undotted signs on zooms (for example PDF 378, *160·3 Dem.: (P⤉Q) ∪̇ R ∪̇ (C‘P ∪ C‘Q)↑C‘R).
- Restriction signs: ↾ (S↾C‘P′, *160·45 ff.) is `\upharpoonright`. The sign of *160·5 and ·52
  (upright stroke with a barb at the top and at the foot; the proofs cite *36) is `\fieldlim`.
- `smor` with a bar over it is `\mathrel{\overline{\mathrm{smor}}}`, and plain smor is
  `\mathrel{\mathrm{smor}}`.

## Renumbered divisions

None.

## References

- "the introduction to this section" (PDF 377): an `xref` to `part4-section-b` with the words
  "this section" as its text.
- "(cf. *201·4)" (PDF 382) and "(*213·561)" (PDF 382): XREF comments to star-201 and star-213.
- Citations of *150·1, ·22, ·32 and *151·11, ·11·131, ·12, ·22: XREF comments after the displays.
  Citations of Volume I numbers (*10–*93) are marked as not in this book.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 379, *160·41 Dem., the line after (1): "⊢ . (1) . ⊃ ⊢ :: Hp . ⊃ :. x(ṡ‘⤉R“λ) . ≡ : ..."
  has no y after the bracket.
- PDF 382, *160·52 Dem., second line: "(P⤉Q)⌊(−C‘P) = (P⤉R)⌊C‘R ." The first term is printed
  with Q, where R would be expected. (It is still true under the hypothesis P⤉Q = P⤉R.)

## Faint or broken marks (sensible reading kept, commented in the source)

- PDF 378, *160·14 Dem. (2): a speck after the first P of "C‘(C‘P ↑ C‘Q)" is not taken as a prime.
- PDF 379, *160·4 Dem., last line: "[*160 1]", point worn away; read as *160·1.
- PDF 381, *160·5 Dem. (1): "[*36·29 33]", second point worn away; read as *36·29·33.
- PDF 380, *160·42: the relative-product bar is broken in the statement, after (P⤉Q), and in the
  Dem., after Q; read as |.
- PDF 377, summary *160·48: a speck under the first ⤉ of the second line is not transcribed.
- PDF 381, *160·46 Dem.: a stray speck before "=" on the [*150·32] line is ignored.

## Judgments for the reviewer

- In the summary (PDF 377), the consecutive formula lines *160·14, ·21, ·22, ·31 are set as one `md`
  with four `mrow`s, and *160·5, ·52 as one `md` with two. The summary displays have no ids,
  because they repeat propositions stated later.
- *160·41, ·411, ·412 (PDF 379): ṡ‘⤉R“λ and P⤉“λ use the sum sign as a prefix or suffix (⤉R, P⤉).
  They are written `{\relsum}R` and `P{\relsum}` so that the sign is an ordinary symbol there.
  In *160·412 the second s of ṡ‘s‘λ (in the statement and in the last line of the Dem.) is
  undotted, while in the third line it is ṡ‘ṡ“λ, dotted with a double inverted comma; all as
  printed, read at 450–600 dpi.
- Existence signs: dotted Ǝ̇ ! before relations (*160·12, ·13, ·15, ·151, ·16, ·161), plain
  Ǝ ! before classes λ, μ, and (ƎP), all from zooms.
- Two-line propositions are aligned with `\qquad\qquad` on the continuation line, and in the
  Dem. lines `=` signs are placed with `\qquad` runs. These are approximations of the printed
  alignment.

## Macros, settled when main was merged in

`\relsum` is the definition already in main.ptx (from *161), a plus with an arrow-head built from TeX pieces, instead of the character ⤉, so the font question above no longer arises. `\ddrelsum` puts ,, beneath that same `\relsum`. It is the only new macro. The names in the notes above and in the manifest are the ones first used.
