# Notes: *230. On convergents (star-230)

Printed pages 692–698, PDF 728–734. The entry runs from its heading at the top of PDF 728 to the end of
PDF 734 (the rest of 734 is blank; *231 begins on PDF 735).

## What was done

- Pass 1: read the OCR (`./scan pagetext 727 734`) and each page image; manifest in `manifest.md`.
- Pass 2: the summary prose comes from the OCR, checked against zooms. Every formula was read from 300-dpi zooms
  (files in `zoom/`). The layout follows the transcribed star-207: each proposition is a `md` with the bold
  printed number and an `xml:id`, and each proof is an "*Dem.*" paragraph with a multi-line `md`. The
  marginal references ([*37·2]) come before the `&amp;`, and proof steps take `\tag{n}`.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count per page (scan / file): 728: 5/5; 729: 16/16; 730: 19/19; 731: 15/15; 732: 11/11;
  733: 8/8; 734: 4/4.

## Signs (for a reviewer to check against the scan)

- The class R Q̄_cn α (with a bar over Q, PDF 728 onward) is `R\overline{Q}_{\mathrm{cn}}\alpha`. The relation
  R Q_cn α (no bar) is `R \mathrel{Q_{\mathrm{cn}}} \alpha`. I read the bar on each occurrence from the zooms.
  Same for cng (PDF 728).
- The arrow over Q_* is printed over the letter, with the asterisk mostly outside it:
  `\overleftarrow{Q}_{\ast}`. In *230·16 (4) and (5) (PDF 730), the arrow spans all of "Q_* ↾ Ɑ‘R", so I
  wrote `\overleftarrow{Q_{\ast} \upharpoonright \convdom\descf R}`.
- The sign in "R ↾ C‘Q", "R ↾ Q*‘z" (one barb at the top) is `\upharpoonright`, as in the other entries.
- The dotted Λ in *230·142 and ·152 (PDF 730) applies to R and Q only. α = Λ in ·152 is plain.
- The dotted ∃ (`\dot{\exists}`) appears in *230·151 (R and Q), *230·253 (∃̇!(R↾C‘Q)) and *230·513/·514 (∃̇!Q).
- *230·311 (PDF 731): Q_cn‘‘κ ⊂ Q_cn with a right arrow, then ‘s‘κ: `\overrightarrow{Q}_{\mathrm{cn}}\descf s\descf\kappa`.
- *230·52, *230·54 (PDF 733–734): Q_cn with a left arrow: `\overleftarrow{Q}_{\mathrm{cn}}\descf R`.

## Looks wrong in the original (kept as printed)

- *230·14, Dem., first line (PDF 729): "⊢ . *230·1 . ⊃ ⊢ : Hp . ⊃ . y ∈ C‘Q ∩ Ɑ‘R . R→‘y ⊂ α ." The page
  prints R with a right arrow, where *230·1 gives R‘‘Q*‘y ⊂ α. The zoom confirms what the page prints.
  There is a comment in the file.
- *230·512, Dem. (PDF 733): line (1) carries on with "⊃ ." after a line that ends "α ."; the dots are
  transcribed as printed.

## Faint marks (sensible reading kept; there is a comment in the file)

- *230·141 (PDF 730): the raised point of the number is faint.
- *230·02 (PDF 729): a speck like a comma after the full stop of the number. Left out.
- *230·12, Dem. (PDF 729): a speck over the 7 of "*37·2".
- *230·32, Dem. (PDF 731): the point of "*230·1" is faint.
- *230·42, Dem. (PDF 732): a stray mark after "Dem." and a speck before the last R of the first line.
- *230·51, Dem. (PDF 732): a speck over the final α of (1).
- *230·513, Dem. (PDF 733): a speck over the dot after "(1)".
- *230·54, Dem. (PDF 734): ":." after α, with a speck below.
- Scattered specks in the margins (PDF 728, 729, 731) are noise.

## References

- References to propositions of other entries of this volume (*201, *205, *211) and to Volume I (*4–*93)
  are inside the mathematics. Each display is followed by `<!-- XREF: ... -->` naming them; Volume I
  numbers are marked "not in this book". References to propositions of this entry inside the mathematics
  cannot be links and are left as printed.
- The summary's prose cites no numbered item, so it has no xrefs.

## Renumbered divisions

None.

## Conventions to add

- Q with a bar and the suffix cn/cng (the class of *230·01) is `\overline{Q}_{\mathrm{cn}}`. Without the bar
  the relation is `\mathrel{Q_{\mathrm{cn}}}`. The suffix is roman.
- The dotted existence sign ∃̇ (existence of a relation) is `\dot{\exists}`.
- The arrow over Q_* stands over the letter: `\overleftarrow{Q}_{\ast}`. The book has both forms so far
  (`\overleftarrow{P}_{\ast}` and `\overleftarrow{P_{\ast}}`), and a reviewer may want to fix one.

## Judgments for the reviewer

- The summary (PDF 728–729, up to the horizontal rule) is one `paragraphs` titled "Summary of *230", as in
  star-207. The six propositions it restates have no ids.
- The proof-line indentation (`\qquad` runs) only roughly follows the page.
