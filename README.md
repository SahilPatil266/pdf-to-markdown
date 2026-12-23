# pdf-to-markdown

Turns the text of a PDF into clean, readable Markdown, with one Python script and one dependency.

- **Same input, same output.** It uses no AI or ML (PyMuPDF's optional layout model is bypassed), so the same PDF gives
  the same Markdown on any machine.
- **Works on any kind of document.** Every rule is about layout (font size, weight, alignment, gaps, drawn lines), not
  about a document type.
- **Fast.** Typically well under a second per document.

It has been tested on invoices, bank statements, forms, CVs, two-column papers, reports and a 33-page font manual.

## Example

A PDF page with a title, a list and a ruled table becomes:

```markdown
# Quarterly Report

This is body text on the first page of the report.

- First point
- Second point

| Item | Qty | Price |
| --- | --- | --- |
| Widget | 2 | $10.00 |
| Gadget | 1 | $25.00 |
```

## Install

You need Python 3.10 or later.

```bash
git clone https://github.com/SahilPatil266/pdf-to-markdown.git
cd pdf-to-markdown
pip install -r requirements.txt
```

## Use

```bash
python pdf_to_markdown.py input.pdf                # writes input.md
python pdf_to_markdown.py input.pdf -o out.md --pages 1-5 --page-breaks
python pdf_to_markdown.py pdfs/ -o md/             # whole folder
```

| Option | What it does |
|---|---|
| `-o`, `--output` | Output file, or output folder when the input is a folder |
| `--pages` | Pages to convert, such as `1-5,8,10-` |
| `--page-breaks` | Add a divider between pages |
| `--no-tables` | Turn off detection of tables drawn with lines |
| `--password` | Password for an encrypted PDF |

An existing output file with the same name is overwritten. If any file fails, the others are still converted and the exit
code is 1.

## What it handles

| Content | Result |
|---|---|
| Headings | `#` to `####`, from font size and weight |
| Paragraphs | Wrapped lines joined and hyphenated words repaired |
| Bold and italic | Kept |
| Bullet and numbered lists | Markdown lists |
| Tables, with or without lines | Markdown tables, joined when they continue on the next page |
| Label and value rows | `- **Label:** value` |
| Checkboxes | `[x]` and `[ ]` |
| Addresses | Line breaks kept |
| Monospace text | Code blocks |
| Repeated headers, footers and page numbers | Removed |
| Two-column pages | Read one column at a time |

## Limitations

- Scanned (image-only) PDFs have no text layer and need OCR first. The output file will contain a note saying so.
- Images are ignored, and so is rotated or vertical text.
- Pages with three or more columns of prose are not specifically supported.
- Folder mode does not look inside subfolders.
- The rules make judgements from layout, so check the result when accuracy matters, especially complex tables.
- There is no automated test suite yet.

The script depends on [PyMuPDF](https://pymupdf.readthedocs.io/), which is available under the AGPL 3.0 or a commercial
licence. Check that this suits you before using it in your own product.
