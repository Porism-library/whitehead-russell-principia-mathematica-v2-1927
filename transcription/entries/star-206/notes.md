# Notes: *206. Sequent points (star-206)

## What was done
- I read the skill, `scans.md`, `pitfalls.md` and `transcription/conventions.md`, and copied the
  layout of the finished *186 (star-186): the summary is a titled `paragraphs`; each proposition
  is a display that starts with the bold printed number and has an `xml:id` star-206-NNN; proof
  steps are `\tag{n}`; a reference inside mathematics is followed by an `<!-- XREF: ... -->`
  comment after the display.
- Pass 1: the manifest is in `manifest.md`.
- Pass 2: every page was read from zooms at about 280 dpi, and at 500–600 dpi wherever a glyph
  was in doubt. The prose came from the OCR, checked against the image line by line. There are
  page comments for pages 559–574 (PDF 595–610).
- Pass 3: `./scan validate` reports the book clean, and every reference has its target.
- No macros were added to `main.ptx`. There are no figures and no footnotes.
- References in the prose to propositions of this entry are `xref`s with `text="custom"`. A
  compound reference such as "*206·211·28" or "*206·3—·38" is one `xref` per number, with the
  printed dash between them.
- Whole-entry references ("cf. *207", "*214", "*215") are `xref`s to the chapter ids.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 607, proof of *206·531, lines (1), (2) and (3): "seq_P‘p‘P“(α ∩ C‘P)" has the arrow over P
  pointing **left** (600 dpi). The statement and line (6) have it pointing right.
- PDF 609, proof of *206·71, the line before (4): both "p‘P“β" and "p‘P“(β − ι‘y)" have the arrow
  pointing **right** (600 dpi). The *206·134 cited in the next line has a left arrow
  (−p‘P←“…), and so does *206·7.
- PDF 606, proof of *206·47: the first reference is printed "*206·134" (600 dpi). The step
  (α ∩ C‘P ⊂ P→‘seq_P‘α) is the statement of *206·211, so the reference may be a slip. Kept as
  printed, without a comment in the file beyond saying it was checked.

## Faint or broken marks (kept at the sensible reading, with a comment)
- Faint points in numbers: "*206 5" (summary, PDF 597), "*37 462" (PDF 599), "*10 51"
  (PDF 603), "*205 17·3" (PDF 604), "*206 51" (PDF 606), "*200 54" (PDF 608). All are read with
  the point.
- PDF 609: the 0 of "*206·13" in the last line of *206·61's proof is damaged.
- PDF 608: "Dem" after *206·551 is printed without its point. I supplied the point, with a
  comment.
- PDF 608: in line (2) of *206·551's proof there is a speck beside "⊃". I read it as "⊃ .".
- Several specks (over letters, in margins, beside numbers) are noted in comments where they
  fall: PDF 595, 597, 599, 600, 601, 603, 605, 606, 607, 608, 609.

## Judgments for the reviewer
- **Arrowed and plain seq, min, max, prec.** The page tells two forms apart, and I followed it
  in every place. seq_P with an arrow over "seq" (the class of sequents) is
  `\overrightarrow{\mathrm{seq}}_P`. seq_P with no arrow (the relation, as in "x seq_P α", or the
  description in "E ! seq_P‘α", "P→‘seq_P‘α") is `\mathrm{seq}_P`. min, max and prec are handled
  the same way. Where a relation stands between terms ("x seq_P α", "x min_P …") it is
  `\mathrel{\mathrm{seq}_P}`.
- **Converse domain.** The sign in "seq_P‘α ⊂ ꓷ‘P" (*206·181, PDF 600) and in "ꓷ‘min_P",
  "ꓷ‘max_P", "ꓷ‘seq_P", "ꓷ‘prec_P" (*206·55–·57, PDF 608) is the reversed D, `\convdom`
  (600 dpi).
- **P ∸ P²** (*206·41, ·42, ·5) is `P \mathbin{\dot{-}} P^2`. The arrow over it covers the whole
  of "P ∸ P²", as printed.
- **P₁ with an arrow** (*206·43, ·451) is `\overleftarrow{P_1}` / `\overrightarrow{P_1}`, and P₁
  with a breve is `\breve{P}_1`.
- **Triple inverted commas.** "S‴Q̆‴" in the proof of *206·6 (PDF 609, 500 dpi) is written with
  the existing macro `\tpldescf`.
- **Dotted signs.** ∃̇! P and P = Λ̇ in the proof of *206·551 (PDF 608) are `\dot{\exists}!\,`
  and `\dot{\Lambda}`.
- **Displays inside the prose.** The display "(*206·174)" on PDF 596 holds a reference to this
  entry inside its mathematics, where it cannot be a link; a comment names star-206-174.
- **Quoted proposition.** The note after *206·731 quotes "prec_P‘γ ≠ seq_P‘γ". It is written as
  `<q>` around the mathematics.
- Display counts per page were checked against the page images as each page was written.

## Renumbered divisions
None.

## Conventions to add
- The class of sequents (arrow over "seq") is `\overrightarrow{\mathrm{seq}}_P`, and the plain
  seq_P is `\mathrm{seq}_P`. The same pattern holds for min_P, max_P and prec_P (*205–*207). A
  relation of this kind between terms is `\mathrel{\mathrm{seq}_P}`.
- The relations P→, P←, B→ with arrows are `\overrightarrow{P}`, `\overleftarrow{P}`,
  `\overrightarrow{B}`. The arrow is extended over a compound where the page extends it
  (`\overleftarrow{P \mathbin{\dot{-}} P^2}`).
- The dotted minus (P ∸ P²) is `\mathbin{\dot{-}}`.
