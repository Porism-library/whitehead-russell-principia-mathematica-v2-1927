# Notes: *180. The sum of two relation-numbers (star-180)

PDF pages 498–502 (printed 462–466). The entry fills these pages exactly: it begins at its heading at
the top of PDF 498 and ends at the foot of PDF 502; *181 begins on PDF 503.

## What was done

- Pass 1: read the five page images with the OCR beside them; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page; every formula read from 300-dpi zooms of each
  band of each page, with 600–1200 dpi zooms where a sign or a point was in doubt (plain vs dotted
  plus, the converse-domain sign, the relation-inclusion and field-limit signs, dropped points in
  references). Markup follows the finished entries star-110 and star-166 (hand-numbered proposition
  displays with `xml:id` star-180-NNN, `\tag{n}` for proof steps, justifications in the first column
  of an aligned `mrow`, XREF comments after displays citing other entries).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page against the file: PDF 498: 11; 499: 18; 500: 11; 501: 18; 502: 8.
  All agree.

## Judgments for the reviewer

- **Plus signs (PDF 498–502).** Three different signs, read on zooms each time: plain `+` in P + Q,
  R + S, (P + Q) + R, P + Q + R (*180·01, ·13, ·15, ·53, ·531, ·54, …) and in C‘P + C‘Q (class sum,
  *180·111); the dotted plus (`\dotplus`) in every sum of relation-numbers μ ∔ ν, Nr‘P ∔ Nr‘Q,
  0_r ∔ μ (checked at 900 dpi on *180·561 and the "Observe that" line, PDF 501); the *160 sum with
  an arrow (`\relsum`) in the definition *180·01 and in R ⇞ S, P ⇞ Q, P′ ⇞ Q′.
- **Raised semicolon (PDF 498–501).** In ↓(Λ ∩ C‘Q);ι;P and T;P the semicolon is set high, with a
  turned comma; transcribed with the book's `\rsemi`, as the earlier entries do for the same sign.
- **Converse-domain sign (PDF 500, line (3) of the proof of *180·151).** Read at 800 dpi as the
  reversed D: `\convdom`.
- ***180·212 (PDF 500).** "R ⊂ Z" with a dot inside the ⊂ is `\mathrel{\dot{\subset}}` (relation
  inclusion, as in the book's other entries); "Z ⥏ (−C‘R)" is the field-limiting sign `\fieldlim`
  (upright stroke with barbs at top and foot, zoomed at 900 dpi).
- **"II T of the Prefatory Statement" (PDF 499).** Linked to `prefatory-statement-conv-iit` with the
  printed text "II T" (with the space the page prints; star-110 wrote "IIT").
- **"*180·03·031" in prose (PDF 499)** links to *180·03.

## Faint or broken marks (kept at their sensible reading, with a comment in the file)

- PDF 499, *180·11: reference printed "[*180 101 . *110·11]", without the point; read *180·101.
- PDF 500, *180·152: reference printed "[*180 151·11·12]" without the first point and with a speck
  over the "1" of "12"; read *180·151·11·12.
- Specks not transcribed: after "N₀R" at the end of *180·4 in the summary (PDF 498); over the "r" of
  the third N₀r in *180·24 (PDF 501); over "the" in "upon the peculiar" (PDF 501).

## What looks wrong in the original

Nothing beyond the two dropped points above.

## Unreadable

Nothing.

## References

- In prose: *110 → `star-110`; *154·9 → `star-154-9`; *181 → `star-181`; Prefatory Statement and
  its convention II T → `prefatory-statement`, `prefatory-statement-conv-iit`.
- Inside mathematics (cannot be links): XREF comments after each display, for *150 and *160 (entries
  not yet transcribed), *151, *152, *155, *110 (transcribed), and *13, *72 (Volume I, not in this book).

## Renumbered divisions

None.

## Conventions to add

- The dotted plus of relation-number addition (μ ∔ ν, *180 onward) is `\dotplus`, distinct from the
  plain + of P + Q (relation sum of *180·01) and from `\relsum` (*160). (star-153 already uses
  `\dotplus`.)
- The raised semicolon of ↓(Λ ∩ C‘Q);ι;P (the relational analogue of “ι“ in *110·01) is `\rsemi`.

## Macros

None added.
