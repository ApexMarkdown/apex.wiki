# Apex Wiki

![](apex-header-2-rb@2x.webp)

Welcome to the Apex documentation wiki! Apex is a unified Markdown processor that combines the best features from CommonMark, GitHub Flavored Markdown (GFM), MultiMarkdown, Kramdown, and Marked.

## Quick Links

- **[Getting Started](Getting-Started)** - Your first steps with Apex
- **[Installation](Installation)** - How to build and install Apex
- **[Building for Ubuntu 22](Building-for-Ubuntu-22)** - Docker build for an Ubuntu 22.04 binary
- **[Usage](Usage)** - Basic usage examples
- **[Syntax](Syntax)** - Complete syntax reference for unified mode
- **[Modes](Modes)** - Understanding processor modes
- **[Command Line Options](Command-Line-Options)** - All CLI flags explained
- **[Generating RTF](Generating-RTF)** - Native Rich Text Format output using `apex -t rtf`
- **[Multi-file Documents](Multi-File-Documents)** - Combining multiple files with `--combine`, `--mmd-merge`, and includes
- **[Metadata Transforms](Metadata-Transforms)** - Transform metadata values with `[%key:transform]`
- **[Integrating with Pandoc](Pandoc-Integration)** - Use Apex with Pandoc for DOCX, PDF, and more
- **[Header IDs](Header-IDs)** - How header IDs are generated
- **[C API](C-API)** - Programmatic API documentation
- **[Xcode Integration](Xcode-Integration)** - Using Apex in Xcode projects
- **[Examples](Examples)** - Practical usage examples
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Credits](Credits)** - Acknowledgments and links to related projects
- **[Plugins](Plugins)** - Plugin system, examples, and recipes
- **[Filters](Filters)** - AST filters (Pandoc-style JSON), examples, and usage

## What is Apex?

Apex is a fast, C-based Markdown processor that supports multiple compatibility modes:

- **CommonMark** - Pure CommonMark specification
- **GFM** - GitHub Flavored Markdown
- **MultiMarkdown** - MultiMarkdown compatibility
- **Kramdown** - Kramdown compatibility
- **Unified** - All features enabled (default)

## Key Features

- Multiple processor modes for compatibility
- Rich syntax extensions (tables, footnotes, math, wiki links, etc.)
- Automatic header ID generation
- Relaxed tables (no separator rows required)
- Critic Markup support
- File includes and transclusion
- Metadata blocks and variables (see [Metadata Transforms](Metadata-Transforms))
- Smart typography
- Pretty-printed HTML output
- Native Rich Text Format output (`-t rtf`)

## Quick Example

```bash
# Convert a markdown file
apex document.md > output.html

# Use unified mode (all features)
apex --mode unified document.md

# Generate standalone HTML document
apex document.md --standalone --title "My Document"

# Convert to Rich Text Format
apex document.md -t rtf -o document.rtf
```

For more information, see the [Getting Started](Getting-Started) guide.
