# Sermons of George Whitefield

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean Markdown edition of 59 classic sermons by George Whitefield (1714–1770), Anglican clergyman, revivalist, and central itinerant evangelist of the First Great Awakening. Preached between 1737 and 1770 across Great Britain and the American colonies, these sermons address foundational biblical themes—including the new birth, justification by faith, repentance, and Christian living—across both the Old and New Testaments. Formatted in UTF-8 Markdown with Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`) and a section `_index.md`, this repository makes Whitefield's preaching accessible for personal study, sermon preparation, research, devotional reading, and static site publishing.

> “Other men may preach the gospel better than I, but no man can preach a better gospel.”  
> — George Whitefield

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | George Whitefield (1714–1770) |
| **Composition Date** | 1737–1770 |
| **Original Language** | English |
| **Edition / Translator** | 59-Sermon Collection (Markdown digital edition) |
| **Repository Type** | Collection |

## File Structure

All 59 sermons are stored sequentially at the repository root (`60` Markdown content files excluding `README.md`: `1` `_index.md` file and `59` individual sermon files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── sermon-1.md
├── sermon-2.md
└── ... (sermon-59.md; 59 sermons total)
```

## Original Sources

* **Primary Source Edition:** George Whitefield, *Selected Sermons of George Whitefield* (59 sermons drawn from *The Works of the Reverend George Whitefield, M.A.*, Vols. V–VI, compiled by John Gillies, London: Edward and Charles Dilly, 1771–1772; *Eighteen Sermons Preached by the Late Rev. George Whitefield, A.M.*, taken in shorthand by Joseph Gurney and revised by Andrew Gifford, London: Joseph Gurney, 1771 / Boston, MA: Printed for the publisher, 1820, 295 pp.; and 19th-century collected editions such as *Sermons on Important Subjects*, London: Thomas Tegg, 1828; CCEL LCCN `BX9178.W52`).
* **Digital Facsimile / Upstream Corpus:**
  * [Christian Classics Ethereal Library (CCEL) — *Selected Sermons of George Whitefield* (`sermons.txt`)](https://www.ccel.org/ccel/w/whitefield/sermons/cache/sermons.txt)
  * [Internet Archive — *Eighteen Sermons Preached by the Late Rev. George Whitefield, A.M.* (Boston, 1820)](https://archive.org/details/eighteensermonsp00whit_0/page/n3/mode/2up)

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the public-domain CCEL plain-text edition (`sermons.txt`, 59 sermons) and cross-referenced with the 1820 Internet Archive facsimile (*Eighteen Sermons*), reformatted into structured Markdown with Hugo YAML front matter.
* **Spelling & Punctuation:** Consistently modernized to American English orthography (e.g., *Savior*, *honor*, *endeavor*, *labor*, *favor*, *behavior*), while preserving 18th-century diction and King James Version (KJV) archaic forms (*hath*, *saith*, *thou*, *thee*, *ye*). Punctuation uses Unicode curly quotation marks (`“`, `”`, `‘`, `’`), em-dashes (`—`), and en-dashes (`–`). Minor upstream OCR/transcription typos remain in a few places.
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; sermons are indexed numerically (`sermon-1.md` through `sermon-59.md`).
* **Omissions & Alterations:** All 59 sermons remain faithful to Whitefield's original text without deliberate abridgment, with minor formatting and typographical adjustments applied for readability in Markdown:
  * **Modernized Abbreviations:** Archaic instances of `&c.` have been updated to the modern `etc.` convention throughout.
  * **Numbering Conventions:** Roman numeral point markers have been modernized to Arabic numerals and are used sparingly—retained for brief sermon outlines while omitted from body paragraphs and transitions to minimize distraction.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `author`, `year`, and `cascade` in `_index.md`).
* **Reference System:**
  * Flat sequential layout (`sermon-1.md` through `sermon-59.md`).
  * Each sermon file opens with a single level-1 heading `# Sermon <n> | <Title>` (no `##` or `###` subheadings are used), followed immediately by the Scripture text and reference in a blockquote.
* **Annotations & Apparatus:**
  * `> ...` blockquotes frame the opening Scripture passage and reference (with two-space hard line breaks) across all 59 sermons, as well as occasional inset verse and quotations.
  * `[^1]` Markdown footnotes appear in `5` files (`sermon-3.md`, `sermon-5.md`, `sermon-6.md`, `sermon-10.md`, and `sermon-59.md`) to supply full-text Scripture references and historical preaching occasions/subtitles.
  * `[...]` square brackets appear in `28` files for inline lexical glosses of archaic or Latin phrases and supplied clarifying words (e.g., `[deceitful]`, `[sinful, unlawful, wicked]`, `[praise, approval, acclaim]`).
  * `*italics*` denote emphasis and cited works/terms. No raw HTML tags, HTML entities, inline page comments, or Markdown hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Sermons of George Whitefield (Digital Edition). GitHub.
https://github.com/lyteword/gwhitefield-sermons
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical sermons (preached 1737–1770 by George Whitefield, d. 1770, including the 1820 Boston print facsimile) are in the **Public Domain** worldwide (published in the 18th and early 19th centuries and author deceased more than 250 years ago).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
