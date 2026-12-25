# Notes: *172. The product of the relations of a field (star-172)

PDF pages 452–465 (printed 416–429). Output: `source/entries/star-172.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, and the
  finished entries star-161 and star-151 as the model for layout (propositions as displays
  with the bold printed number, hand tags for proof steps, bracketed references in the left
  column of an aligned display, one XREF comment after each display that cites other
  numbers).
- Prose from `./scan pagetext`, checked against the page images; every formula read from
  zooms (about four zooms a page, 600 dpi where a sign was in doubt).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No figures, no footnotes, no macros added to `main.ptx`.

## Counts

44 propositions (*172·01 to *172·52), each with an id `star-172-NNN`. Summary: 14 displays
(the definition, two alternative definitions, the display "Π‘(P ↓ P) = P ↓ P (*172·2)", and
the ten restated propositions); one more display in the prose of PDF 462
("{T ∥ Cnv‘T†} ↾ C‘Π‘Q."). Every display on every page is an `md`.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

- PDF 460, *172·31 Dem., line [*80·45·661]: last clause "u′ ↓ Z = M ↾ C‘P" (sense wants M ↾ ι‘Z).
- PDF 460, *172·321: "Π‘(Z ←+ C‘P)" — the summary (PDF 454) has "Z ←+ P".
- PDF 460, *172·33: the statement ends "M′ = S′ ∪̇ T′" while the left side is "M {Π‘(P ⊕ Q)} N".
- PDF 461, *172·33 Dem., last step: "M = S ∪̇ T, M′ = S′ ∪̇ T′" (a comma, and M′ again).
- PDF 464, *172·42 Dem., line [*172·41·402]: "R′ = T;S" (sense wants T;S′).
- PDF 454 vs 457: *172·181 has Λ undotted in the summary (PDF 454) but Λ̇ dotted in the
  proposition itself (PDF 457). Both kept as printed.

## Faint or worn marks (kept at the sensible reading, with a comment in the file)

- PDF 460, *172·31 step (4): second "1" of "1 → 1" printed without its foot, like "l".
- PDF 465: "*35 71" and "*172 42" printed without the point; supplied as *35·71, *172·42.
- PDF 458, *172·21 step (1): ends "M‘S = N‘S ," with a comma-like mark; kept as a comma.
- Specks not transcribed: PDF 453 left margin of a display; PDF 454 above "*172·17";
  PDF 456 after "Dem." of *172·162; PDF 462 under the inverted comma of *172·361;
  PDF 465 after "⊃ ." in *172·43.

## Judgments for the reviewer

- Proposition displays: `\mathrel{.}` for the logical dots, `:`, `:.`, `::` written as
  printed, following star-161.
- The sum sign in P ⊕ Q (PDF 454, 460–462) is read as the book macro `\relsum` (*160's sum
  of two relations); the glyph is an upward arrow crossed by a bar, as star-161 describes.
- "P ↓ P" with two dots under the arrow (*172·2, PDF 453/454/458) is the book macro `\ddown`.
- "smor smor" barred (PDF 454, 462–465) is written as two separately barred "smor"s, since
  the print shows two separate bars; unbarred "smor smor" (*172·44) as plain roman.
- The relative-product semicolon (F;Π‘P, W;(…), T;S, ṡ;C;(…)) is `{;}` as in star-151.
- T† (T with a dagger, *150) is `T{\dagger}`; T̆† (breve over T, PDF 463–464) is `\breve{T}{\dagger}`.
- "↓P" as a relation (PDF 458) is `{\downarrow} P`; "↓P“C‘P" is `{\downarrow} P\pldescf C\descf P`.
- Class unions (ι‘P ∪ ι‘Q, C‘P ∪ ι‘Z, C‘P ∪ C‘Q) are plain cups; unions of relations
  (M ↾ −ι‘Q ∪̇ y ↓ Q, S ∪̇ u ↓ Z, S ∪̇ T, P ∪̇ I ↾ C‘P) dotted — each checked on a zoom.
- The substitution fractions (PDF 462 *74·773 with five columns; PDF 464 (5) T̆,Q,P / T,P,Q)
  are `\frac` with spaces imitating the printed columns.
- The page comment for PDF 461, 463 and 464 falls inside a proof display (the proof runs over
  the page); it is an XML comment between `mrow`s.
- References: to whole entries (*170, *171, *166, *174) are `xref`s to the chapter ids;
  to propositions in other entries of this volume, printed text with XREF comments
  (star-114, -150, -151, -153, -160, -161, -162, -164, -166, -173, -176, -182, -183, -185);
  numbers below *100 are Volume I; *251 is Volume III.
- Prose "Rel² excl" in the summary is set as mathematics.

## Renumbered divisions

None.

## Conventions to add

- Barred "smor smor" (class of double correlators, *164): two separately barred smor's,
  `\mathrel{\overline{\mathrm{smor}}\,\overline{\mathrm{smor}}}`.
- Dotted cap of relations `\mathbin{\dot{\cap}}` (P ∩̇ J) and dotted minus `\mathbin{\dot{-}}` (M ∸ B).
- ṡ (dotted s, *41) `\dot{s}`; F_Δ, B_Δ as `F_{\Delta}`, `B_{\Delta}`.

## Not done

HTML/PDF builds (left to the worker and reviewer, as instructed).
