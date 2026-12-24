# Usage

This page covers basic usage patterns for Apex.

## Command Line

### Basic Conversion

Convert a Markdown file to HTML:

```bash
apex input.md > output.html
```

### Reading from stdin

```bash
cat document.md | apex > output.html
```

Or:

```bash
echo "# Hello" | apex
```

### Preprocessing with md-fixup

For cleaning up Markdown before processing, you can pipe through [md-fixup](https://github.com/ttscoff/md-fixup):

```bash
md-fixup input.md | apex > output.html
```

md-fixup can fix common Markdown issues and apply search-and-replace transformations before Apex processes the document.

### Writing to a File

```bash
apex input.md -o output.html
```

## Processor Modes

Specify a processor mode with `--mode`:

```bash
# Unified mode (default - all features)
apex document.md

# GFM mode
apex --mode gfm document.md

# Kramdown mode
apex --mode kramdown document.md

# MultiMarkdown mode
apex --mode mmd document.md

# CommonMark mode
apex --mode commonmark document.md
```

See [Modes](Modes) for details on what each mode supports.

## Output Options

### Standalone HTML Document

Generate a complete HTML document with `<html>`, `<head>`, and `<body>` tags:

```bash
apex document.md --standalone
```

### With Custom Title

```bash
apex document.md --standalone --title "My Document"
```

### With Stylesheet

```bash
apex document.md --standalone --style styles.css --title "My Document"
```

### Pretty-Printed HTML

Format HTML with indentation and whitespace:

```bash
apex document.md --pretty
```

### Rich Text Format

Write a complete RTF document with Apex’s native writer:

```bash
apex document.md -t rtf -o document.rtf
```

The `.rtf` file opens in TextEdit, Word, and similar apps. See [Generating RTF](Generating-RTF) for clipboard notes and image embedding.

## Header IDs

### Default Behavior

By default, Apex generates header IDs automatically using GFM rules:

```markdown
# My Header
```

Becomes:

```html
<h1 id="my-header">My Header</h1>
```

### Different ID Formats

```bash
# GFM format (default)
apex document.md --id-format gfm

# MultiMarkdown format
apex document.md --id-format mmd

# Kramdown format
apex document.md --id-format kramdown
```

### Disable Header IDs

```bash
apex document.md --no-ids
```

### Use Anchor Tags

Generate `<a>` anchor tags instead of `id` attributes:

```bash
apex document.md --header-anchors
```

See [Header IDs](Header-IDs) for complete details.

## Tables

### Standard Tables

```markdown
| Header 1 | Header 2 |
| -------- | -------- |
| Cell 1   | Cell 2   |
```

### Relaxed Tables

In unified and kramdown modes, relaxed tables are enabled by default:

```markdown
one | two
1 | 2
```

No separator row required! To disable:

```bash
apex document.md --no-relaxed-tables
```

## Critic Markup

### Review Mode (Default)

Show all changes with HTML markup:

```bash
apex document.md
```

### Accept All Changes

Apply all additions, remove all deletions:

```bash
apex document.md --accept
```

### Reject All Changes

Revert all changes, keep original text:

```bash
apex document.md --reject
```

## Feature Flags

Disable specific features:

```bash
# Disable tables
apex document.md --no-tables

# Disable footnotes
apex document.md --no-footnotes

# Disable smart typography
apex document.md --no-smart

# Disable math
apex document.md --no-math
```

## Configuration

Apex settings can be controlled from three places:

- Per-document metadata (YAML/MultiMarkdown/Pandoc front matter in the document itself)
- External metadata files passed with `--meta-file`
- A global configuration file at `$XDG_CONFIG_HOME/apex/config.yml` (or `~/.config/apex/config.yml` when `XDG_CONFIG_HOME` is not set)

If you do not pass `--meta-file`, Apex will automatically load `config.yml` from the XDG or `~/.config` path when it exists, as if you had passed it via `--meta-file`. See [Configuration](Configuration) for a complete list of available keys, example config files, and details on precedence between config files, document metadata, and command-line flags.

## Examples

### Blog Post

```bash
apex post.md --standalone --title "My Blog Post" --style blog.css > post.html
```

### Documentation

```bash
apex document.md --pretty --standalone --title "Documentation" > docs.html
```

### GitHub-Compatible

```bash
apex --mode gfm document.md > output.html
```

### Rich Text Format

```bash
apex document.md -t rtf -o document.rtf
```

## Programmatic Usage

For using Apex in your own applications, see the [C API](C-API) documentation.

For Xcode integration, see [Xcode Integration](Xcode-Integration).
