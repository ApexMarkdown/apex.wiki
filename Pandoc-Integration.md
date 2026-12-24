# Integrating with Pandoc

Apex focuses on producing high‑quality HTML (and now **native RTF** via
`-t rtf`). For other publishing targets like DOCX, PDF, OPML, ODT, and more, you
can combine Apex with [Pandoc](https://pandoc.org) by piping Apex’s HTML output
into Pandoc.

For RTF specifically, prefer Apex’s built-in writer. See [Generating RTF](Generating-RTF):

```bash
apex input.md -t rtf -o output.rtf
```

Use Pandoc when you need formats Apex does not emit natively (DOCX, PDF, etc.):

```bash
apex input.md --standalone | pandoc -f html -t FORMAT -o output.FILE
```

- `--standalone` tells Apex to generate a full HTML5 document (`<html>`, `<head>`, `<body>`).
- `-f html` tells Pandoc to read HTML.
- `-t FORMAT` and `-o output.FILE` select Pandoc’s output format and destination file.

Pandoc must be installed separately (`brew install pandoc` on macOS, or your platform’s package manager).

---

## Converting to DOCX

Use Pandoc’s DOCX writer to produce Word documents from Apex HTML output:

```bash
apex input.md --standalone \
  | pandoc -f html -t docx -o output.docx
```

You can also write the HTML to a file first:

```bash
apex input.md --standalone -o output.html
pandoc -f html -t docx output.html -o output.docx
```

To set the document title from Apex:

```bash
apex input.md --standalone --title "My Document" \
  | pandoc -f html -t docx -o output.docx
```

Pandoc will use the `<title>` element from the HTML when available.

---

## Converting to PDF

You can generate PDFs by letting Pandoc handle the PDF engine (usually via LaTeX or a PDF HTML engine, depending on your Pandoc setup):

```bash
apex input.md --standalone \
  | pandoc -f html -t pdf -o output.pdf
```

With an explicit title:

```bash
apex input.md --standalone --title "My PDF Document" \
  | pandoc -f html -t pdf -o output.pdf
```

If you prefer an intermediate HTML file:

```bash
apex input.md --standalone -o output.html
pandoc -f html -t pdf output.html -o output.pdf
```

---

## Including a CSS Stylesheet

Apex can link or embed a CSS stylesheet in the generated HTML. Pandoc will respect this styling when converting formats that support it (especially PDF via HTML engines, and some DOCX templates).

### Linking an external stylesheet

```bash
apex input.md --standalone --style styles.css \
  | pandoc -f html -t pdf -o output.pdf
```

This produces HTML with:

```html
<link rel="stylesheet" href="styles.css">
```

Pandoc uses this when rendering HTML‑based outputs.

### Embedding CSS into the HTML

To avoid external file dependencies, embed CSS directly:

```bash
apex input.md --standalone --style styles.css --embed-css \
  | pandoc -f html -t pdf -o output.pdf
```

This inlines `styles.css` into a `<style>` block in the HTML `<head>`, which is convenient for sharing a single self‑contained document pipeline.

---

## Using Metadata and Title

Apex supports metadata via YAML front matter, external metadata files, and `--meta` CLI flags. This metadata can influence both Apex output and what Pandoc sees.

### YAML front matter

In your Markdown:

```yaml
---
title: My Research Paper
author: Jane Example
date: 2024-01-01
---
```

Then:

```bash
apex input.md --standalone \
  | pandoc -f html -t docx -o output.docx
```

Apex will turn this into appropriate HTML metadata (including `<title>`), which Pandoc can map into the target format’s title and author fields.

### External metadata file

You can load shared metadata for multiple documents:

```yaml
# meta.yml
title: Shared Title
author: Team Apex
```

```bash
apex input.md --standalone --meta-file meta.yml \
  | pandoc -f html -t pdf -o output.pdf
```

### Inline CLI metadata

You can set or override metadata from the command line:

```bash
apex input.md --standalone \
  | pandoc -f html -t docx -o output.docx \
      --metadata=author="Your Name" \
      --metadata=subject="Project Report"
```

This lets you mix Apex’s metadata (front matter, `--meta-file`) with Pandoc’s own metadata flags.

---

## Other Useful Formats

The same pattern works for many other Pandoc targets:

- RTF — prefer Apex native output: `apex input.md -t rtf -o output.rtf`.
  Pandoc remains available if you need its RTF dialect specifically:

  ```bash
  apex input.md --standalone \
    | pandoc -f html -t rtf -o output.rtf
  ```

- OPML (outline)

  ```bash
  apex input.md --standalone \
    | pandoc -f html -t opml -o output.opml
  ```

- ODT (LibreOffice/OpenOffice)

  ```bash
  apex input.md --standalone \
    | pandoc -f html -t odt -o output.odt
  ```

- EPUB

  ```bash
  apex input.md --standalone \
    | pandoc -f html -t epub -o output.epub
  ```

---

## Preprocessing with md-fixup

For a complete pipeline, you can preprocess your Markdown with [md-fixup](https://github.com/ttscoff/md-fixup) before passing it to Apex:

```bash
md-fixup input.md | apex --standalone | pandoc -f html -t docx -o output.docx
```

md-fixup can fix common Markdown issues and apply search-and-replace transformations before Apex processes the document. See [Usage](Usage#preprocessing-with-md-fixup) for more details.

---

By combining Apex and Pandoc, you can keep Apex focused on Markdown parsing and HTML generation while Pandoc handles the heavy lifting for complex document formats.


