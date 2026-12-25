# Notes: star-118 (*118. Arithmetical substitution and uniform formal numbers)

Printed pages 187–193, PDF 223–229. File `source/entries/star-118.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it. The manifest is in `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the page. Read every formula from 300 dpi
  zooms (`zoom/`), and went to 600–1200 dpi where a mark was in doubt. The entry runs from the heading at
  the top of PDF 223 to *118·473 at the foot of PDF 229. *119 begins on PDF 230.
- The structure follows star-115 and star-110:
  - The summary is a `paragraphs` "Summary of *118" (`star-118-summary`).
  - Each proposition is a display that begins with its bold printed number and has the `xml:id`
    `star-118-NNN`.
  - Each proof is `<em>Dem.</em>` and then a display, with reference brackets in the first column and
    hand tags (1), (2), ….
  - References inside the mathematics are followed by an XREF comment after the display.
- Pass 3: `./scan validate` is clean, and every reference has its target. I counted the displays page by
  page against the scan, and they are all present. The summary lists of propositions are set as one
  display of several rows for each run, as in star-115.

## Macros added

None.

## Conventions to add

- `t₀` (PDF 226 and 227, "sm‘‘μ ∩ t₀‘μ"): written `t_0`.
- `exp` in "α exp β" (*118·4): written `\mathbin{\mathrm{exp}}`.
- Convention names IT, IIT, AT in prose: written as links to the prefatory statement's paragraphs
  (`prefatory-statement-conv-it`, `-conv-iit`, `-conv-at`), as star-110 does. Inside the mathematics,
  "(IIT)" in a reference bracket is written `(\mathrm{IIT})`.

## Looks wrong in the original (kept as printed)

- PDF 229, *118·461 Dem. line (5): the exponent is printed "ν× ϖ", a plain × with no subscript and a gap
  after it, where lines (1)–(4) and (6) have ν +_c ϖ. Checked at 1200 dpi. Kept as `\nu \times\ \varpi`.
- PDF 224: "any change of convention for symbolism. since, as stated above". The page prints a full stop
  and a lower-case "since" (checked at 900 dpi).
- PDF 229: "*118·472" is printed with no full stop after the number.
- PDF 226 and 227 (*118·22 Dem. and *118·32 Dem.): "∃ ! sm‘‘μ ∩ t₀‘μ" is printed with sm without the
  subscript ξ, and t with a subscript 0 (600 dpi). Kept. This is probably intended, as the expansion of
  sm_ξ by *103·43, but I have not changed anything.
- PDF 225, *118·11 Dem.: "R‘‘α = R‘‘α" has the same two sides, as printed.
- PDF 227, *118·25 Dem. line (1): the hypothesis is "μ, ν ∈ N₀C" (ϖ not named), as printed.

## Faint marks (sensible reading kept, comment in the file)

- The raised point is missing in these places and has been supplied:
  - PDF 225: "*118 461" and "*118 47" (summary), and "*20 18" (prose after *118·01).
  - PDF 226: "*118 201".
  - PDF 227: "*118 241·201" (*118·25 Dem.), "[*118·13 301.(IIT)]" (*118·31 Dem.) and "*118 311".
  - PDF 228: "(*65·01 03)" (*118·4).
  - PDF 229: "*118 45" (*118·46 bracket) and "*113 601" (*118·461 Dem.).
- PDF 223: there is a speck after "∃ ! μ." at the end of the first summary paragraph. Not transcribed.
- PDF 228, *118·441: the assertion sign is broken (it looks like "h" with a dot). Read as ⊢.

## For the reviewer: a mark whose reading changes the mathematics

- PDF 228, *118·351, the last subscript (after the closing brace): it is printed faint and thin. At
  1200 dpi it could be ζ as well as a worn ξ, since the inner ξ of the same formula is plainly heavier and
  has two bulges. I have written ξ, as in the summary's copy of *118·351 (PDF 225), and put a comment in
  the file. Please check it on the scan.

## Judgments for the reviewer

- PDF 223 and 225: *118·01 is printed twice, in the summary and after the rule. The `xml:id` is on the
  second copy. The summary's lists of propositions (PDF 224–225) carry no ids, and their references
  point to the propositions themselves.
- PDF 224–225: the list of multiplication propositions (*118·33–·351) runs across the page break. It is
  one display, with the page comment between its rows.
- PDF 225: "Prefatory Explanations on Types" is a link to the prefatory statement (`prefatory-statement`).
  "the prefatory statement" is linked the same way each time it appears.
- PDF 226: "Here the reference (IIT) is to the convention IIT …". The first "(IIT)" names the bracket
  notation, so it stays plain text. The second is a link to `prefatory-statement-conv-iit`.
- "Similarly" at the start of a proof line (PDF 226, 227, 229) is set in the first, reference column.
- Prose references:
  - Propositions in this entry and whole entries (*117, *119, *120) are `xref`s.
  - *110·61 and *110·56 are `xref`s to `star-110-61` and `star-110-56`.
  - *120·222 is an XREF comment to star-120.
  - *20·18, *65 and *65·01·03 are Volume I (XREF comments).

## Renumbered divisions

None.

## Unreadable

None.
