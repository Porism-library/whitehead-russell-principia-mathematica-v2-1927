# Notes: *110. The arithmetical sum of two classes and of two cardinals (star-110)

Printed pages 72–83, PDF 108–119.

## What was done

- Pass 1: read the OCR (`./scan pagetext 108 120`) and the page images. Checked where the entry
  begins and ends: PDF 108 begins with the heading; PDF 119 ends with *110·72, and *111 begins on
  PDF 120. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/star-110.ptx` in the form of star-100–105. Each proposition is a
  display with its bold printed number and `xml:id="star-110-NNN"`. `Dem.` is an `em` followed by
  an `md` of several lines, with bracketed justifications in the left column and proof steps as
  `\tag{n}`. Each display that cites propositions outside this entry is followed by an XREF comment.
  The summary is a `paragraphs` titled "Summary of *110". I read every page in five 286-dpi strips,
  and checked doubtful places at 500–600 dpi. The prose comes from the OCR, corrected against the
  zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page against the scan (a Dem counts as one display). PDF 108: 5; 109: 9;
  110: 12; 111: 11; 112: 13; 113: 9; 114: 12; 115: 12; 116: 15; 117: 7 (including the unlabelled
  deduction of *110·61 from *110·6); 118: 11 (including the two displays in the prose after
  *110·631); 119: 8. The file has the same counts.
- No macros were added to `main.ptx`, and there are no figures.

## References

- References to propositions of this entry in the prose are `xref`s with `text="custom"`. A run
  such as "*110·11·12" is two adjacent xrefs ("*110·11" and "·12"), and a range such as
  "*110·2—·252" is two xrefs joined by an `mdash`.
- "*120" (PDF 117, 118) → `xref` to `star-120`. "the prefatory statement" → `xref` to
  `prefatory-statement`. "convention II T" / "II T" (PDF 108, 109) → `xref` to
  `prefatory-statement-conv-iit`, written "IIT" as the prefatory statement writes it. The page sets
  a thin space ("II T").
- References into other entries (*102·74, *113·04·05, *113·66, *116·03·04, *117·02·03, *117·3,
  *120·32·41·424, *120·123·472) are printed words plus an XREF comment.
- References inside displays cannot be links. Their XREF comments give ids for *100–*104, say
  "not yet transcribed" for *106, and "Volume I" for the rest.

## Renumbered divisions

None.

## Conventions to add (choices this entry made)

- **Arrow of *55**: binary `(\iota\descf x) \downarrow (\Lambda \cap \beta)`; prefix
  `{\downarrow}\,(\Lambda \cap \beta)\pldescf\iota\pldescf\alpha`; postfix
  `(\Lambda \cap \alpha) {\downarrow} \pldescf\iota\pldescf\beta`. These follow star-100's
  `{\downarrow}\, x` and `x {\downarrow}`.
- **N¹c, N₀₀c** (*110·35, ·351): `\mathrm{N}^1\mathrm{c}`, `\mathrm{N}_{00}\mathrm{c}`.
- **μ₍₀₀₎** (*110·252): `\mu_{(00)}`.
- **Λ with a class suffix** (*110·71 Dem): `\Lambda_{\gamma}`, `\Lambda_{\beta}`.
- **Cnv** (*110·5): `\mathrm{Cnv}\pldescf(\alpha + \beta)`.
- **ϖ** (*110·56): `\varpi`, as in the prefatory statement.
- **"Proof as in *110·251"** inside the brackets of *110·252: `[\text{Proof as in } {\ast}110{\cdot}251]`.

## Kept as printed (confirmed on zooms)

- PDF 111, *110·2: "ν = N₀c‘α" where *110·02 and the Dem of *110·202 have N₀c‘β. Confirmed at
  600 dpi. Kept, with a comment.
- PDF 113, *110·252: "μ₍₀₀₎ +c ν₍₀₀₎ = μ +c ν", with suffix (00) on both. Confirmed at 600 dpi.
  (One might expect a suffix such as (1) or ⁽²⁾, but the page prints (00).)
- PDF 115, *110·5 Dem: "Cnv“(α+β) = Λ ∩ β ↓ “ι“α ∪ ↓ Λ ∩ α“ι“β", with no brackets round Λ ∩ β or
  Λ ∩ α (*110·01 has brackets). Confirmed at 500 dpi.
- PDF 109, summary: no full stop after "kindred matters" before "The chief of these are".
  Confirmed at 375 dpi.
- PDF 119, *110·71 Dem: "↓ Λ_γ“ι“β ∪ Λ_β ↓“ι“γ", subscripted Λ in place of (Λ ∩ γ), (Λ ∩ β).
  Confirmed on a zoom.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 115, *110·42: the number is printed "110·42." without the asterisk. It is written
  "*110·42" like every other number, with a comment. A reviewer may prefer it as printed.
- PDF 117, *110·6 Dem, line 5: an ink blot covers the first digit of the reference "[*73·47]".
  The 3·47 is clear and the blot has the shape of a 7, so it is read *73·47, with a comment.
  This reference number is the one place a reviewer may want to look at (it does not change the
  proposition).
- The point is not visible in "*110 11·12" (PDF 110, prose), "*110 201" (PDF 111), "*110 3" in the
  Dem of *110·54 (PDF 116), and "*110 61" (PDF 117). The second point of "[*110·23·3]" (PDF 114) is
  faint. All are written with the point.
- PDF 113, *110·25 Dem, line (1): the η subscript of the first "sm_η" is broken (it looks like a
  short u). Read as η, as in the statement.
- PDF 111, *110·17: a small mark after "⊃ ." before ∃!. Taken as part of the point.
- PDF 112, *110·22 Dem, line 1: a speck beside the point before "*110·211". Read as a single point.
- Stray specks, not transcribed: PDF 110 (right margin of the *110·151 Dem); PDF 113 (before tag
  (2) in the *110·251 Dem); PDF 117 (after "should"); PDF 118 (after "Prop" in the *110·63 Dem, and
  in "at first sight").

## For the reviewer to check

- The `\qquad` indents only roughly imitate the horizontal layout of the proof lines.
- In the summary (PDF 108–109), the restated propositions are displays without ids. The ids
  belong to the formal statements after the rule (PDF 109 on).
- The heading is printed in capitals. The title is in ordinary case, as in the other entries.
- Running heads, page numbers, the signature mark "R & W II" with "6" (PDF 117) and "6—2" (PDF 119)
  are omitted.
