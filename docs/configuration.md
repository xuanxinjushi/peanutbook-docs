# Configuration

Peanutbook reads **`peanut.config`** (JSON) from the project root and merges it with the package default **`peanut.config.default`**. Optional **[Theme](theme.md)** (`peanut.theme.json` or a `theme` block) controls colors and chapter opener styling without LaTeX.

Project values override defaults; unset keys keep default behavior.

## Minimal example

```json
{
  "lang": "en",
  "chapter_style": "circle",
  "chapter_opener_size_cm": 1,
  "template": "amazon_7x10.tpl",
  "book_title": "Your Book Title",
  "conda_env": "your_env_name",
  "include_math": true,
  "include_numpy": false,
  "include_torch": false
}
```

## Core keys

| Key | Values | Role |
|-----|--------|------|
| `lang` | `en`, `cn`, `tc`, `jp`, `sp` | Default locale when CLI omits `--lang` |
| `chapter_style` / `style` | `circle`, `square`, `none` | Chapter decoration; CLI `--style` overrides |
| `chapter_opener_size_cm` | number (cm) | Opener badge size: square side or circle radius; chapter numeral font scales with it (default `1`). CLI `--chapter-opener-size` overrides. Legacy key: `square_size_cm` |
| `square_color` | string | Background color of square chapter opener badge (hex `#RRGGBB` or LaTeX color name). Default: `null` (uses theme primary `chapterblue`). Alias: `chapter_opener_color` |
| `square_number_color` | string | Numeral text color inside square chapter opener badge (hex `#RRGGBB` or LaTeX color name). Default: `"white"`. Alias: `chapter_opener_number_color` |
| `template` | e.g. `amazon_7x10.tpl` | Pandoc/LaTeX page template |
| `book_title` | string | Title in headers, TOC, covers, and PDF **Title** metadata (`pdftitle`); locale key `book_title_<lang>` |
| `author` | string | Global book author name; CLI `--author` overrides. Also sets the PDF **Author** metadata (`pdfauthor`) |
| `author_cn` / `author_en` | string | Locale-specific author name fallback (also used for PDF Author per locale) |
| `book_description` | string | One-line blurb/tagline. Not used by the PDF/HTML build; read by `web/booksite`'s home page (and its `book_urls.json` buy-links, if present) as this book's single source of truth so the companion Django site doesn't need its own copy -- see `web/booksite/bookproject/book_identity.py` |
| `book_subtitle` / `book_subtitle_<lang>` | string | Not used by the PDF/HTML build. `web/booksite`'s home page hero subtitle -- also the on/off switch for its fuller "landing page" layout (pitch-line bullets, an ISBN/Author/Language/Format/Genre meta-grid): leave unset and that page renders as before |
| `isbn` / `isbn_<lang>` | string | Not used by the PDF/HTML build. Shown in `web/booksite`'s meta-grid, per language since a book's ISBN usually differs per translation/edition |
| `genre` / `genre_<lang>` | string | Not used by the PDF/HTML build. Shown in `web/booksite`'s meta-grid, e.g. `"Literary memoir"` |
| `format` / `format_<lang>` | string | Not used by the PDF/HTML build. Shown in `web/booksite`'s meta-grid, e.g. `"Paperback / eBook"` |
| `pitch_lines` / `pitch_lines_<lang>` | list of strings | Not used by the PDF/HTML build. Short bullet points under `web/booksite`'s hero tagline |
| `subject` / `subject_<lang>` | string | PDF document **Subject** metadata (`pdfsubject`); locale-specific override e.g. `subject_zh` |
| `keywords` / `keywords_<lang>` | string \| list | PDF document **Keywords** metadata (`pdfkeywords`); comma-separated string or a JSON list |
| `variables` | object | Custom key-value map for `@@pb:key@@` placeholder substitution |
| `part_starts` | list of ints | Chapter numbers that open each Part (e.g. `[1, 5, 9]`); defaults to `[1, 11, 13, 17]` |
| `enable_tagged_pdf` | bool | Opt in to accessible tagged PDF generation (PDF/UA standard, default `false`) |
| `tagged_pdf_standard` | string | PDF accessibility standard (default `"ua-2"`) |
| `conda_env` | string | Conda env for running `img/*.py` scripts |
| `include_math` | bool | Math packages in LaTeX header |
| `include_numpy` | bool | NumPy icon in code blocks |
| `include_torch` | bool | PyTorch icon in code blocks |
| `page_number_side` | e.g. `even-left` | Running page number placement |
| `main_font` | font name | Body font (Latin locales); CLI `--main-font` overrides |
| `chapter_title_font` | font name | Chapter opener title only; body stays on `main_font` |
| `body_font_pt` | number | Body size in pt; CLI `--body-font-pt` overrides |
| `footnote_placement` | `page` \| `chapter_end` | PDF footnotes at the foot of the page (default), or collected under a **Notes** heading at the end of each chapter (and after the preface and appendix), numbered from 1 in every chapter. The HTML book already puts notes at the end of each chapter page |
| `footnote_notes_title` | string | Heading for `chapter_end` notes; default `Notes` / `注释` / `註釋` / `注` / `Notas` by language |

### English body font comparison

The packaged default is **Latin Modern Roman** (Computer Modern–style). It is fine for pure LaTeX math books, but `0`/`O` and `1`/`I` can look alike in body text. Set `main_font` in `peanut.config` or pass `--main-font` on the CLI.

| Font | Industry use | 0/O, 1/I clarity | Notes |
|------|----------------|------------------|--------|
| **STIX Two Text** | STEM journals, textbooks | Good | Strong choice for math / AI books |
| **TeX Gyre Termes** | General books, KDP | OK–good | Classic Times-like book face |
| **IBM Plex Serif** | Tech / corporate | Strong | Modern, very readable |
| **Source Serif 4** | Long-form reading | Strong | Adobe open font |
| EB Garamond | Literary / elegant | Moderate | Attractive; less ideal for dense math |

Example (body font + chapter opener title):

```json
{
  "enable_peanut_font_settings": true,
  "main_font": "STIX Two Text",
  "chapter_title_font": "Impact",
  "chapter_title_font_size_pt": 24,
  "chapter_title_font_baselineskip_pt": 30
}
```

`chapter_title_font` works without `enable_peanut_font_settings`. **Size** keys (`chapter_title_font_size_pt`, `chapter_title_font_baselineskip_pt`) apply only when `enable_peanut_font_settings` is `true`; otherwise templates use built-in defaults (`20` / `26` pt).

In **`peanut.theme.json`**, the same sizes use shorter names: `chapter_title_size_pt` and `chapter_title_leading_pt` (mapped to the `chapter_title_font_*` keys above). See **[Theme](theme.md)**.

| Key | Default | Role |
|-----|---------|------|
| `enable_peanut_font_settings` | `false` | When `true`, numeric font size keys below override template defaults |
| `chapter_title_font_size_pt` | `20` | Chapter opener title font size (pt) |
| `chapter_title_font_baselineskip_pt` | `26` | Chapter opener title line spacing (pt) |

For code blocks, body `main_font` does not change monospace. Use **`code_font`** and **`code_font_size`** in `peanut.config` (see [Code blocks](#code-blocks) below). When `code_font` is `null`, LaTeX uses `\ttfamily` (standard monospace). Set `code_font` to an installed mono font name (e.g. `"JetBrains Mono"`) for a custom face.

## Theme

See **[Theme](theme.md)** for `peanut.theme.json`, colors, `chapter_opener`, `chapter_opener_size_cm`, and `quote_style`.

## Print layout switches

Defaults in `peanut.config.default` favor **legacy / piggy-like** Amazon 7×10 behavior. Enable flags for newer layout features.

| Key | Default | Role |
|-----|---------|------|
| `enable_spot_heading_layout` | `false` | Section title spot/titlesec block in templates |
| `enable_styled_subsection_lua` | `false` | Prepend `styled_subsection.lua` (needs spot layout) |
| `enable_chapter_titlepage_odd_page` | `false` | Force chapter title pages and part openers to odd (recto) pages |
| `enable_pod_safe_margins` | `false` | Wider POD margins vs legacy 7×10 geometry |
| `enable_peanut_font_settings` | `false` | Use numeric font keys below vs built-in template defaults |
| `enable_english_body_font_bump` | `false` | Larger English `\normalsize` |
| `enable_chinese_body_font_bump` | `true` | Larger CJK body for `cn`, `tc`, `jp` |

### Chapter Titlepage Options

| Key | Default | Role |
|-----|---------|------|
| `chapter_titlepage_hbar` | `"circle"` | Decorative horizontal divider above the chapter opener quote. Set `"circle"` for default line with end circle, or specify an HBAR marker (`"HBAR1_CLOUD"`, `"HBAR_TOP"`, `"HBAR_CENTER_CLOUD_RED"`, `"HBAR_RIGHT_CLOUD_RED"`, etc.) or image filename. |
| `chapter_titlepage_quote_align` | `"right"` | Text alignment for chapter titlepage epigraph quotes. Supported values: `"right"` (default, right-aligned via `\raggedleft`), `"left"` (left-aligned via `\raggedright`), `"center"` (centered via `\centering`). |

### Multi-Part Book Structure (`part_starts`)

For books divided into multiple Parts (e.g. Part I, Part II, Part III), configure `part_starts` to specify which chapter number opens each part:

```json
{
  "part_starts": [1, 5, 9, 13]
}
```

In this example:
- **Part I** starts at Chapter 1.
- **Part II** starts at Chapter 5.
- **Part III** starts at Chapter 9.
- **Part IV** starts at Chapter 13.

When `bubble-build` compiles the whole book, it inserts the corresponding part divider PDF before each starting chapter. If `part_starts` is omitted, the default is `[1, 11, 13, 17]`.

### Accessible Tagged PDF (`enable_tagged_pdf`)

To generate accessible PDFs conforming to the PDF/UA standard for screen readers:

```json
{
  "enable_tagged_pdf": true,
  "tagged_pdf_standard": "ua-2"
}
```

- **Standards**: `tagged_pdf_standard` defaults to `"ua-2"`.
- **Automatic Tagging**: LaTeX structure tags (`\DocumentMetadata`) are spliced at the very top of generated `.tex` files.
- **Artifacts vs Figures**: Decorative background images and chapter ornaments are automatically marked as PDF artifacts (omitted from screen readers), while content figures receive `alt` text from their captions.
- **PDF Optimization**: On tagged builds, `--optimize-pdf` automatically routes through `qpdf --optimize-images` instead of Ghostscript (which would strip the structure tree).
- **CLI Flag**: Override with `--tagged-pdf` or `--no-tagged-pdf`.
- **Note**: Tagging is automatically skipped for CJK builds (`xelatex`), where `tagpdf` cannot mark interword spacing cleanly.


### Font size keys (when `enable_peanut_font_settings` is true)

When `"enable_peanut_font_settings": true` is configured, you can fine-tune individual element font sizes:

#### Section Heading Settings
- `spot_section_number_font_size_pt` (default `13`): Font size of section numbers (e.g. **2.1**).
- `spot_section_number_font_baselineskip_pt` (default `18`): Line height/baseline skip of section numbers.
- `spot_section_title_font_size_pt` (default `20`): Font size of section titles (e.g. **Computational Power**).
- `spot_section_title_font_baselineskip_pt` (default `24`): Line height/baseline skip of section titles.
- `spot_heading_min_lines` (default `4`): The minimum number of lines of text (baselineskip) that must fit at the bottom of the page before printing a section heading. Under the hood, this uses the LaTeX `needspace` package and is automatically enforced in all `.tpl` templates for both standard `titlesec` formats and custom `\spotheading` / `\spotheadingunnumbered` macros (which are active when `enable_styled_subsection_lua` is `true`). If less space is available, it automatically moves the heading to the next page, preventing orphaned headings at the bottom of pages.
- `spot_heading_vspace` (default `"0.25em"` for `a4_8.5x11.tpl`, `"1.85em"` for others): The vertical space inserted before each `##` heading.
- `spot_first_section_extra_above` (default `"-0.5em"` for `a4_8.5x11.tpl`, `"-2.85em"` for others): The extra vertical space inserted before the first `##` heading of each chapter. Typically configured as a negative value to pull the heading up and cancel out the `spot_heading_vspace` at the top of a page.

#### Equation Numbers
- `equation_tag_style` (default `null`): `"pill"` draws the number of every labeled equation (`\\WFHLABEL:eq:...`) as a small rounded box with a sans-serif bold label, e.g. a blue box with a white `11.3`. In-text references (`@eq:...`, `\eqref`) stay plain `(11.3)`. `null` keeps the standard `(11.3)`.
- `equation_tag_color` (default `null`): Background of the pill as a hex color, e.g. `"#162D50"`. `null` uses the theme's chapter color (`chapterblue`).
- `equation_tag_text_color` (default `null`): Label color as a hex color. `null` is white; set a dark color when `equation_tag_color` is light.
- `equation_ref_color` (default `false`): Color the number of in-text equation references (`@eq:...`, `\eqref`) with `equation_tag_color`, so they match the pills. Text only, no box, so line spacing is unaffected. Works with or without `equation_tag_style`.

#### Code Block and Table Settings
- `code_font` (default `null`): Optional font family for code blocks (e.g. `"JetBrains Mono"`, `"Fira Code"`). `null` uses LaTeX `\ttfamily` (standard monospace). The font must be installed for the PDF engine (LuaLaTeX/XeLaTeX).
- `code_font_size` (default `"small"`): LaTeX size command for code blocks — without the backslash, e.g. `"small"`, `"footnotesize"`, `"normalsize"`, `"scriptsize"`.
- `code_block_font_size` (default `"small"`): Deprecated alias for `code_font_size`.
- `caption_font_size` (default `"small"`): Caption font for figures and tables. Named sizes (`tiny`, `scriptsize`, `footnotesize`, `small`, `normalsize`, …) or absolute point sizes (`9`, `9pt`, `9.5`). Absolute sizes are applied via `\DeclareCaptionFont` + `\fontsize`.
- `caption_font_baselineskip_pt` (default `null`): Line leading when `caption_font_size` is absolute; default is `1.2 ×` the size.
- `wrap_figure_float` (default `true`): Prefer floating wrapfig placement (`R`/`L` instead of exact `r`/`l`) so wrap figures can move rather than hang into the bottom margin. Override per image with `{float=false}` or `{.nofloat}`.
- `wrap_needspace_lines` (default `12`): Before each wrapfigure, emit `\Needspace*{N\baselineskip}` so LaTeX starts a new page when too little room remains. Set `0` or `null` to disable.
- `latin_apostrophe` (default `false`): In Chinese and Japanese books, set the apostrophe of an English word (`Let's`) from a Latin font instead of the full-width one.
- Wrap + display math: Wrap + display math (`wrap_preflight.lua`): if `lines` is unset, estimate it from following prose; insert `\WFclear` before a nearby display equation so it does not overlap the figure. Opt out of clear with `{.no-wfclear}`. Does **not** auto-change `{.wrap}` to `{.block}`.
- `bash_wrap_columns` (default `76`): For default terminal `bash` / `sh` / `shell` blocks, wrap long lines at spaces with a trailing `\`; continuation lines are indented two spaces. Applies to single-line commands and to individual long lines inside multi-line scripts (`#` comment lines are not wrapped). Set `null` or `0` to disable. See [Terminal style](markdown-syntax-extensions.md#terminal-style-default-for-bash-sh-shell).
- `table_font_size` (default `"normalsize"`): Sets the font size of tables globally. Supported values are standard LaTeX font sizing commands (without backslash), e.g. `"normalsize"`, `"small"`, `"footnotesize"`, `"scriptsize"`.
- `code_annotation_style` (default `null`): Sets the global style for code line number annotations and explanations. Supported values:
  - `"circle"`: Force circled annotations.
  - `"bar"` or `"box"`: Force boxed/bar annotations.
  - `null`: Determine style dynamically per-code-block (uses circle style unless `#LINEBAR` is specified in the code block).
- `code_line_numbers` (default `null`): Sets the global line number behavior for code blocks:
  - `true`: Globally enable line numbers for all code blocks (can be disabled locally via `NOLINENUM`).
  - `false` / `null`: Keep default behavior (line numbers are only enabled when followed by `CODE_EXPLAIN_START` or when `#LINENUM` is specified locally).
#### Other Font Keys
See `peanut.config.default` for the full list of other keys (such as `chapter_title_font_size_pt`, `cover_main_title_font_size_pt`, `chapter_number_on_title_font_size_pt`, `chapter_quote_font_size_pt`, etc.).

## Appendix titles

Per-locale appendix divider strings (optional):

- `appendix_divider_title_en`
- `appendix_divider_title_cn`
- `appendix_divider_title_tc`
- `appendix_divider_title_jp`
- `appendix_divider_title_sp`

### Appendix table spacing

- `appendix_arraystretch` (number, default `null`): row height of tables inside the appendix in
  full-book PDF builds (`bubble-build`), e.g. `1.18`. The templates use `1.2` for the whole book;
  a reference-table appendix gets noticeably shorter with a little less. The book's value comes
  back after the appendix. `null` keeps the book's value. Single-chapter builds (`bubble-convert`)
  are not affected.

  Different TeX Live versions can break the same appendix onto a different number of pages
  (TeX Live 2023 keeps a section heading with the long table that follows it, TeX Live 2019 may
  leave the heading alone at the foot of a page). A slightly smaller value leaves enough room for
  both to come out the same.

## Code blocks

These keys apply to PDF builds without requiring `enable_peanut_font_settings`.

| Key | Default | Role |
|-----|---------|------|
| `bash_wrap_columns` | `76` | Terminal `bash` / `sh` / `shell`: wrap long lines at spaces with `\`; `null` or `0` disables |
| `code_font` | `null` | Optional font family for code blocks (e.g. `"JetBrains Mono"`); `null` uses `\ttfamily` |
| `code_font_size` | `small` | LaTeX size command for code blocks (`\small`, `\footnotesize`, `normalsize`, etc.) |
| `code_block_font_size` | `small` | Deprecated alias for `code_font_size` |
| `caption_font_size` | `small` | Named size or absolute pt (`9`, `9pt`) for figure/table captions |
| `caption_font_baselineskip_pt` | `null` | Leading for absolute caption size (default `1.2 ×` size) |
| `wrap_figure_float` | `true` | Floating wrapfig (`R`/`L`); per-image `{float=false}` / `{.nofloat}` |
| `wrap_needspace_lines` | `12` | `\Needspace*` lines before wrapfigure; `0` disables |
| `song_text_size_pt` | `417.6x618` | Width and height of the text area, used to fit `jianpu` songs onto pages |
| `latin_apostrophe` | `false` | CJK books: normal-width apostrophe in English words |
| `code_line_numbers` | `null` | When `true`, enable code line numbers (see `peanut.config.default`) |

`bubble-convert` / `bubble-build` pass merged values to Lua filters via `BUBBLE_BASH_WRAP_COLUMNS`, `BUBBLE_CODE_FONT_USE`, and `BUBBLE_CODE_FONT_SIZE`.

Example — smaller code with JetBrains Mono:

```json
{
  "code_font": "JetBrains Mono",
  "code_font_size": "footnotesize",
  "bash_wrap_columns": 76
}
```

Example — default monospace, only change size:

```json
{
  "code_font": null,
  "code_font_size": "footnotesize"
}
```

## DOCX / EPUB

| Key | Role |
|-----|------|
| `docx_footer_text` | Header/footer text in Word export |
| `docx_footer_text_position` | Default `top-right` |
| `docx_page_number` | Default `true` |
| `docx_page_number_position` | Default `bottom-right` |

Place **`reference.docx`** in the project root (or `margins/reference_submission.docx`) for Word styling. Place **`epub.css`** in the project root to override the bundled EPUB stylesheet. EPUB cover: `cover_front.png` or `cover_front.jpg` in the active cover folder.

## HTML book site

| Key | Role |
|-----|------|
| `html_output_dir` | Custom output directory (default `book_html/` or `book_html_{tag}/`) |
| `html_theme` | `default`, `dark`, or `minimal` |
| `html_custom_css` | Path to extra CSS copied to `assets/custom.css` |
| `html_mathjax` | Set `false` to disable MathJax (default `true`) |
| `html_highlight_index_terms` | Set `true` to show index terms (`[term]{.idx}`) in bold red on the site (default `false`: plain text) |
| `html_site_logo` | Logo URL or path for site header |
| `html_purchase_url` | Purchase link (e.g. Amazon product page) |
| `html_purchase_label` | Header button text (default `Buy on Amazon`) |
| `html_purchase_label_<lang>`, `html_purchase_url_<lang>` | Per-edition button text and link (e.g. `html_purchase_label_tc`); fall back to the shared keys |
| `html_cover_image` | Override home-page cover image |
| `html_password` | Book-wide password; every chapter is gated until this is entered |
| `html_chapter_passwords` | Object mapping a chapter to its own password, overriding `html_password` for just that chapter |

See **[HTML generation](html-generation.md)** for the full guide (`bubble-render-html`, `bubble-build --format html`, output layout, themes).

Example:

```json
{
  "html_site_logo": "https://example.org/static/logo.png",
  "html_purchase_url": "https://www.amazon.com/dp/XXXXXXXXXX",
  "html_purchase_label": "Buy on Amazon"
}
```

### Password-protected chapters — internal mechanism (dev notes, not public)

Implemented in `render_html.py` (`html_site_options`), `htmlbook/book_render.py`
(`render_book`, `normalize_chapter_password_key`, `chapter_password_key`),
`htmlbook/renderer.py` (`render_post`), and `htmlbook/templates/post.html`
(the `entry_locked` block). Reuses xuanxin's vendored gate as-is, unmodified:
`htmlbook/static/page-reader.js` (`setupPasswordLock`) and
`.xuanxin-entry-lock` / `.xuanxin-gallery-unlock-*` in `_base.css`.

**How it actually works, and why it's weak** (this is the part deliberately
left out of the public docs — don't restate it there, it just hands readers
the bypass):

- The password is never sent anywhere. At build time, `render_book` computes
  `hashlib.sha256(password).hexdigest()` per chapter and embeds it in
  `data-entry-password-hash` on the chapter page.
- The chapter's actual HTML content is rendered into the page as normal —
  it sits in the DOM the whole time, just wrapped in
  `<div data-entry-body hidden>`. There is no encryption; opening devtools
  and toggling the `hidden` attribute (or just reading page source) defeats
  it instantly. Unlike xuanxin's *media* encryption (AES-256-GCM,
  `gallery_crypto.py` / `decryptAsset` in `page-reader.js`), this feature
  does not use that path — chapter text was judged not worth the extra
  complexity for a "keep casual readers and search engines out" feature.
  If real protection is ever wanted, that's the mechanism to extend to text,
  not this one.
- Client JS hashes what the visitor types (`crypto.subtle.digest`) and
  compares to the embedded hash. On match, it stores
  `sessionStorage["xuanxin-gallery:" + hash] = "1"` — keyed by the **hash**,
  not the page URL. That's why one `html_password` entry unlocks every
  chapter sharing it without re-prompting: they all embed the same hash, so
  they all read the same sessionStorage key. A chapter with its own
  `html_chapter_passwords` override embeds a different hash → different
  storage key → needs its own unlock, independent of the book-wide one.
- `sessionStorage` clears when the tab/browser session ends — readers
  re-enter the password each new session. This is vendored behavior, not
  something this feature changed; swapping to `localStorage` for
  longer-lived unlocks would be a one-line JS change if ever wanted.
- Not gated by this feature: the "中英对照" compare reader
  (`htmlbook/compare_render.py`) renders the same chapter text on a separate
  page/module with no password check at all — a known bypass route for any
  chapter that's supposedly locked, not yet closed.

## Batch release keys (`bubble-batch`)

| Key | Role |
|-----|------|
| `batch_default_langs` | JSON array, e.g. `["cn", "tc", "en"]`; used when LANG is omitted or `all` |
| `batch_book_ads` | Footer text for protected per-chapter PDFs (`--ads`) |
| `batch_output_dir` | Collect directory (default `books`) |
| `batch_cover_style` | Cover build style: `circle`, `square`, `none` |
| `batch_chapter_style` | Style for `--chapters` per-chapter PDFs |
| `batch_optimize_pdf` | Default `false`; use `--optimize-pdf` to enable (or `--no-optimize-pdf` to force off) |
| `batch_optimize_pdf_quality` | `screen`, `ebook`, `printer`, `prepress` (default `ebook`) |

Example:

```json
{
  "batch_default_langs": ["cn", "tc", "en"],
  "batch_book_ads": "My Book Title — Author Name",
  "batch_chapter_style": "square"
}
```

## CLI vs config

Command-line flags always override `peanut.config` for the same setting (e.g. `--lang`, `--style`, `--template`, `--main-font`, `--chapter-opener-size`).

## Internationalization Configuration (`i18n.json` / `peanut.i18n.json`)

Authors can customize cross-reference labels, chapter title number formats, and EPUB frontmatter chunking rules per project by placing an `i18n.json` or `peanut.i18n.json` file in their book project root directory.

### Override Cascade

1. **System Defaults**: Built-in default rules (`scripts/i18n.json`).
2. **Project-Local Overrides**: Project-level `i18n.json` or `peanut.i18n.json` entries are deep-merged over system defaults.

### Configuration Schema

- `frontmatter_categories`: Maps section categories (`copyright`, `preface`, `foreword`, `appendix`, `about`) to keywords for EPUB XHTML chunking (`copyright.xhtml`, `preface.xhtml`, `ch001.xhtml` ... `ch019.xhtml`).
- `languages`: Language-specific settings for `en`, `zh-hans`, `zh-hant`, etc.
  - `prefix_names`: Display labels for `@fig:...`, `@tbl:...`, `@code:...`, `@sec:...`.
  - `chap_num_format`: Template string for chapter references (e.g. `第 {num} 章` or `Chapter {num}`).
  - `chapter_patterns`: Lua regex patterns for matching chapter headings.

