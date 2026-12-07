# Review samples (`bubble-sample`)

Send a publisher, reviewer or translator a few chapters instead of the whole book:
`bubble-sample` cuts them out of a finished book PDF, stamps a watermark and encrypts the file.
Nothing is rebuilt; the sample keeps the book's page numbers, its full table of contents and
the bookmarks of every page it includes.

```bash
bubble-sample 3,9 --for "Acme Press"
```

```text
Sample from books/book_square.pdf (412 pages):
  pp. 1-16  front matter (cover, preface, contents ...)
  pp. 17-18  PART I - Foundations (opener)
  pp. 61-88  Chapter 3: Linear Maps
  pp. 201-202  PART II - Learning (opener)
  pp. 239-266  Chapter 9: Optimization
  pp. 406-406  About the author
  pp. 407-411  Index
  pp. 412-412  Back Cover

✓ books/book_square_sample_Acme_Press.pdf  (83 pages)
  Open password (send separately): 7xKpQ2mWfTc9
  Owner password (keep):           04d1...
```

## What goes in

Pages come from the PDF's bookmarks, so build the book first (`bubble-build`).

- **Front matter**: every page before the first part or chapter (cover, copyright, preface,
  foreword, contents). `--no-front` leaves it out.
- **Each chosen chapter**, from its bookmark to the next part, chapter or appendix bookmark.
- **The part opener** of each chosen chapter, once per part. `--no-parts` leaves them out.
- **Back matter**: top-level bookmarks matching `--back` (default: about the author, the index, back cover,
  and their Chinese titles). `--back ''` leaves it out.

Chapters are bookmarks titled `Chapter N…` or `第N章…`; parts are `Part…`/`PART…` or `第…部分`.
`--list` prints the page plan without writing anything.

## Protection

| Option | Effect |
|--------|--------|
| (default) | AES-256 encrypted with no open password: the PDF opens freely, but copying, text extraction, editing and page assembly are disallowed. The owner password that lifts them is random and only printed. |
| `--password TEXT` | Also require a password to open. `--password` alone generates a random one and prints it. |
| `--print none\|low\|full` | Printing the reader may do (default `low`). |
| `--for NAME` | Watermark `Review copy for NAME only - not for distribution` on every page; also names the output file. |
| `--watermark TEXT` | Any other watermark text (Helvetica: ASCII only). `--no-watermark` for none. |
| `--flat [DPI]` | Flatten every page into one image (default 200 dpi), the watermark baked in: no text layer is left to copy, search or strip. Pages keep their size and the bookmarks still work. |
| `--flat-colors N` | Palette of the flattened pages (default 32 colours, about 130 KB per page; a 150-page sample is about 22 MB). `0` = full-colour JPEG (`--flat-quality`, default 80), about twice the size. |
| `--no-encrypt` | Plain PDF: no password and no restrictions (still watermarked if asked). |

Copy and print restrictions are honoured by PDF readers, not enforced by the cipher; a determined
reader can strip them. `--flat` plus the watermark is what actually keeps the text from being
reused. Send a password in a different message from the PDF.

To mail a flattened sample:

```bash
bubble-sample 3,9 --for "Acme Press" --flat
```

`--flat` renders with `pdftoppm` (poppler-utils), in parallel; 150 pages take about a minute.
`--rasterize` is an alias of `--flat`.

## Other options

- `-s/--style circle|square|none`: cut from `books/book_<style>.pdf` (the `bubble-build --style` output).
- `-i/--input PDF`: book PDF (default `books/book_<chapter_style>.pdf`, then `book_square.pdf`,
  `book_none.pdf`, `book.pdf`, in `books/` and the project root).
- `-o/--output PDF`: default `<input stem>_sample[_<for>].pdf` next to the input.
- `--watermark-size` (22), `--watermark-opacity` (0.12).

Chapter lists accept ranges: `bubble-sample 1-3,8`.
