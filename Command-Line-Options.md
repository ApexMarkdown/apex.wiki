# Command Line Options

Complete reference for all Apex command-line flags.

## Basic Options

### `-h, --help`

Display help message and exit.

```bash
apex --help
```

### `-v, --version`

Display version information and exit.

```bash
apex --version
```

### `-m, --mode MODE`

Set processor mode. See [Modes](Modes) for details.

**Values:**
- `commonmark` - Pure CommonMark specification
- `gfm` - GitHub Flavored Markdown
- `mmd` or `multimarkdown` - MultiMarkdown compatibility
- `kramdown` - Kramdown compatibility
- `unified` - All features enabled (default)

**Example:**
```bash
apex --mode gfm document.md
```

### `-o, --output FILE`

Write output to a file instead of stdout.

```bash
apex document.md -o output.html
```

## Output Options

### `-s, --standalone`

Generate a complete HTML document with `<html>`, `<head>`, and `<body>` tags.

```bash
apex document.md --standalone
```

### `--style FILE`

Link to a CSS file in the document head. Requires `--standalone`.

```bash
apex document.md --standalone --style styles.css
```

### `--title TITLE`

Set the document title. Requires `--standalone`. Default is "Document".

```bash
apex document.md --standalone --title "My Document"
```

### `--pretty`

Pretty-print HTML with indentation and whitespace.

```bash
apex document.md --pretty
```

## Header ID Options

### `--id-format FORMAT`

Set header ID generation format. See [Header IDs](Header-IDs) for details.

**Values:**
- `gfm` - GitHub Flavored Markdown format (default)
- `mmd` - MultiMarkdown format
- `kramdown` - Kramdown format

**Note:** Modes automatically set the format. This option is useful to override in unified mode.

```bash
apex document.md --id-format mmd
```

### `--no-ids`

Disable automatic header ID generation.

```bash
apex document.md --no-ids
```

### `--header-anchors`

Generate `<a>` anchor tags instead of `id` attributes on headers.

```bash
apex document.md --header-anchors
```

**Output:**
```html
<!-- Default -->
<h1 id="my-header">My Header</h1>

<!-- With --header-anchors -->
<h1><a id="my-header" href="#my-header">My Header</a></h1>
```

## Table Options

### `--relaxed-tables`

Enable relaxed table parsing (tables without separator rows). Default in unified and kramdown modes.

```bash
apex document.md --relaxed-tables
```

### `--no-relaxed-tables`

Disable relaxed table parsing.

```bash
apex document.md --no-relaxed-tables
```

### `--no-tables`

Disable table support entirely.

```bash
apex document.md --no-tables
```

## List Options

### `--[no-]alpha-lists`

Control support for alphabetic list markers (a., b., c. and A., B., C.).

**Default behavior by mode:**
- **Enabled** in: unified
- **Disabled** in: commonmark, gfm, mmd, kramdown

Alpha lists are automatically converted to HTML with `style="list-style-type: lower-alpha"` or `style="list-style-type: upper-alpha"`.

**Examples:**
```bash
# Enable alpha lists in GFM mode
apex document.md --mode gfm --alpha-lists

# Disable alpha lists in unified mode
apex document.md --mode unified --no-alpha-lists
```

**Input:**
```markdown
a. First item
b. Second item
c. Third item

A. Uppercase item
B. Another uppercase
```

**Output:**
```html
<ol style="list-style-type: lower-alpha">
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ol>

<ol style="list-style-type: upper-alpha">
  <li>Uppercase item</li>
  <li>Another uppercase</li>
</ol>
```

### `--[no-]mixed-lists`

Control whether different list marker types can be mixed at the same indentation level.

**Default behavior by mode:**
- **Enabled** in: unified, multimarkdown
- **Disabled** in: commonmark, gfm, kramdown

When enabled, mixed markers inherit the type from the first item in the list.

**Examples:**
```bash
# Enable mixed lists in GFM mode
apex document.md --mode gfm --mixed-lists

# Disable mixed lists in unified mode
apex document.md --mode unified --no-mixed-lists
```

**Input with mixed-lists enabled:**
```markdown
1. First numbered item
* Second item (becomes numbered)
* Third item (becomes numbered)
```

**Output:**
```html
<ol>
  <li>First numbered item</li>
  <li>Second item (becomes numbered)</li>
  <li>Third item (becomes numbered)</li>
</ol>
```

## Feature Flags

### `--no-footnotes`

Disable footnote support.

```bash
apex document.md --no-footnotes
```

### `--no-smart`

Disable smart typography (smart quotes, dashes, ellipsis).

```bash
apex document.md --no-smart
```

### `--no-math`

Disable math support.

```bash
apex document.md --no-math
```

### `--[no-]autolink`

Control automatic linking of URLs and email addresses.

**Default behavior by mode:**
- **Enabled** in: GFM, MultiMarkdown, Kramdown, unified
- **Disabled** in: CommonMark

**What gets autolinked:**
- Angle-bracket URLs: `<https://example.com>`, `<http://example.com>`, `<mailto:user@example.com>`
- Bare URLs: `https://example.com`, `http://example.com`
- Email addresses: `user@example.com`

**Important:** Autolinks are **not** processed inside code spans (`` `code` ``) or code blocks (``` ``` ```).

**Examples:**
```bash
# Enable autolinking in CommonMark mode
apex document.md --mode commonmark --autolink

# Disable autolinking in unified mode
apex document.md --mode unified --no-autolink
```

**Input:**
```markdown
Visit https://example.com or contact me@example.com.
See `<https://example.com>` in code.
```

**Output with autolink enabled:**
```html
<p>Visit <a href="https://example.com">https://example.com</a> or contact <a href="me@example.com">me@example.com</a>.</p>
<p>See <code>&lt;https://example.com&gt;</code> in code.</p>
```

**Output with autolink disabled:**
```html
<p>Visit https://example.com or contact me@example.com.</p>
<p>See <code>&lt;https://example.com&gt;</code> in code.</p>
```

### `--obfuscate-emails`

Obfuscate email links (including autolinked emails) by hex-encoding both the `mailto:` href and the visible address. Useful to deter scraping.

**Default:** Off (emails are plain `mailto:` links)

```bash
# Encode all mailto links in the output
apex document.md --obfuscate-emails
```

**Output:**
```html
<a href="&#x6D;&#x61;&#x69;&#x6C;&#x74;&#x6F;&#x3A;&#x6D;&#x65;&#x40;&#x65;&#x78;&#x61;&#x6D;&#x70;&#x6C;&#x65;&#x2E;&#x63;&#x6F;&#x6D;">
&#x6D;&#x65;&#x40;&#x65;&#x78;&#x61;&#x6D;&#x70;&#x6C;&#x65;&#x2E;&#x63;&#x6F;&#x6D;
</a>
```

### `--enable-includes`

Enable file inclusion features.

```bash
apex document.md --enable-includes
```

## Image Embedding

### `--embed-images`

Embed local images as base64 data URLs in HTML output.

**Behavior:**
- Only **local images** (file paths) are embedded
- **Remote images** (http://, https://, //) are **not** processed and remain as URLs
- Images are read from the filesystem and encoded as base64
- Relative paths are resolved using the base directory (see `--base-dir`)
- Images that are already data URLs are not processed again
- If an image file doesn't exist, the original path is preserved

**Supported image formats:**
- JPEG (`.jpg`, `.jpeg`)
- PNG (`.png`)
- GIF (`.gif`)
- WebP (`.webp`)
- SVG (`.svg`)
- BMP (`.bmp`)
- ICO (`.ico`)

**Examples:**
```bash
# Embed local images
apex document.md --embed-images

# Embed images with custom base directory
apex document.md --embed-images --base-dir /path/to/images
```

**Input:**
```markdown
![Local Image](images/photo.png)
![Remote Image](https://example.com/image.jpg)
![Already Embedded](data:image/png;base64,iVBORw0KGgo...)
```

**Output with `--embed-images`:**
```html
<img src="data:image/png;base64,iVBORw0KGgo..." alt="Local Image">
<img src="https://example.com/image.jpg" alt="Remote Image">
<img src="data:image/png;base64,iVBORw0KGgo..." alt="Already Embedded">
```

## Path Resolution

### `--base-dir DIR`

Set the base directory for resolving relative paths.

**Used for:**
- Image embedding (with `--embed-images`)
- File includes/transclusions
- Resolving relative paths when reading from stdin
- Resolving relative paths when the working directory differs from the document location

**Behavior:**
- If not specified and reading from a **file**, the base directory is automatically set to the input file's directory
- When reading from **stdin**, this flag must be used to resolve relative paths
- Absolute paths are not affected by this setting
- Relative paths are resolved by combining the base directory with the relative path

**Examples:**
```bash
# Read from file (base directory auto-set to file's directory)
apex document.md --embed-images

# Read from stdin with base directory
cat document.md | apex --base-dir /path/to/document --embed-images

# Override auto-detected base directory
apex document.md --base-dir /custom/path --embed-images

# Use for includes
apex document.md --base-dir /path/to/project --enable-includes
```

**Input (reading from stdin):**
```markdown
![Image](images/photo.png)
```

**Without `--base-dir`:**
```html
<!-- Image not found, path preserved -->
<img src="images/photo.png" alt="Image">
```

**With `--base-dir /path/to/document`:**
```html
<!-- Image found at /path/to/document/images/photo.png and embedded -->
<img src="data:image/png;base64,..." alt="Image">
```


### `--[no-]transforms`

Control metadata variable transforms. Enables `[%key:transform]` syntax for transforming metadata values.

**Default behavior by mode:**
- **Enabled** in: unified (default)
- **Disabled** in: commonmark, gfm, mmd, kramdown

**Examples:**
```bash
# Enable transforms in GFM mode
apex document.md --mode gfm --transforms

# Disable transforms in unified mode
apex document.md --mode unified --no-transforms
```

**Input:**
```markdown
---
title: hello world
---

# [%title:upper]
```

**Output with transforms enabled:**
```html
<h1>HELLO WORLD</h1>
```

**Output with transforms disabled:**
```html
<h1>[%title:upper]</h1>
```

For complete documentation of available transforms, see [Metadata Transforms](Metadata-Transforms).

### `--hardbreaks`

Treat newlines as hard breaks (GFM style). Newlines become `<br>` tags.

```bash
apex document.md --hardbreaks
```

### `--[no-]sup-sub`

Control MultiMarkdown-style superscript and subscript syntax.

**Syntax:**
- The `^` character creates superscript for the text immediately following it. The superscript stops at the first space, punctuation, or newline.
- The `~` character creates subscript when used **within a word/identifier** with paired tildes (e.g., `H~2~O` creates H₂O). When tildes are at word boundaries (e.g., `~text~`), they create underline instead.

**Important:** Subscript uses **paired tildes within word boundaries**. The tildes must be part of a word/identifier (alphanumeric characters) to create subscript. Tildes at word boundaries create underline.

**Default behavior by mode:**
- **Enabled** in: unified, multimarkdown
- **Disabled** in: commonmark, gfm, kramdown

**Examples:**
```bash
# Enable sup/sub in GFM mode
apex document.md --mode gfm --sup-sub

# Disable sup/sub in unified mode
apex document.md --mode unified --no-sup-sub
```

**Input:**
```markdown
Water: H~2~O          # Subscript (tildes within word)
Area: m^2              # Superscript
Formula: E = mc^2      # Superscript
Chemical: H~2~SO~4~    # Multiple subscripts within word
~h2o~                  # Underline (tildes at word boundaries)
```

**Output:**
```html
<p>Water: H<sub>2</sub>O</p>
<p>Area: m<sup>2</sup></p>
<p>Formula: E = mc<sup>2</sup></p>
<p>Chemical: H<sub>2</sub>SO<sub>4</sub></p>
<p><u>h2o</u></p>
```

### `--[no-]unsafe`

Control whether raw HTML is allowed in output.

**Default behavior by mode:**
- **Enabled** in: unified, multimarkdown, kramdown
- **Disabled** in: commonmark, gfm

When disabled, HTML tags are escaped or removed for security (GFM tag filter).

**Examples:**
```bash
# Enable raw HTML in GFM mode
apex document.md --mode gfm --unsafe

# Disable raw HTML in unified mode
apex document.md --mode unified --no-unsafe
```

**Input:**
```markdown
<div class="custom">Custom HTML</div>
```

**Output with unsafe enabled:**
```html
<div class="custom">Custom HTML</div>
```

**Output with unsafe disabled (GFM mode):**
```html
<p>&lt;div class="custom"&gt;Custom HTML&lt;/div&gt;</p>
```

### `--[no-]wikilinks`

Control wiki link syntax (`[[PageName]]`).

**Default:** Disabled in all modes

Wiki links must be explicitly enabled with `--wikilinks` to process `[[PageName]]`, `[[Page|Display]]`, and `[[Page#Section]]` syntax.

**Examples:**
```bash
# Enable wiki links in unified mode
apex document.md --mode unified --wikilinks

# Enable wiki links in any mode
apex document.md --mode gfm --wikilinks

# Disable wiki links (explicit)
apex document.md --no-wikilinks
```

**Input:**
```markdown
Check out [[Main Page]] for details.
Or see [[Main Page|the main page]] with custom text.
Link to [[Main Page#Section]] for a specific section.
```

**Output with wikilinks enabled:**
```html
<p>Check out <a href="Main Page">Main Page</a> for details.</p>
<p>Or see <a href="Main Page">the main page</a> with custom text.</p>
<p>Link to <a href="Main Page#Section">Main Page</a> for a specific section.</p>
```

**Output with wikilinks disabled:**
```html
<p>Check out [[Main Page]] for details.</p>
<p>Or see [[Main Page|the main page]] with custom text.</p>
<p>Link to [[Main Page#Section]] for a specific section.</p>
```

## Critic Markup Options

### `--accept`

Accept all Critic Markup changes. Applies all additions, removes all deletions, keeps substitutions.

```bash
apex document.md --accept
```

**Behavior:**
- `{++add++}` → `add` (kept)
- `{--del--}` → (removed)
- `{~~old~>new~~}` → `new` (kept)
- `{==mark==}` → `mark` (markup removed)
- `{>>comment<<}` → (removed)

### `--reject`

Reject all Critic Markup changes. Reverts all changes, keeps original text.

```bash
apex document.md --reject
```

**Behavior:**
- `{++add++}` → (removed)
- `{--del--}` → `del` (kept)
- `{~~old~>new~~}` → `old` (kept)
- `{==mark==}` → `mark` (markup removed)
- `{>>comment<<}` → (removed)

## Input/Output

### Reading from stdin

If no file is specified, Apex reads from stdin:

```bash
echo "# Hello" | apex
cat document.md | apex > output.html
```

### Writing to stdout

By default, Apex writes to stdout. Use `-o` or `>` to redirect:

```bash
apex document.md > output.html
apex document.md -o output.html
```

## Combining Options

You can combine multiple options:

```bash
# Standalone document with custom title and stylesheet, pretty-printed
apex document.md --standalone --title "Report" --style report.css --pretty

# GFM mode with no header IDs
apex --mode gfm --no-ids document.md

# Unified mode with MMD-style header IDs
apex --mode unified --id-format mmd document.md
```

## Option Precedence

Options are processed in order. Later options override earlier ones:

```bash
# This will use GFM mode (unified is default, but --mode gfm overrides)
apex document.md --mode unified --mode gfm
```

## Examples

### Blog Post

```bash
apex post.md --standalone --title "My Blog Post" --style blog.css --pretty -o post.html
```

### GitHub-Compatible Output

```bash
apex README.md --mode gfm --pretty > README.html
```

### Documentation with Custom IDs

```bash
apex docs.md --standalone --title "Documentation" --id-format mmd --pretty
```

### Review Document with Critic Markup

```bash
# Show all changes
apex draft.md

# Apply all changes (final version)
apex draft.md --accept

# Revert all changes (original version)
apex draft.md --reject
```

## Related

- [Modes](Modes) - How modes affect available options
- [Header IDs](Header-IDs) - Header ID generation options
- [Usage](Usage) - Basic usage examples

