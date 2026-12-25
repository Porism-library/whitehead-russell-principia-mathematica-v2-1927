# Notes: *174. The associative law of relational multiplication (star-174)

Printed pages 434–443, PDF 470–479. The entry fills its pages: it opens at the top of PDF 470 and
ends at the foot of PDF 479, and *176 begins on PDF 480.

## What was done

- Pass 1: read every page, with the OCR text beside it. Manifest in `manifest.md`.
- Pass 2: the summary was taken from the OCR text and checked against 300-dpi zooms. All mathematics
  was read from zooms (3–4 per page), with 600-dpi zooms where a glyph was in doubt. The style follows
  the transcribed entries of the book, especially star-166: each proposition is a display that opens
  with the bold printed number and has an `xml:id` of `star-174-NNN`; the `<!-- Original -->` comment
  goes before it; each proof is a `Dem.` paragraph with an aligned `md`, whose first column holds the
  bracketed justifications; proof steps are `\tag{n}`. Each display that cites propositions of other
  entries is followed by an `XREF` comment, since references inside mathematics cannot be links.
  References in the prose to propositions of this entry are `xref`s with `text="custom"`; a chained
  reference such as "*174·17·19·215" becomes one `xref` for each number, as in star-100 and star-101.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Count: 50 propositions with ids. All of *174·01–*174·48 printed in the scan are present (checked
  against the list in manifest.md).
- No macros were added to main.ptx.

## Judgments for the reviewer

- **The semicolon in Π;P, Prod;P, Σ;P, ṡ;, D;, s;, D_ε;, T̆;** is written `\rsemi`, as the semicolon
  is written in other entries (star-166: `P \ddown \rsemi Q`). It is printed raised, like a small
  semicolon (zoom of PDF 471).
- **P ⋐ J**: the sign is a ⊂ with a dot inside it, and is written `\mathrel{\dot{\subset}}` (relation
  inclusion, as in the other entries). Elsewhere a plain ⊂, drawn heavier, stands for class inclusion
  and is written `\subset`: `C‘P ⊂ Rel² excl` (*174·361, PDF 477), `D‘R ⊂ C‘Σ‘Q` (*174·401, PDF 478),
  and the chain of ⊂ in *174·42 (PDF 478). The OCR reads some of the dotted signs as "PCJ" (PDF 478,
  479), but the image shows the dot each time.
- **D†** (PDF 471, the summary, "s;Prod‘D†;Π;P, by *173·33"; PDF 478, the proof of *174·401): a roman
  D followed by a dagger, written `\mathrm{D}\dagger`. Its definition is in *173, which is not yet
  transcribed; once it is, check that this is the same sign.
- **ṡ against s**: dotted ṡ and plain s are both used and were told apart on zooms: `ṡ;D;Π‘Π;P` but
  `s;D_ε;Prod‘Π;P` and `s;Prod‘Prod;P` (PDF 471, 478, 479). In *174·47 (PDF 479) the page has
  `s;Prod‘Prod;P = s;D_ε;D;Π‘Π;P = D;ṡ;Prod‘Π;P` and `s | D_ε | D`, `D | ṡ`, and that is how they
  are transcribed.
- **Λ dotted and plain** were read one by one on zooms (PDF 472, 477). Example: `Π;P = Λ̇ ↓ Λ`, with
  the second Λ plain (*174·162).
- **Substitution in *174·19** (PDF 473): "*85·31 F, Π‘‘C‘P over P, α" is written as a `\frac`, as the
  other entries write it.
- **Reversed C/D in *174·2** (PDF 473): `Ɑ‘M‘Π‘Q` is the converse-domain sign, written `\convdom`.
- **Layout**: the hanging indents of continued lines are imitated with `\qquad` and are approximate.
  "Dem." printed on the same line as the first line of the proof (*174·42, PDF 478) is set as a line
  of its own, with a comment.

## Faint marks (kept at their sensible reading, with a comment in the source)

- PDF 470: a speck after "1 → 1" in the summary's *174·19.
- PDF 471: in step (1) of *174·12, the "=" of "M = Π‘Q" carries a speck.
- PDF 472: a speck before the tag (5) of *174·162.
- PDF 474: a speck at the M of "(M‘Π‘R)‘T" in step (7) of *174·211.
- PDF 476: a speck after (2) in *174·33.
- PDF 477: "*150 22", with its point not visible, in the proof of *174·36. Read as *150·22.
- PDF 478: "excl" with a broken c in the proof of *174·4. In the proof of *174·401, a speck on the
  "=" of "D‘R = D‘R′".
- PDF 479: specks after (3) and before (6) in the proof of *174·45.

## Looks wrong in the original (kept as printed)

- PDF 471: the summary justifies the step `D;ṡ;Prod‘Π;P = s;D_ε;Prod‘Π;P` "by *41·33". The proof of
  *174·4 (PDF 478, read at 600 dpi) and the reference list of *174·47 (PDF 479) cite *41·43. Both are
  kept as printed.

## Renumbered divisions

None.

## Conventions to add

- The raised semicolon of Π;P, Prod;P and the like is `\rsemi`.
- A roman D with a dagger (D†, the *173 notation) is `\mathrm{D}\dagger`, until *173 settles it.
- "Rel³ arithm" is `\mathrm{Rel}^3\,\mathrm{arithm}`, matching `\mathrm{Cls}^3\,\mathrm{arithm}`.
- The negated membership "∼ε" is `\mathrel{\sim\in}`.

## Unreadable

Nothing.
