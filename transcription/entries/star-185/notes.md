# Notes: *185, The product of the relation-numbers of a field (PDF 526–527)

## What was done
- Read the skill's SKILL.md, scans.md and pitfalls.md, conventions.md, and the transcribed
  neighbours star-172, star-174, star-177, star-165, star-114 and star-152 for the house forms.
- Pass 1: manifest.md. Pass 2: every line zoomed (300–600 dpi); prose checked against the
  OCR. Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: 18 on PDF 526, 2 on PDF 527; the file has 20.

## Macro added to source/main.ptx
- `\frdown` = `\mathord{\overset{\frown}{\underset{.,}{\downarrow}}}`: the downward arrow
  with an arc over it and a dot and comma beneath it, in *185·12 (PDF 526), written
  "Nr‘Prod‘ ↓ ;P" and "Nr‘Π‘ ↓ ;P". It is the arrow of `\rdown` (*165), with an arc added.
  It stands as the argument of ‘, so it is `\mathord`. It is probably the sign that *182
  defines (*182·44 is cited). *182 is not transcribed yet: when it is, its transcriber
  should reuse this macro or the two entries should be made to agree.
  Render risk: please check it in the build.

## Judgments for the reviewer
- *185·12 (PDF 526): the arc-and-dots arrow sign, as above.
- *185·2, ·22, ·23, ·25 (PDF 526): every Λ there has a dot over it (null relation, `\dot{\Lambda}`),
  checked at 600 dpi, both Λ's of *185·25 included. In *185·31 (PDF 526),
  "C‘P ∩ C‘Q = Λ" is undotted (the null class).
- *185·27 (PDF 526): "∃ ! P s̄m̄ōr̄ Q ∩ Rl‘smor": the ∃ has no dot (as star-172 writes *172·45).
  In *185·31 and *185·5, ∃! has a dot over it.
- *185·31, ·32, ·321, ·35 (PDF 526): the × between relation-numbers has a dot over it
  (`\mathbin{\dot{\times}}`).
- *185·35 (PDF 526): "P ≠ Q" is printed as = crossed by an upright stroke, written `\neq` (scans.md).
- *185·41 (PDF 526): the dotted C is `\dot{\subset}`, as in star-174/177. A speck above the R of
  "Rel²" is not read as a dot.
- *185·4 (PDF 526): a speck below "*174·241" is ignored. "0 ∪ 1" follows star-174's form.
- *185·29: "S exp R" is written `S \exp R`, as star-165 writes "P exp Q".
- PDF 527: there are small marks in the margins (after "and", before "Dem."). They are ignored.
- Hand-placed line breaks of the two-line propositions follow the page. The reference brackets
  of *185·31 and *185·4 are on their own second line, as printed.

## Not settled
Nothing that changes the mathematics.

## Conventions to add
- ΠNr (the product of the relation-numbers of a field) is `\Pi\mathrm{Nr}`, parallel to star-114's `\Pi\mathrm{Nc}`.
- The ordinal product of relation-numbers (× with a dot over it) is `\mathbin{\dot{\times}}`.
- `\frdown` for the arrow with an arc over it and ".," beneath (see above; to be confirmed against *182).

## Renumbered divisions
None.

## References
All references inside the mathematics are left as printed, with XREF comments to star-172, 182,
165, 164, 176, 174, 173, 152, 163 and 115. The reference to *114 in the summary is an `xref` to `star-114`.

## Macros, settled when main was merged in

The macro `\frdown` this entry first added is now the book's `\arcrdown` (from *183), the same printed sign (PDF 517 and 526). This entry adds no macro. The names in the notes above and in the manifest are the ones first used.
