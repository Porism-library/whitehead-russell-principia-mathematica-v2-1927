# Notes: *211. On sections and segments (star-211)

Printed pages 603–627, PDF 639–663. File: `source/entries/star-211.ptx`. No new macros, no
figures. `./scan validate`: clean, and every reference has its target.

## What was done

- Pass 1: I read every page's OCR (`./scan pagetext`, `./scan lines`) and looked at each page
  in strips of 2× zooms, with 600-dpi zooms where a sign was in doubt. The manifest is in
  `manifest.md`.
- Pass 2: I transcribed page by page, following the structure of the finished entries of
  Part V (star-204, star-208):
  - the summary is a titled `paragraphs`;
  - each proposition is an `md` whose first words are the bold printed number, with an
    `xml:id`;
  - each "Dem." is a paragraph of `mrow`s, with the bracketed hint column before the `&amp;`;
  - proof steps are `\tag{n}`.

  Every printed page begins with a page comment. References to propositions inside this
  entry are `xref`s with `text="custom"`. References inside other entries are printed words
  followed by an `<!-- XREF -->` comment, one comment per display. References to whole entries
  (*210, *213) are `xref`s to the chapter ids.
- Pass 3: `./scan validate` is clean.

## Displays per page

I counted each page's displays against the scan as I wrote it. The summary's display lists
on PDF 640, 641 and 642 are separate `md`s, one for each printed line or group. The three
numbered classes on PDF 640 ("(1) sect‘P, (2) D‘P_ε, (3) D‘(P_ε ∩̇ I)") are one `md` with
three `mrow`s.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 657, *211·713: "α ∈ sect‘P − D‘P" is printed with no subscript ε. A space stands where
  the ε would be (600 dpi). Step (2) of the proof has D‘P_ε.
- PDF 659, *211·73: in the statement and in the proof's last line, "{sect‘P − D‘(P̆)_ε}"
  has no breve over the P of sect‘P, though the proof's other lines have sect‘P̆. The
  statement prints D‘{(P̆)_ε ∩̇ I}, the proof's last line {D‘(P̆)_ε ∩̇ I}.
- PDF 663, *211·9, step (6): "ι‘y ∼∈ sect‘P", where the proposition concerns
  sect‘(x ↓ y).
- PDF 653, *211·54, first two proof lines: "∃ ! seq_P‘ι‘x" is printed with no arrow over
  seq, though max has one in the same line (600 dpi).
- PDF 642 and 662, *211·82 (summary and proposition): the breve of B‘P̆ in the last line is
  printed displaced to the left, over the sign +→. I transcribed it over the P.

## Judgments for the reviewer

- **PDF 649, the last hint of *211·35's proof**: its third digit is broken, an open-topped
  6 or a 3 (600 dpi). I read it as [*206·44]: the step turns "∼E ! seq_P‘ι‘x" into
  "∼E ! P̆_1‘x", which belongs to sequents (*206). Please check it against *206 once that
  entry is done.
- **PDF 644, *211·181**: a dot stands over the cap in "sect‘P ∩ 1", a little to the right.
  A dotted cap has no meaning between two classes, and *211·18 and *211·182 print the plain
  cap. I read it as a speck. It changes the sign if it is a real dot, so I list it here.
- **PDF 642, 646, 662, the sign in "Q ∈ D‘P⥏" (*211·82, ·282, ·812)**: the glyph is the
  field-limiting sign with nothing after it. It is identical (600 dpi) to the sign in
  "P⥏α" in *211·132 on the same page. Written `\mathrm{D}\descf P \fieldlim`.
- **PDF 663, *211·9**: the raised point of the number is not visible ("*211 9"). The text
  on PDF 661 cites *211·9, so I read it so.
- **PDF 643, *211·17**: the 7 of the number is damaged. The summary cites *211·17.
- **Substitution signs**: Principia's fractions, "*211·71 P̆/P" and the two-part
  "[*211·721 (P̆, C‘P − α)/(P, α)]", are written with `\dfrac`. This is on PDF 657, 658,
  660 and 661.
- **"Hence" on PDF 654**: printed at the left of the display line. I set it as a word of
  the paragraph before the display.

## Faint marks kept at their sensible reading

Each one has a comment in the file, at its place. Specks next to numbers, dots, colons and
in margins:

- PDF 639, 640, 641, 642, 643, 645;
- PDF 647, 649, 651, 652, 653, 654, 655, 656;
- PDF 657, 658, 659, 660, 661, 662, 663.

Damaged square brackets on *211·32 (PDF 648). A comma instead of a dot after "*211·24" in
the proof of *211·713 (PDF 657). A dot followed by a raised speck in *211·282 (PDF 646).
None of these changes the mathematics.

## Conventions to add

None of these is in conventions.md. Most follow star-204 and star-208.

- P with subscript epsilon (P_ε, the relation of P“β to β, *37) is `P_\epsilon`. Its
  converse is `\breve{P}_\epsilon`; for (P̆)_ε and (P_*)_ε the brackets are kept.
- The ancestral P_* is `P_{\ast}`, with an arrow `\overrightarrow{P}_{\ast}`. P_po and P_lc
  are `P_{\mathrm{po}}` and `P_{\mathrm{lc}}`.
- The dotted signs between relations are:
  - P_ε ∩̇ I: `\mathbin{\dot{\cap}}`;
  - x ↓ y ∪̇ y ↓ z: `\mathbin{\dot{\cup}}`;
  - P ∸ P²: `\mathbin{\dot{-}}`;
  - P ⊂̇ J: `\mathrel{\dot{\subset}}`;
  - the dotted ∃ ! P: `\dot{\exists}`.
- "∼ε" (not a member) is `\mathrel{\sim\in}`.
- tl_P and lt_P (*207) are `\mathrm{tl}_P` and `\mathrm{lt}_P`. limax_P and limin_P are
  `\mathrm{limax}_P` and `\mathrm{limin}_P`, with `\overrightarrow` where the page prints
  an arrow.
- An arrow over a whole relation, the converse arrow over P ∸ P² in *211·54, is
  `\overleftarrow{P \mathbin{\dot{-}} P^2}`.
- Principia's substitution fractions in hints are `\dfrac{\breve{P}}{P}`.

## Renumbered divisions

None.

## References to other entries

All have XREF comments, in the form `<!-- XREF: star-2NN, *2NN·NN -->`. They point to:

- star-160, 161, 200, 201, 202, 204, 205, 206, 207, 210, 213, 232, 234;
- Volume I numbers (*10 to *93), marked "Volume I, not in this book".

The prose references to *210·251, *210·252 (PDF 654), *213·4 (PDF 661), *232·352 and
*234·242 (PDF 661) are printed words with XREF comments.
