# Notes: *204. Elementary properties of series (star-204)

## What was done

- Read the skill's SKILL.md, scans.md and pitfalls.md, conventions.md, and the finished entries
  star-101, star-121, star-165 and star-181 for the book's markup of propositions, proofs and signs.
  I followed them throughout: a numbered display per proposition, `xml:id` star-204-NNN, the printed
  number in bold, hand `\tag`s for proof steps, and XREF comments after each display that cites
  other numbers.
- Pass 1: manifest.md.
- Pass 2: the whole entry, PDF 565–576. I took the prose from the OCR and checked it against the page
  images. Every formula was read from zooms at 300 dpi, and at 450–600 dpi where a sign was doubtful.
  Page comments mark printed pages 529–540.
- Pass 3: `./scan validate` is clean, and every reference has its target. I made no build (the job
  says so).

## Display count

I checked every page's displays against the file, including the summary's repeated propositions on
PDF 565–566 and the three displays in the prose of PDF 567 ("We have also …", "P⁶ ⊂̇ J …",
"x ↓ y ∪̇ … ∪̇ w ↓ x"). The relation "x ↓ y ∪̇ y ↓ z ∪̇ z ↓ x" on PDF 567 is printed inside the
sentence, so it is inline.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- **PDF 571, *204·48, proof lines (6) and (7).** Line (6) prints "Nr‘(z +→ R)", and line (7) prints
  "E! B‘(z +→ R)", both with the plus at the left and the arrowhead pointing right. The second half of
  (7) prints "Nr‘(z ←+ R)". With z on the left the sense wants ←+ (\pluslarr) throughout, but the
  page differs. Kept as printed, with a comment. Checked on a 487-dpi zoom.
- **PDF 572, *204·53, proof, the line after (6)** ("⊢ . *162·1 . ⊃ ⊢ :. Hp . Σ‘P ∈ Ser . Q, R ∈ C‘P .
  x ∈ C‘P . y ∈ C‘Q . Q ≠ R . ⊃ : x ≠ y :"). The sense suggests x ∈ C‘Q . y ∈ C‘R, but the page prints
  "x ∈ C‘P . y ∈ C‘Q". Checked on a 590-dpi zoom and kept as printed.
- **PDF 569, *204·45, proof line (1).** The first disjunct is printed "y ∈ α . xPy", not "x, y ∈ α . xPy".
  Kept, with no comment in the file. It may be the authors' shorthand, since y ∈ α . xPy gives x ∈ α by (2).

## Faint or stray marks (kept at the sensible reading, with a comment in the file)

- PDF 566: a speck between "term." and "Most", and another before "also". Not transcribed.
- PDF 567: a speck below "We have also". Not transcribed.
- PDF 568, *204·32 proof (1): a point is printed before the ⊃ (".⊃ :"). Kept as `\mathrel{.}\supset`,
  with a comment. A reviewer may prefer to drop it.
- PDF 569: "(*204 4—·44)", with the point after 204 not inked. Written *204·4, with a comment.
- PDF 569, *204·45 proof (1), and PDF 570, *204·48 proof (1): a dot above the line. Not transcribed.
- PDF 571: a dot in the margin before *204·481's second line, and another to the right of *204·52.
  Not transcribed.
- PDF 572, *204·53 proof (8): a dot before "(8)". In *204·54 proof (2), a short stroke above the
  point after "Hp". Neither transcribed.
- PDF 573: specks in the margin of the *204·561 proof. Not transcribed.
- PDF 575, *204·61 proof: a dot above the 4 of "[*24·311]". Not transcribed.

## Judgments for the reviewer

- **Restriction signs.** I read two signs apart on zooms. The field-limiting sign, with barbs at the
  top and the foot (P ⥏ α, P ⥏ D‘P, P ⥏ C‘Q, D‘P ⥏), is `\fieldlim`. The sign with one barb at the top,
  in "P→ ↾ C‘P" (*204·34 and the summary) and "L ↾ P→‘Q" (*204·561), is `\upharpoonright`, the
  converse-domain limitation of *35. Please check, especially *204·34 (PDF 568) and *204·561 (PDF 573).
- **"D‘P ⥏" standing alone** (*204·42, ·421, PDF 569) is written `\mathrm{D}\descf P{\fieldlim}`, so that
  the sign is not spaced as a binary operator.
- **Dotted signs.** The relational inclusion ⊂̇, cap ∩̇ (in P ∩̇ P̆) and cup ∪̇ (in x ↓ y ∪̇ …, PDF 567)
  are written `\dot{\subset}`, `\dot{\cap}`, `\dot{\cup}`. The class inclusion ⊂ and the class ∩ and ∪
  are plain. I decided each one on a zoom.
- **The arrow under P in P ↓ ;Q and P ↓ “α** (*204·55, ·551, ·59) has ".," beneath it, so it is `\rdown`
  (star-165's convention), with `\rsemi` for the semicolon.
- **"(B | Cnv)"** (*204·483) uses `\mathbin{|}` for the relative product.
- **The substitution in *204·27 proof (2)**, "[(1).Transp (w, y)/(z, w)]", is written as `\dfrac{w, y}{z, w}`
  inside large brackets.
- **XREFs.** References to *200, *201, *202, *150–*186 and *234 point to entries of this book: as
  `xref`s where the whole number is meant, otherwise as XREF comments naming the entry. *1–*99 are in
  Volume I, and *274·23 and "Sections D and E of this Part" are in Volume III. All of these are marked
  "not in this book".

## Renumbered divisions

None.

## Conventions to add

- The single-barbed restriction sign ↾ (converse domain limited, *35), as distinct from the field sign
  ⥏ (`\fieldlim`): `\upharpoonright`.
- The dotted relational cap and cup: `\dot{\cap}`, `\dot{\cup}` (P ∩̇ P̆, x ↓ y ∪̇ y ↓ z).
- P exp Q: `\exp` (as star-165 has it).

## Unreadable

Nothing.
