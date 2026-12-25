# Notes: part3-section-b (Section B, Addition, multiplication and exponentiation)

Printed pages 63–71, PDF 99–107. The file is `source/entries/part3-section-b.ptx`.

## What was done

- Pass 1: I read all nine page images with the OCR text (`./scan pagetext 99 107`) and wrote
  `manifest.md`. The section is all one summary ("Summary of Section B."), set as a titled
  `paragraphs` (`part3-section-b-summary`) inside the chapter, which keeps the existing title.
- Pass 2: I took the prose from the OCR and checked it against the page images. I read every display
  from 286–450 dpi zooms (in `zoom/`). The notation is copied from the transcribed entries
  star-110, star-111, star-112, star-113 and star-116, which define these same signs, so that the
  book stays consistent.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per PDF page (scan / file): 99: 2/2, 100: 6/6, 101: 8/8, 102: 6/6, 103: 7/7,
  104: 8/8, 105: 5/5, 106: 11/11, 107: 6/6. A formula printed on the same line as its lead words
  (see Judgments) is counted as a display. Lines that share a printed "whence", "or", "i.e.", "Put"
  margin are one `md` with `mrow`s.

## OCR errors corrected (the page prints the right word)

Arithinetic → Arithmetic, saine/sane → same, Lfence → Hence, deterinined → determined,
casily → easily, "we. if" → "i.e. if" (PDF 102), js → is, 1n → in, valuc → value,
employiny → employing, atid → and, Zermclo → Zermelo, Schroder → Schröder.
I joined the words split at line ends: other-wise, dis-tinction, signifi-cance, expo-nent,
proposi-tions, Other-wise and connec-tion.

## Looks wrong in the original (kept as printed)

- PDF 100, "should be of the same type Also α + α": no full stop after "type". I zoomed and
  confirmed it is missing. Kept, with a comment.
- PDF 100, "(i.e when they are cardinals": the page prints "i.e" with no final point (zoomed at
  450 dpi). Kept as `<em>i.e</em>`, with a comment.
- PDF 106, "‘double similarity.”": the opening quotation mark is single and the closing one double.
  It is written as `<q>`, with a comment.
- PDF 105, "as follows·": the full stop is raised. Written as a full stop, with a comment. It does
  not change the meaning.

## Judgments for the reviewer

1. **Formulas on the line of their lead words** ("Thus in this case", PDF 100; "We put further",
   PDF 103; "By *73·01,", PDF 105; "Now we have", "Put κ sm sm λ", PDF 106). Each is set off from
   its words by a wide space and centred like a display, so I made each one an `md`, with the lead
   words as prose before it and a comment on the layout. They could instead be inline `<m>`.
2. **Lines with a word in the left margin** ("whence", "or", "i.e.", "Put"): one `md`, with the word
   as `\text{...}` before the `&` of its `mrow`, so that the formulas line up as printed.
3. **(A) and (B)**, PDF 105: hand `\tag{A}` and `\tag*{(B).}` (the page prints "(B)." with the full
   stop outside the bracket). The xml:id of (B) is on the first `mrow` of its two-line display, and
   the tag is on the second line, where the page prints it. "(A) above" and "use (B)" are `xref`s
   with `text="custom"`.
4. **The figure**, PDF 105: it has no number and no caption, so the caption is empty. I cropped it
   with `./scan crop 105 217 226 122 192 1` and gave it a `description`. It is set beside the text in
   the original; here it comes after the paragraph that ends "use (B)." The edges of the crop
   should be checked in the build.
5. **Signs, read on zooms:**
   - α ≠ β (PDF 103, 104) and μ ≠ ν (PDF 107) are printed as "=" with a vertical stroke, written
     `\neq` as in star-110.
   - The arrow with a ditto mark beneath (α ↓ “β, PDF 103–105) is `\dnarr`.
   - "ε ⤓‘α", "ε ⤓“κ" (PDF 102–103) is `{\in}\,\bardownarrow`, as in star-112.
   - The cup in the members of ε_Δ‘κ (PDF 103) and in S₁ ∪ S₂ ∪ … (PDF 105) has a dot inside:
     `\dot{\cup}`.
   - S ⊂ sm with a dot (PDF 105–107) is `\dot{\subset}`.
   - Λ ∩ α uses a plain cap.
   - ⩾ in the Schröder-Bernstein display (PDF 107) is `\geqslant`. The signs > are plain.
   - ϖ (PDF 106–107) is `\varpi`.
   - The breve on S̆‘κ₁ (PDF 105) and S̆‘α (PDF 106) is `\breve{S}`.
   - The left arrows over D and the converse-domain sign in *73·01 (PDF 105) are
     `\overleftarrow{...}`.
6. **t‘ζ** (PDF 100–101): an italic Latin t (the type function of *63), not ι. It is clearly
   distinct from the ι of ι‘y on the same lines.
7. **Cross-references.**
   - *102·73 is an `xref` to `star-102-73`.
   - "*113·04·05 . *116·03·04" are four `xref`s (`star-113-04`, `star-113-05`, `star-116-03`,
     `star-116-04`).
   - Convention "II T" is an `xref` to `prefatory-statement-conv-iit` (written "IIT", as in
     star-110), and "prefatory statement" is an `xref` to `prefatory-statement`.
   - *85·601, *40·7, *38·03, *73·01 and *73·88 are in Volume I, and *258 in Volume III: printed
     words with XREF comments.

## Renumbered divisions

None.

## Conventions to add

- A formula that the page sets on the line of its lead words, but offset and centred, is an `md`,
  with the lead words as prose before it (judgment 1). Reviewers may prefer to fix the other choice.

## Unreadable

Nothing.
