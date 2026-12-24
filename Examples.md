# Examples

Practical examples of using Apex for common tasks.

## Basic Conversion

### Simple Markdown to HTML

```bash
apex document.md > output.html
```

### From stdin

```bash
echo "# Hello World" | apex
```

### Markdown to RTF

```bash
apex document.md -t rtf -o document.rtf
```

See [Generating RTF](Generating-RTF) for clipboard notes and image embedding.

## Blog Post Generation

Generate a complete blog post with custom styling:

```bash
apex post.md \
  --standalone \
  --title "My Blog Post" \
  --style blog.css \
  --pretty \
  -o post.html
```

## Documentation Site

Create documentation with table of contents:

```markdown
<!--TOC-->

# Introduction
...

# Getting Started
...

# API Reference
...
```

```bash
apex docs.md --standalone --title "Documentation" --pretty
```

## GitHub-Compatible README

Convert README for GitHub preview:

```bash
apex README.md --mode gfm --pretty > README.html
```

## Review Document with Critic Markup

**Draft with changes:**
```markdown
# Document

This is {++new text++} and {--old text--}.

{~~old~>new~~} substitution.
```

**Review mode (show all changes):**
```bash
apex draft.md > review.html
```

**Accept all changes (final version):**
```bash
apex draft.md --accept > final.html
```

**Reject all changes (original):**
```bash
apex draft.md --reject > original.html
```

## Wiki-Style Documentation

Using wiki links and relaxed tables (requires `--wikilinks` flag):

```markdown
# Wiki Documentation

See [[Getting Started]] for details.

## Data Table

one | two | three
1 | 2 | 3
4 | 5 | 6
```

```bash
apex wiki.md --mode unified --wikilinks --pretty
```

## Math Document

Document with mathematical equations:

```markdown
# Math Examples

Inline: $E = mc^2$

Display:
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

```bash
apex math.md --standalone --title "Math Examples"
```

## Image Captions and Figures

In unified and MultiMarkdown modes, Apex can automatically convert images with titles or alt text into semantic `<figure>` elements with `<figcaption>` captions. This is enabled by default via the `--image-captions` feature.

**Input (`images.md`):**

```markdown
# Image Examples

![Alt only](images/photo.png)

![With title](images/figure.png "Figure caption")

![](images/plain.png)
```

**Command (unified mode, default):**

```bash
apex images.md --standalone --title "Images" --pretty
```

**Output (simplified):**

```html
<h1>Image Examples</h1>
<figure><img src="images/photo.png" alt="Alt only"><figcaption>Alt only</figcaption></figure>
<figure><img src="images/figure.png" alt="With title" title="Figure caption"><figcaption>Figure caption</figcaption></figure>
<img src="images/plain.png" alt="">
```

To **disable** automatic image captions in unified or MultiMarkdown mode:

```bash
apex images.md --mode unified --no-image-captions
```

To **enable** image captions in modes where they are off by default (e.g. GFM):

```bash
apex images.md --mode gfm --image-captions
```

## MultiMarkdown Document

Using metadata and variables:

```markdown
---
title: Report
author: John Doe
date: 2025-12-06
---

# [%title]

By [%author] on [%date]

Content here...
```

See [Metadata Transforms](Metadata-Transforms) for information on transforming metadata values with `[%key:transform]` syntax.

```bash
apex report.md --mode mmd --standalone
```

## Kramdown Document

With IAL attributes and relaxed tables:

```markdown
# Header {: #custom-id .class}

one | two
1 | 2
```

```bash
apex doc.md --mode kramdown --pretty
```

## C Program Example

```c
#include <apex/apex.h>
#include <stdio.h>
#include <string.h>

int main() {
    const char *markdown =
        "# Hello\n\n"
        "This is **bold** and a [[WikiLink]].\n\n"
        "Math: $E = mc^2$\n";

    apex_options opts = apex_options_default();
    opts.pretty = true;

    char *html = apex_markdown_to_html(markdown, strlen(markdown), &opts);

    if (html) {
        printf("%s\n", html);
        apex_free_string(html);
        return 0;
    }

    return 1;
}
```

## Objective-C Example

```objective-c
#import "NSString+Apex.h"

- (NSString *)convertMarkdownToHTML:(NSString *)markdown {
    return [NSString convertWithApex:markdown];
}

- (NSString *)convertWithGFM:(NSString *)markdown {
    return [NSString convertWithApex:markdown mode:@"gfm"];
}
```

## Batch Processing

Process multiple files:

```bash
for file in *.md; do
    apex "$file" -o "${file%.md}.html"
done
```

## Pipeline Example

Combine with other tools:

```bash
# Preprocess with sed, then convert
sed 's/OLD/NEW/g' input.md | apex > output.html

# Convert and post-process
apex input.md | sed 's/<h1>/<h1 class="title">/g' > output.html
```

## Related

- [Usage](Usage) - More usage patterns
- [Syntax](Syntax) - Syntax examples
- [Command Line Options](Command-Line-Options) - All available options
- [Generating RTF](Generating-RTF) - Native Rich Text Format output

