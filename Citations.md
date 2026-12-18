# Citations and Bibliography

Apex supports citations and bibliographies with multiple syntax styles and bibliography formats. Citations are processed in **MultiMarkdown** and **unified** modes.

## Quick Start

**1. Create a bibliography file:**

Create a BibTeX file (`references.bib`):
```bibtex
@article{doe99,
  author = {Doe, John},
  title = {Article Title},
  journal = {Journal Name},
  year = {1999},
  volume = {1},
  pages = {1--10}
}

@book{smith2000,
  author = {Smith, Jane},
  title = {Book Title},
  publisher = {Publisher},
  year = {2000}
}
```

**2. Add citations to your document:**

```markdown
---
bibliography: references.bib
---

See [@doe99] for details. Smith discusses this in [@smith2000].

## References

<!-- REFERENCES -->
```

**3. Process with Apex:**

```bash
apex document.md --bibliography references.bib
```

Or specify in metadata (as shown above) and just run:
```bash
apex document.md
```

## Citation Syntaxes

Apex supports three citation syntax styles, automatically detected in unified mode:

### Pandoc Syntax

Pandoc-style citations use square brackets with `@` prefix:

**Basic citation:**
```markdown
See [@doe99] for details.
```

**Multiple citations:**
```markdown
See [@doe99; @smith2000; @smith2004] for more information.
```

**Author in text:**
```markdown
@smith04 says blah.
```

**Author suppressed (year only):**
```markdown
Smith says blah [-@smith04].
```

**With locator (page numbers):**
```markdown
@smith04 [p. 33] says blah.
See @doe99, pp. 33-35 and *passim*.
```

**Output:**
```html
<p>See <span class="citation" data-cites="doe99">(Doe, John 1999)</span> for details.</p>
<p>See <span class="citation" data-cites="doe99 smith2000 smith2004">(Doe, John 1999; Smith, Jane 2000, 2004)</span> for more information.</p>
<p><span class="citation" data-cites="smith04">Smith, John (2004)</span> says blah.</p>
<p>Smith says blah <span class="citation" data-cites="smith04">(2004)</span>.</p>
```

### MultiMarkdown Syntax

MultiMarkdown-style citations use `#` prefix:

**Basic citation:**
```markdown
This is a statement[#Doe:2006].
```

**With locator:**
```markdown
This is a statement[p. 23][#Doe:2006].
```

**Empty locator:**
```markdown
This is a statement[][#Doe:2006].
```

**Inline citation:**
```markdown
As per Doe.[#John Doe. *A Totally Fake Book 1*. Vanity Press, 2006.]
```

**Output:**
```html
<p>This is a statement<span class="citation" data-cites="Doe:2006">(Doe:2006)</span>.</p>
<p>This is a statement[p. 23]<span class="citation" data-cites="Doe:2006">(Doe:2006)</span>.</p>
```

### mmark Syntax

mmark-style citations use `@` prefix (similar to Pandoc but with different conventions):

**Basic citation:**
```markdown
This references [@RFC2535].
```

**Normative citation:**
```markdown
This references [@!RFC1034] (normative).
```

**Multiple citations:**
```markdown
Multiple citations: [@RFC1034;@RFC1035].
```

**Combined reference:**
```markdown
Combined reference: [@RFC1034@STD3].
```

**Output:**
```html
<p>This references <span class="citation" data-cites="RFC2535">(RFC2535)</span>.</p>
<p>Multiple citations: <span class="citation" data-cites="RFC1034">(RFC1034)</span>;<span class="citation" data-cites="RFC1035">(RFC1035)</span>.</p>
```

## Bibliography Formats

Apex supports three bibliography formats:

### BibTeX (`.bib`)

Standard BibTeX format:

```bibtex
@article{doe99,
  author = {Doe, John},
  title = {Article Title},
  journal = {Journal Name},
  year = {1999},
  volume = {1},
  pages = {1--10}
}

@book{smith2000,
  author = {Smith, Jane},
  title = {Book Title},
  publisher = {Publisher},
  year = {2000}
}
```

### CSL JSON (`.json`)

Citation Style Language JSON format:

```json
[
  {
    "id": "doe99",
    "type": "article-journal",
    "title": "Article Title",
    "author": [
      {
        "family": "Doe",
        "given": "John"
      }
    ],
    "container-title": "Journal Name",
    "issued": {
      "date-parts": [[1999]]
    },
    "volume": "1",
    "page": "1-10"
  }
]
```

### CSL YAML (`.yml`, `.yaml`)

Citation Style Language YAML format:

```yaml
- id: doe99
  type: article-journal
  title: Article Title
  author:
    - family: Doe
      given: John
  container-title: Journal Name
  issued:
    date-parts:
      - - 1999
  volume: 1
  page: 1-10
```

## Specifying Bibliography

### Command Line

```bash
# Single file
apex document.md --bibliography references.bib

# Multiple files
apex document.md --bibliography refs1.bib --bibliography refs2.bib

# With base directory
apex document.md --bibliography refs.bib --base-dir /path/to/docs
```

### Document Metadata

**YAML front matter:**
```markdown
---
bibliography: references.bib
---

See [@doe99] for details.
```

**Multiple files:**
```markdown
---
bibliography:
  - refs1.bib
  - refs2.bib
---

See [@doe99] for details.
```

**MultiMarkdown metadata:**
```markdown
Bibliography: references.bib

See [@doe99] for details.
```

**Pandoc title block:**
```markdown
% Bibliography: references.bib

See [@doe99] for details.
```

## Bibliography Generation

Bibliography is automatically generated from all cited entries and inserted at the `<!-- REFERENCES -->` marker:

```markdown
See [@doe99] and [@smith2000] for details.

## References

<!-- REFERENCES -->
```

**Output:**
```html
<p>See <span class="citation" data-cites="doe99">(Doe, John 1999)</span> and <span class="citation" data-cites="smith2000">(Smith, Jane 2000)</span> for details.</p>

<h2>References</h2>
<div id="refs" class="references csl-bib-body">
<div id="ref-doe99" class="csl-entry">Doe, John 1999. <em>Article Title</em>. <em>Journal Name</em> 1: 1--10</div>
<div id="ref-smith2000" class="csl-entry">Smith, Jane 2000. <em>Book Title</em>. Publisher</div>
</div>
```

If no `<!-- REFERENCES -->` marker is found, the bibliography is appended to the end of the document. When the document also has footnotes, the default order is the footnotes section, then the bibliography. See [Footnotes and Bibliography Order](#footnotes-and-bibliography-order).

## Citation Options

### Link Citations

Use `--link-citations` to make citations link to their bibliography entries:

```bash
apex document.md --bibliography refs.bib --link-citations
```

**Output:**
```html
<p>See <a href="#ref-doe99" class="citation" data-cites="doe99">(Doe, John 1999)</a> for details.</p>
```

### Suppress Bibliography

Use `--no-bibliography` to suppress bibliography output while still processing citations:

```bash
apex document.md --bibliography refs.bib --no-bibliography
```

### Footnotes and Bibliography Order

By default, an automatically appended bibliography follows the footnotes section. Use `--no-footnotes-before-citations` to put the bibliography first and the footnotes after it:

```bash
apex document.md --bibliography refs.bib --no-footnotes-before-citations
```

The same setting is available in metadata:

```markdown
---
bibliography: refs.bib
footnotes-before-citations: false
---
```

This only affects automatic placement. If the document contains `<!-- REFERENCES -->`, `{backmatter}`, or `<div id="refs">`, the bibliography is still inserted there, and the footnotes section stays at the end.

### Citation Style (CSL)

Specify a Citation Style Language file to control citation and bibliography formatting:

```bash
apex document.md --bibliography refs.bib --csl apa.csl
```

CSL files can also be specified in metadata:
```markdown
---
bibliography: refs.bib
csl: apa.csl
---
```

## Mode Support

**Unified mode:**
- All citation syntaxes supported (auto-detected)
- All bibliography formats supported
- Citations enabled by default when bibliography is provided

**MultiMarkdown mode:**
- MultiMarkdown citation syntax (`[#key]`)
- All bibliography formats supported
- Citations enabled by default when bibliography is provided

**CommonMark/GFM modes:**
- Citations disabled (pure CommonMark/GFM)

**Kramdown mode:**
- Citations disabled (Kramdown uses different citation system)

## Performance

Citations are only processed when a bibliography is actually provided (via `--bibliography` flag or metadata). This ensures no performance impact when citations aren't being used.

## Related

- [Command Line Options](Command-Line-Options) - Citation-related CLI flags
- [Syntax](Syntax) - Citation syntax reference
- [Modes](Modes) - Mode-specific citation support
