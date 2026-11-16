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
  pp. 412-412  Back Cover

✓ books/book_square_sample_Acme_Press.pdf  (78 pages)
  Open password (send separately): 7xKpQ2mWfTc9
  Owner password (keep):           04d1...
```

## What goes in

Pages come from the PDF's bookmarks, so build the book first (`bubble-build`).

- **Front matter**: every page before the first part or chapter (cover, copyright, preface,
  foreword, contents). `--no-front` leaves it out.
- **Each chosen chapter**, from its bookmark to the next part, chapter or appendix bookmark.
- **The part opener** of each chosen chapter, once per part. `--no-parts` leaves them out.
- **Back matter**: top-level bookmarks matching `--back` (default: about the author, back cover,
  and their Chinese titles). `--back ''` leaves it out.

Chapters are bookmarks titled `Chapter N…` or `第N章…`; parts are `Part…`/`PART…` or `第…部分`.
`--list` prints the page plan without writing anything.

## Protection

| Option | Effect |
|--------|--------|
| (default) | AES-256 encryption. A random open password is printed; the owner password that lifts the restrictions is random and only printed. |
| `--password TEXT` | Choose the open password. |
| `--print none\|low\|full` | Printing the reader may do (default `low`). Copying, text extraction, editing and page assembly are always disallowed. |
| `--for NAME` | Watermark `Review copy for NAME only - not for distribution` on every page; also names the output file. |
| `--watermark TEXT` | Any other watermark text (Helvetica: ASCII only). `--no-watermark` for none. |
| `--rasterize [DPI]` | Turn pages into images first (via `bubble-protect-pdf`, default 300 dpi): no text layer to copy. The file grows 2–5×. |
| `--no-encrypt` | Plain PDF (still watermarked if asked). |

Copy and print restrictions are honoured by PDF readers, not enforced by the cipher; a determined
reader with the open password can strip them. `--rasterize` plus the watermark is the stronger
combination. Send the password in a different message from the PDF.

## Other options

- `-i/--input PDF`: book PDF (default `books/book_<chapter_style>.pdf`, then `book_square.pdf`,
  `book_none.pdf`, `book.pdf`, in `books/` and the project root).
- `-o/--output PDF`: default `<input stem>_sample[_<for>].pdf` next to the input.
- `--watermark-size` (22), `--watermark-opacity` (0.12).

Chapter lists accept ranges: `bubble-sample 1-3,8`.
