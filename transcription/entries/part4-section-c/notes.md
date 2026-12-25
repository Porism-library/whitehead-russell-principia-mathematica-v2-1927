# Notes: Section C, The principle of first differences, and the multiplication and exponentiation of relations (part4-section-c)

Printed pages 391–398, PDF 427–434. Output: `source/entries/part4-section-c.ptx`.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, and the
  notes of star-170 to star-176 for the notation already in use for P_cl, Π‘P, Prod, exp, P^Q.
- Pass 1: read every page image with the OCR; manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the images; every formula read from
  300–600 dpi zooms (900 dpi for the Σ on PDF 433). Page comments for pages 391–398.
  The whole entry is one `paragraphs` "Summary of Section C" (the page's italic run-in heading),
  as the star entries set their summaries.
- Figure on PDF 429 cropped (`./scan crop 429 189 350 135 82 1` → `assets/part4-section-c-figure-1.{pdf,svg}`),
  checked for its edges; placed after the paragraph it stands beside, with an empty caption
  (as star-176 and others), and a description.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added to `main.ptx`.

## Display count (page against file)

- PDF 427: 1 (definition of P_cl).
- PDF 428: 9 printed displays; 10 `md` in the file, because the pair joined by "and" in the left margin
  is set as two displays with the word "and" between them.
- PDF 429: 2. PDF 430: 3. PDF 431: 3. PDF 432: 3 (generalizations) + 3 (formal laws, the second of
  two lines). PDF 433: 1 + 1 (two lines) + 1 + 1 (two lines) + 1 + 1 (five lines). PDF 434: none.

## References

- *212, *171, *177, *204 (whole entries) are `xref`s to the chapter ids; *116·72 is an `xref` to `star-116-72`.
- *263 (twice: PDF 430, 433) is Volume III, not in this book: printed words with an XREF comment.

## Looks wrong in the original (kept as printed, checked on zooms)

- PDF 430: "(cf *263)" — no full stop after "cf" (500 dpi); elsewhere the entry prints "cf.".
- PDF 432, second generalized relation: printed "MN [M̂, N̂ ∈ Rl‘(C‘P ↑ C‘Q) :. …]", with the
  circumflexes over the M, N inside the bracket instead of over the MN before it (compare the
  display above and below, "M̂N̂ {…}", "M̂N̂ […]"). Kept, with a comment.
- PDF 428: "(z ↓ z)_cl" for the start of the construction is as printed (it is what the text means:
  the relation P_cl of the one-term series), noted only.

## Faint or broken marks (sensible reading, comment in the file)

- PDF 429: "themselves" — the m is damaged, with a speck over it (OCR "thetnselves").
- PDF 430: "if" before the display — the i is printed without its dot.
- Not transcribed, no comment: a speck after "required of" (PDF 430); broken letters read by the OCR as
  "carliest", "Thìs" (PDF 431).

## Judgments for the reviewer

- PDF 429 vs PDF 431–433: two limiting signs. "P_lc ⥏ σ" (PDF 429) has barbs at the top and at the
  foot: the field-limiting sign `\fieldlim`. "B ↾ C‘P" (431), "I ↾ C‘P" (432), "S ↾ …", "S_ε ↾ …",
  "(S ∥ T̆) ↾ …" (433) have one barb, at the top: `\upharpoonright`. Compared on 600-dpi zooms.
- Dotted vs plain signs (600 dpi): the cups in "x↓y ∪̇ x↓z ∪̇ y↓z" (428) and in "P ∪̇ I" (432, three times)
  are dotted; the cups between classes (ι‘x ∪ ι‘y, α ∪ γ, (ι‘x ∪)) are plain. "P_cl ∩̇ P̆_cl = Λ̇" (427) dotted.
  The ∩ in "(1 → Cls) ∩ Rl‘(…)" (432) shows no dot: plain. "P²_cl ⋐ P_cl" (427) and "P ⋐ J" (432, 433)
  are the dotted inclusion; "β ⊂ α" (427) is plain.
- The ∃ before a class (427: ∃! α − β − …) has no dot; the one in "∃̇! Q" (433) has a dot (`\dot{\exists}`),
  following star-176.
- "s;C;(P_cl × Q_cl)" (428): the s shows no dot at 600 dpi, written plain `s`; "ṡ;(P exp Q)" (431)
  has a clear dot, `\dot{s}`.
- "C‘Σ‘Q" (433, second correlator law): what looks like a dot over Σ at low resolution is the inverted
  comma of "C‘"; read at 900 dpi as a plain Σ.
- The sum sign in "(x ←+ P)_cl = … ⇞ P_cl", "P ⇞ Q", "P^{Q⇞R}" (up-arrow crossed by a bar) is `\relsum`,
  as star-161 and star-172 write it (star-173 wrote `\sumrelup` for what may be the same sign).
- "ε-selection" and "ε_Δ‘κ" (430) are written `\epsilon`, `\epsilon_{\Delta}`, as star-172; S_ε (433)
  `S_{\epsilon}`, as star-171 and star-176. The conventions' `\in` is kept for membership proper.
- "x ∼ε C‘P" (428, not a member) is `x \mathrel{\sim\in} C\descf P`.
- "P exp Q" uses `\exp`, as star-176; "Rel² excl" in prose is set as mathematics, as star-172.
- "i.e." inside the first display of PDF 428 is `\textit{i.e.}`.
- "relation-arithmetic" broken at a line end on PDF 433 keeps its hyphen (the entry prints it hyphenated
  mid-line on PDF 427). Joined at line ends: "requires" (430), "representative", "M-representative"
  (431), "relations" (432).
- The footnote on PDF 427: the two article titles are in printed quotes (`<q>`, comma inside as printed);
  the journal names (Berichte …, Math. Annalen) are `<pubtitle>`.
- Displays break lines where the page breaks them; the indents (`\qquad`) only approximate the layout.

## Renumbered divisions

None.

## Conventions to add

- Two limiting signs: the field-limiting sign with barbs at top and foot is `\fieldlim` (already in the
  conventions); the converse-domain limiting sign with one barb at the top is `\upharpoonright`.
- Not-a-member "∼ε" is `\mathrel{\sim\in}`.
- The sum of two relations (*160, up-arrow crossed by a bar): `\relsum` (star-173 used `\sumrelup`; one form
  should be fixed for the book).

## Not done

HTML/PDF builds (left to the worker and reviewer, as instructed).
