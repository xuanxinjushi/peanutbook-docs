# Command overview

After `pip install -e .` (or `pip install peanutbook`), every tool is available as a **`bubble-*` console script**. Run any command with `--help` where supported.

## Primary workflows

| Command | Module | Purpose |
|---------|--------|---------|
| `bubble-build` | `build_book.py` | Merge chapters → full book PDF/EPUB/DOCX/HTML |
| `bubble-render-html` | `render_html.py` | Full book → static HTML site (`book_html/`) |
| `bubble-convert` | `convert.py` | Single chapter (or all) → PDF/EPUB/DOCX |
| `bubble-batch` | `batch_build.py` | Multi-lang release orchestration → `books/` |
| `bubble-merge` | `merge_books.py` | Concatenate chapters → `book.md`, `book_zh.md`, … |
| `bubble-scaffold` | `scaffold.py` | Create new bubble-compatible repo |
| `bubble-monitor` | `monitor.py` | Watch Markdown and auto-rebuild |
| `bubble-proposal` | `proposal.py` | One-off proposal / query letter PDF |
| `bubble-paper` | `paper.py` | Academic / research paper PDF — see [Academic papers](../paper.md) |
| `bubble-bizplan` | `bizplan.py` | Build structured business plan PDF — see [Business plans](../bizplan.md) |
| `bubble-slides` | `slides.py` | Marp presentation slides → PDF/HTML/PPTX/MP4 — see [Slides & Video](../slides-and-video.md) |
| `bubble-slides-pipeline` | `slides_pipeline.py` | End-to-end notes → TTS audio → Marp images → YouTube MP4 — see [Slides & Video](../slides-and-video.md) |
| `bubble-slides-video` | `slides_video.py` | Synthesize YouTube lecture video (MP4 + chapters + subtitles) |
| `bubble-mount-all-ppt` | `mount_all_ppt.py` | Mount all chapter PPT slide decks onto the Peanutbook shelf (:1979) |

## Build pipeline helpers

| Command | Purpose |
|---------|---------|
| `bubble-gen-latex-header` | Generate LaTeX preamble from template + config |
| `bubble-gen-toc` | Table of contents generation |
| `bubble-latex-multi-pass` | Multi-pass LaTeX (index, references) |
| `bubble-process-includes` | Expand `{% include %}` in Markdown |
| `bubble-reorder-cover-preface` | Reorder cover/preface pages in PDF |
| `bubble-convert-parts` | `convert_parts_to_pdf.py` | Part opener PDFs from `partN.md` |
| `bubble-split-pdf` | Split large PDF for upload (needs qpdf) |
| `bubble-sample` | Review sample: chosen chapters + front/back matter, watermarked and encrypted — see [Review samples](sample.md) |
| `bubble-protect-pdf` | Copy/print protection (rasterizes pages) |
| `bubble-add-watermark` | Text or image watermark |

## Editorial & quality

| Command | Purpose |
|---------|---------|
| `bubble-fix-zh-period` | Chinese period normalization (`*_zh.md`) |
| `bubble-fix-zh-punct` | Chinese punctuation |
| `bubble-fix-zh-quotes` | Curly quotes → Chinese quotes |
| `bubble-single-star` | Find/fix whole-line `*emphasis*` (→ `_underscore_`) |
| `bubble-bold-headings` | Check headings for spurious bold |
| `bubble-check` | Colon-list consistency check |
| `bubble-pdfcheck` | PDF text scan for `labeleq` / `WFHLABEL` / `??` |
| `bubble-gapcheck` | PDF pages ending in a large empty band, and what the next page starts with |
| `bubble-export-songs` | `jianpu` songs → MusicXML for MuseScore |
| `bubble-count-chars` | Character counts per chapter |
| `bubble-index` | Add index terms |
| `bubble-extract-chapter-title` | Extract chapter title quote |

## Code & math in Markdown

| Command | Purpose |
|---------|---------|
| `bubble-add-code-annotations` | Code block annotations |
| `bubble-process-code-annotations` | Process annotation markers |
| `bubble-process-code-explain` | Code explanation blocks |
| `bubble-add-math-summaries` | Math summary boxes |

## Figures & covers

| Command | Purpose |
|---------|---------|
| `bubble-image` | Clean chapter PNGs (with matching `.py`) and `cover/*/out` artifacts |
| `bubble-set-image-dpi` | Set image DPI metadata |
| `bubble-convert-svg-text` | SVG foreignObject → text |
| `bubble-fix-table-width` | Table width fixes |
| `bubble-gen-cover-bg` | Generate cover background (matplotlib) |
| `bubble-p2p` | "Picture to picture" — paste a shrunk, bordered image into a corner of another image (syncs companion `_thumb.jpg`) |
| `bubble-img-file-rsync` | Sync chapter images (`chapter*/img/*`) to remote file host (e.g. 34file.com) via rsync |

## Export extras

| Command | Purpose |
|---------|---------|
| `bubble-docx-footer` | Patch Word header/footer |

## Running scripts directly

Each `bubble-*` command maps to `bubble/scripts/<name>.py` or a top-level module. Equivalent:

```bash
python -m bubble.build_book --help
python -m bubble.scripts.count_chars
```

## See also

- [Build & convert](build-convert.md)
- [Business plans](../bizplan.md)
- [HTML generation](../html-generation.md)
- [Batch release](batch-release.md)
- [Editorial tools](editorial-tools.md)
