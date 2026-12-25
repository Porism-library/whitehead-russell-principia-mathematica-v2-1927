# Manifest: *121 Intervals (printed pp. 226–244, PDF 262–280)

## 1. Front matter
Chapter heading "*121. INTERVALS" (PDF 262, top). No byline (book chapter). Opens with
"Summary of *121." (italic run-in heading), then the propositions. The entry begins at the top
of PDF 262 and ends at the foot of PDF 280; *122 begins on PDF 281. Nothing of *120 is on PDF 262.

## 2. Divisions
- `star-121` (chapter). Summary as a titled `paragraphs` `star-121-summary`, as in star-119.
  No sections.

## 3. Numbered items
Every proposition and definition keeps its printed star number (conventions.md), set as a display
whose first words are the bold number, with `xml:id` `star-121-NNN` (the digits after the point,
e.g. *121·011 → `star-121-011`, *121·3 → `star-121-3`). PreTeXt numbers nothing.

Definitions: *121·01, ·011, ·012, ·013, ·02, ·03, ·031, ·04 (PDF 265).
Propositions (PDF): ·1–·143 (265); ·2, ·201, ·202, ·21 (265); ·22–·273 (266); ·3–·306 (267);
·307–·327 (268); ·33–·342 (269); ·35–·37 (270); ·371–·39 (271); ·4 (272); ·41–·432 (273);
·433–·47 (274; ·45 printed "*121·46" by OCR, read on image); ·48, ·481, ·5, ·501 (275);
·502, ·51, ·52 (276); ·6, ·601, ·602, ·61, ·62 (277); ·63–·636 (278); ·637, ·638, ·64 (279);
·641, ·65, ·66, ·7, ·71, ·72 (280).
Proof steps (1), (2), ... are hand tags `\tag{n}`.
Summary (PDF 262–264) repeats some propositions as displays (no ids; ids go on the propositions).

## 4. Numbering
Printed numbers by hand (conventions.md); nothing numbered by PreTeXt.

## 5. Macros and notation
- Interval signs: P(x⊢⊣y) `\intcc` (existing); P(x⊣y) (excludes x, includes y) new `\intoc`;
  P(x⊢y) (includes x, excludes y) new `\intco`; P(x−y) new `\intoo`.
- Arrows over a relation letter with subscript after: `\overleftarrow{P}_{\ast}\descf x`.
- P_po `P_{\mathrm{po}}`, P_* `P_{\ast}`, P_ν, P_{ν+c1}; ν_P `\nu_P`; B‘P `\mathrm{B}\descf P`.
- finid‘P, fin‘P, Potid‘P, Pot‘P, s‘gen‘P upright roman.
- NC induct, Cls induct: `\mathrm{NC}\,\mathrm{induct}`.
- Cls→1, 1→Cls, 1→1 as `\mathrm{Cls} \to 1` etc.
- Relational inclusion with a dot: `\dot{\subset}` (P_po ⊂̇ J, diversity J).
- Cardinal + and − with suffix c: `+_{\mathrm{c}}`, `-_{\mathrm{c}}`.

## 6. Bibliography
None.

## 7. Figures
One: the cycle diagram on PDF 272 (survey). On inspection — see notes.

## 8. Render risks
Overarrows on subscripted letters; `\intcc` overlap.

## 9–11. Unreadable / looks wrong / judgments
Kept in notes.md.
