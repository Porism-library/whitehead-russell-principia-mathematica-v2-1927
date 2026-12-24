# Notes: Prefatory statement of symbolic conventions

Entry `prefatory-statement` (`preface`), printed pp. vii–xxxi = PDF 11–35.
Skill pdf-to-pretext 21ef988. Model claude-opus-5-5.

## What was done

- Pass 1: read the OCR of PDF 11–35 and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/prefatory-statement.ptx`, from
  the heading on PDF 11 to the last line of PDF 35 ("... entirely indefinite and
  irrelevant."). The prose comes from the OCR, checked against the page images. The
  mathematics was read from zooms (300–600 dpi) of every display and of every dense line.
  Running heads, page numerals and signature marks ("R &amp; W II", "b", "b 2") are left out.
  There are 25 page comments, one per printed page.
- Displays: 65 `md`, the same number as I counted on the pages (per page: viii 1, ix 1, x 1,
  xi 3, xii 2, xiv 4, xvi 4, xvii 1, xviii 1, xix 5, xx 9, xxi 2, xxiv 1, xxv 4, xxvi 4,
  xxvii 9, xxviii 6, xxix 1, xxx 3, xxxi 3; none on vii, xiii, xv, xxii, xxiii).
- One macro added to `main.ptx`: `\intcc` (see below).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure: a judgment for the reviewer

PreTeXt's `preface` admits no `section` and no `introduction`, and no `md` outside a `p`
(validation said so). The root element is fixed by the job. So:

- Each of the seven printed sections (I. *General Observations on Types* … VII. *Final
  Working Rule in Arithmetic*) is a titled `paragraphs`, with the Roman numeral kept in
  the title ("I. General Observations on Types"), since a `paragraphs` has no number of its
  own. Each has an `Original` comment and an id (listed in the manifest).
- The opening paragraph (before I.) is a plain `p`.
- The italic run-in heads inside the sections (*Principle of Arithmetical Substitution.*,
  *Principle of Identification of Types.*, *Recognition of Particular Cases.*, *Ambiguity
  of* NC., *General Arithmetical Convention.*) can't be nested `paragraphs`, so they are
  italic opening words of their paragraph, as printed, each `p` with an id. The small
  capitals run-in head RULE OF INDEFINITE NUMBERS (PDF 35) is plain words at the start of
  its paragraph (small capitals count as typography).
- The conventions IT, IIT, AT, Infin T are paragraphs ("IT. *All logical occurrences …*"),
  with ids, not theorem-like blocks: they are named rules, not theorems.

## Renumbered divisions

None renumbered. The seven printed sections I–VII are not PreTeXt divisions (see above).
They keep their printed numerals in their titles: ids `prefatory-statement-general-observations`,
`-formal-numbers`, `-classification`, `-conventions-it-iit`, `-principles`,
`-conventions-at-infin`, `-final-rule`. Nothing in the book refers to them by number.

## Conventions to add (choices this entry made where conventions.md has none)

- **Interval sign of *121** (PDF 34, R(x ⊢—⊣ y), a bar at each end): new macro
  `\intcc` = `\mathrel{\vdash\!\!\!\dashv}`. The star-121 and later entries will need it.
- **Dots as brackets**: `.` → `\mathrel{.}`, `:` → `:`, `:.` → `\mathrel{:.}` (as the
  sibling entry note-cardinal-correlators does for `.` and `:`).
- **Cardinal operations**: `+_{\mathrm{c}}`, `-_{\mathrm{c}}`, `\times_{\mathrm{c}}`.
- **Curly pi ϖ** (a variable in *116·63 etc.): `\varpi`.
- **sm with an arrow over it** (PDF 17, "the symbol Nc, which is sm⃗"): `\overrightarrow{\mathrm{sm}}`.
- **N₀c, N₀C**: `\mathrm{N}_0\mathrm{c}`, `\mathrm{N}_0\mathrm{C}`; "NC ind", "Cls induct"
  as `\mathrm{NC\ ind}`, `\mathrm{Cls\ induct}`.
- **"not a member"** (PDF 29, β ∼ε NC): `\mathrel{\sim\in}`.
- **φ ! x, ∃ ! α**: `\phi\,!\,x`, `\exists\,!\,\alpha`.
- **The old not-equal sign** (= with a vertical stroke, PDF 14, 22): `\neq` (as scans.md
  says).
- **Convention names** IT, IIT, AT, Infin T are written as roman text, "IT", "IIT", "AT",
  "Infin T". The page sets "II T" with a visible space on PDF 20, and "IIT" closed up
  elsewhere: a difference of spacing only.
- **Quoted propositions** of other entries: a display whose first line begins
  `{\ast}\mathbf{100{\cdot}35}.\quad`, preceded by `<!-- Original: *100·35 (quoted from *100) -->`
  and followed by an XREF comment (as in note-cardinal-correlators). Where the page sets
  "*100·42 (in the demonstration)." on a line of its own, that line is text and the
  formula is the display.
- **Proof-line labels** (1), (2), … are `\tag{1}` on their `mrow`s.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 12: no full stop after "some rather difficult points" before "It is".
- PDF 14: no full stop after "(*20, *21)" before "The primitive propositions".
- PDF 30: no full stop after "the equation σ = τ is arithmetical" before "These".
- PDF 25: "‘meaning.”", printed with a single opening mark and a double closing one;
  transcribed as `<q>meaning.</q>`, with a comment.
- PDF 32 against PDF 23: *100·35 is quoted with "⊢ :" on PDF 32 and "⊢ :." on PDF 23. Each
  is kept as printed.
- PDF 35: *126·01 reads "Nc ind = Nc induct − ι‘Λ", and the next sentence has "Nc ind",
  with a small c, where the rest of the entry (and *126) has "NC ind". Kept as printed.
- PDF 24, second example from *120·53: "⊢ : α^β = α^γ . β = γ +_c δ . ∃!α^β . ⊃ . α^γ =
  α^γ ×_c α^δ". The consequent α^γ = α^γ ×_c α^δ looks odd, but the text that follows (and
  the discussion on PDF 26) counts the occurrences of α^γ the same way (three, the first two
  equational). So it is as printed and as the authors meant.

## Faint or broken marks (kept at their sensible reading, each with a comment)

- PDF 22: "*106 21·211·212·213" and PDF 32: "*100 42". In both, the point after the number
  doesn't show (a space). Supplied as *106·21… and *100·42.
- PDF 35: a speck above and to the right of the Λ in *126·01. Read as Λ (the null class,
  which ι‘Λ needs), not Λ̇.
- PDF 18: a speck above the line near "μ −c ν". It is not part of the sign.
- PDF 14: the semicolon after Cl‘Indiv is faint and tilted. Read as a semicolon, like the
  one after Rl‘Indiv.
- Specks with no reading: PDF 11 (after "(3) the extensional hierarchy."), PDF 16 (after
  "permanent"), PDF 19 (after "ν +c sm“μ;"), PDF 31 (before ⊢ in the second *100·44
  display), PDF 32 (before ⊢ in line (2), and above t₀).

## Hyphenation at line ends

Joined, following the entry's own usage where it has one: elementary, proposition(s),
propositional, disjunction, convenient, consideration, investigations, successive,
subsequently, arithmetical, demonstration, necessity, determined, enunciations,
components, etc. Words the entry hyphenates mid-line keep the hyphen at a line end too:
truth-value (PDF 16, 17, 26), existence-theorems (PDF 14; elsewhere "existence theorems",
each as printed), starting-point, first-order, non-inductive. Two have no mid-line instance
in the entry and were joined, so a reviewer should check them: "noteworthy" (PDF 12,
"note-/worthy") and "thoroughgoing" (PDF 26, "thorough-/going").

## References

- Whole entries of this book are xrefs: Part III → `part3`; *100, *101, *110, *113, *116,
  *117, *118, *119, *120, *126 → `star-NNN` (only at the first place in a passage where the
  number is cited alone; later bare mentions in the same passage are plain text).
- Star numbers of propositions inside other entries are printed text with XREF comments
  naming the entry. References to Volume I (*1·1, *1·11, *8, *9, *9·12, *20, *20·18, *21,
  *37·1, *65, *65·01, *65·04, the Introduction to the second edition, Sections A and B of
  Part I) and to "the investigation on Ratio and Quantity" (Volume III) carry XREF comments
  saying they are not in this book.
- The footnote on PDF 14 ("But cf. next page …") links "next page" to the paragraph on
  PDF 15 that states the principle exactly ("… Thus in order that our principle about
  lower and higher types may be true …", id `prefatory-statement-exact-principle`). That
  paragraph begins mid-sentence on the page ("and this holds whatever …"), after a display.

## For the reviewer to check

- The structure above (sections as titled `paragraphs` with their numerals), forced by
  the `preface` schema.
- Greek/Latin: every alpha-shaped letter is α, ν is ν, κ is κ, as conventions.md says.
  The curly pi of *116·63 and PDF 18, 20, 27 is ϖ (`\varpi`). The t of t‘α, t₀‘α, t₁‘μ is an
  italic Latin t (the type function), as the page shows.
- PDF 34: the interval sign in R(x ⊢—⊣ y), drawn with `\intcc`, was read at 600 dpi: a
  vertical bar at each end of a horizontal stroke.
- No figures, no tables, nothing unreadable.
