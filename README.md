# Caslon 1734

Digital reconstructions of the types William Caslon showed on his first specimen
sheet (London, 1734), built from impressions of the real type rather than redrawn.
Every size on the sheet from French Cannon down to Brevier, roman and italic, plus
seven sizes of titling capitals: **62 fonts**.

![Catalogue page](specimen/page1.png)

## Two versions of every face

- **Clean** (`Caslon1734<Size>-Roman.otf`): the shape of the type itself, estimated by
  registering and averaging many impressions of each letter: the sheet's three copies,
  Caslon's later specimens of the same cuts (1764, 1766, 1785), and books printed in
  them (1730–1761).
- **Impression** (`Caslon1734<Size>Impression-Roman.otf`): one real, typical impression
  of each sort, as it printed, with its ink spread and texture.

## Faithful, not completed

Nothing is invented. The only stand-ins are the printers' own: two v's set close for w in Brevier italic, and V for U in
two fonts. A letter is used only when real impressions of that size and cut
exist; letters taken from books alone need at least five agreeing impressions in the
clean fonts, and a single impression checked by eye in the Impression fonts. Letters
for which no reliable impression exists are **missing**, and listed per font in
[DOCUMENTATION.md](DOCUMENTATION.md) section 8 and in the catalogue
([specimen/Caslon1734_catalogue.pdf](specimen/Caslon1734_catalogue.pdf)). Spacing that
could not be measured is estimated and says so.

How complete a face is depends on what survives. The text sizes (Double Pica to
Brevier) are near-complete alphabets. The three largest sizes (French Cannon, Two Lines
Great Primer, Two Lines English) appear on the sheet only as a line or two of
*Quousque tandem* and have about twenty characters each; the titling sizes have their
capitals (minus a few) from the sheet and Caslon's later specimens.

The fonts set long s (ſ) and the period ligatures (ſt, ſi, ſſ, ſh, ſk, ſl, ff, fi, fl,
ffi, ffl; ct as a historical ligature, feature `hlig`) where the face has them. Type
ſ directly, or turn on the `hist` feature (off by default), which makes initial and
medial s long except before b, f and k and at the end of a word.

## Sizes

| 1734 name | Measured body | Fonts |
|---|---|---|
| French Cannon | 46.2 pt | roman, italic |
| Two Lines Great Primer | 32.3 pt | roman, italic |
| Two Lines English | 26.4 pt | roman, italic |
| Double Pica | 20.4 pt | roman, italic |
| Great Primer | 16.5 pt | roman (with small capitals), italic |
| English | 12.9 pt | roman (with small capitals), italic |
| Pica | 11.7 pt | roman (with small capitals), italic |
| Small Pica No. 1, No. 2 | 10.2 pt | roman, italic |
| Long Primer No. 1, No. 2 | 9.2 pt | roman, italic (No. 1 roman with small capitals) |
| Brevier | 7.7 pt | roman, italic |
| Titling 1–7 | 75.3, 61.0, 44.2, 34.8, 30.7, 24.0, 21.2 pt | capitals (a few lowercase in 1–2) |

Bodies are the line pitch of the sheet's solid-set blocks, measured on the 600 ppi
scan, in points of 1/72 inch. Each font's em is its own measured body, so setting every
font at the size in this table reproduces the sheet at actual size.

## Installing

Download the fonts from the **Releases** page: one zip of TrueType fonts, one of
OpenType, each with installation notes.


Install **one** of the two sets, not both: they share font names, and with both
installed an application may pick either.

- **Microsoft Word and Office: use `fonts/ttf/`** (TrueType outlines). Word on
  Windows lays out text in OpenType fonts with PostScript (CFF) outlines in Calibri
  even though it lists them, so the CFF fonts do not work there.
- **Everything else (InDesign, Affinity, LibreOffice, macOS, the web): `fonts/`**
  (OpenType, CFF outlines). These are the reference versions.

The TrueType copies are converted from the CFF fonts with every curve kept within 1
unit (1/1000 of the body); the largest ink change on any glyph is 0.65 %.

On Windows, right-click the files and choose *Install*.

## Repository

- `fonts/`: the 62 OpenType (CFF) fonts; `fonts/ttf/`: the same 62 with TrueType
  outlines, for Word.
- `specimen/`: the catalogue (every font, every character, what each lacks) and a
  specimen sheet.
- `specimen/reference/`: reference documents showing every font at its true size with
  the 1734 sheet's own text: `Caslon1734_reference.docx` (Word, fonts embedded),
  `Caslon1734_reference.idml` (InDesign), and a PDF of each (Word's and InDesign's
  rendering; InDesign's PDF was made with version 1.0 of the fonts). The IDML with
  its fonts is a download on the Releases page; InDesign's own document, made with 1.0, is on release v1.0.
- `DOCUMENTATION.md`: aims, every source, the pipeline, rules and decisions, quality
  checks and fidelity, every fix, and what each face contains.
- `EXTENDING.md`: how to add a source, a letter or a size and rebuild.
- `scripts/`, `configs/`, `transcriptions/`: the complete pipeline (Python).
- `sources_manifest.json` + `scripts/fetch_sources.py`: the scans are not
  redistributed; this downloads exactly the ~1,500 pages used, from their holders.
- `WORKLOG.md`: the dated working log.

## Changes

- **1.3.1** (December 2026): no letter changes its look. Nine ligatures (ffi, ffl, ſſi, ſk in some sizes) had overlapping
  outlines, which could leave small gaps in cutting or engraving software; they are now one outline.
  The box shown for a missing character is an open box again, not a black one.
  The Word and IDML reference documents show the current fonts.
- **1.3** (December 2026): wrong sorts replaced from the prints, more letters that can be typed, and spacing.
  - Double Pica full stop: it was a comma, because the book's stops and commas had been read as one sign; it is now the
    average of the true stops (Glynn, 1757). The Double Pica 5 is removed: every copy of it was a semicolon.
  - Brevier italic h is averaged from italic copies only (Juvenal; the old one was roman), and h, z and w can be typed. The w is
    two v's set close, as printers of the time did; no italic w of this fount has been found.
  - Long Primer No. 1 italic w and English italic Z can be typed.
  - Question marks of both Long Primers and Small Pica No. 1 stand clear of their dots; Long Primer No. 2 italic has its own italic
    one. Brevier roman !, ct and Æ and Brevier italic semicolon are remade, and æ in Long Primer No. 1 and Small Pica No. 2 italic
    has its eye open.
  - j and about forty other letters that stood much too loose or tight are respaced, and italic punctuation no longer touches the letter before it.
  - The curly apostrophe (’) types the apostrophe. U gives V in the regular Double Pica roman and Great Primer italic, which have no U.
  - Pica roman lost an unused ſb that was really ſt.
  - These changes are set into the finished fonts, so a plain run of the scripts does not reproduce them.
- **1.2** (December 2026): 108 badly formed letters rebuilt, in the regular fonts. Some averages had wrong letters, blotted or broken
  impressions among their copies; those copies are left out and the letter averaged again from the
  good ones, or taken from the only good one. No shape is invented.
  In the Impression fonts 66 letters change; four of these (Small Pica No. 1 italic W, Long Primer No. 1
  italic M, Great Primer small capital v, Titling 5 T) had lost part of the letter at a break in the
  print. The letters an italic borrows from its roman follow the roman. These letters were picked by hand and set into the
  finished fonts, so a plain run of the scripts does not reproduce them.
  Eight sorts that stood too far left, touching the letter before them, are moved to their place: Small
  Pica No. 1 5 and 6 (roman and italic) and italic ?, Small Pica No. 2 italic ſt, Brevier italic fi and
  Long Primer No. 2 italic ?.
- **1.1** (December 2026): no more ink wedges where two strokes nearly meet. The tracing step
  that restores faint hairlines used to fill the narrow gap between close strokes, capping a stroke
  with a small diamond or joining two strokes. 132 letters across 32 faces lose such a wedge;
  nothing else changes. Also since 1.0: Small Pica No. 1 roman X, Pica italic ct and roman ffi,
  Two Lines English italic p and comma, and degenerate spacing in a few sorts corrected.
- **1.0** (October 2026): first release.

## Credits

The reconstruction depends entirely on scans made freely available by:

- **McGill University Library**, Rare Books and Special Collections: the 1734
  specimen sheet (via the Internet Archive).
- **The Internet Archive** and its contributing libraries (University of
  California, University of Toronto, Getty Research Institute, Boston Public Library
  and others): Caslon's 1764, 1766 and 1785 specimens and the books.
- **Wellcome Collection**: the Long Primer No. 2 and Double Pica books.

Historical guidance from James Mosley, *Recasting Caslon Old Face* and his writing
on the Caslon foundry. See DOCUMENTATION.md for every item used.

## Licence

Fonts: [SIL Open Font License 1.1](OFL.txt), Reserved Font Name "Caslon 1734".
Code and documentation: [MIT](LICENSE).
