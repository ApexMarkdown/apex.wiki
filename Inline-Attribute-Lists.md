# Inline Attribute Lists (IALs) and Attribute List Definitions (ALDs)

Inline Attribute Lists (IALs) allow you to add HTML attributes (IDs, classes, and custom key-value pairs) to Markdown elements. Attribute List Definitions (ALDs) let you define reusable attribute sets that can be referenced multiple times.

This feature is available in **Kramdown** and **unified** modes.

## Overview

IALs use the syntax `{: attributes}` (Kramdown-style) or `{#id .class}` (Pandoc-style) and can be applied to:
- **Block-level elements**: Headings, paragraphs, lists, blockquotes, code blocks, tables
- **Span-level elements**: Links, images, emphasis (italic), strong (bold), code spans

Apex supports both formats:
- **Kramdown-style**: `{: #id .class key="value"}` - requires a colon after the opening brace
- **Pandoc-style**: `{#id .class key="value"}` - no colon required

Both formats work identically. For example, `{#my-id .my-class}` is equivalent to `{:#my-id .my-class}`.

ALDs define reusable attribute sets with the syntax `{:ref-name: attributes}` and can be referenced in IALs using `{:ref-name}`.

## Block-Level IALs

For block-level elements, IALs appear on a separate line immediately after the element (no blank line).

### Paragraphs

```markdown
This is a paragraph with an ID and classes.
{: #para-id .important .note}

This is a paragraph using Pandoc-style IAL.
{#para-id-2 .important .note}

Another paragraph with custom attributes.
{: title="Important Note" lang="en"}
```

Output:
```html
<p id="para-id" class="important note">This is a paragraph with an ID and classes.</p>
<p id="para-id-2" class="important note">This is a paragraph using Pandoc-style IAL.</p>
<p title="Important Note" lang="en">Another paragraph with custom attributes.</p>
```

### Headings

Headings can have IALs on the same line or the next line:

**Same line:**
```markdown
# Heading {: #custom-id}
## Another Heading {: .highlight .large}
## Pandoc-style Heading {#pandoc-id .highlight}
```

**Next line:**
```markdown
# Heading
{: #custom-id .highlight}

# Pandoc-style Heading
{#pandoc-id-2 .highlight}

## Another Heading
{: .section-title lang="en"}
```

Output:
```html
<h1 id="custom-id">Heading</h1>
<h2 class="highlight large">Another Heading</h2>
<h2 id="pandoc-id" class="highlight">Pandoc-style Heading</h2>
<h1 id="custom-id" class="highlight">Heading</h1>
<h1 id="pandoc-id-2" class="highlight">Pandoc-style Heading</h1>
<h2 class="section-title" lang="en">Another Heading</h2>
```

### Lists

```markdown
- Item 1
- Item 2
- Item 3
{: .unordered-list .compact}

1. First
2. Second
3. Third
{: #ordered-list .numbered}
```

Output:
```html
<ul class="unordered-list compact">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
<ol id="ordered-list" class="numbered">
  <li>First</li>
  <li>Second</li>
  <li>Third</li>
</ol>
```

### Blockquotes

```markdown
> This is a quote.
{: .quote .inspirational}

> Another quote with attribution.
{: cite="https://example.com"}
```

Output:
```html
<blockquote class="quote inspirational">
  <p>This is a quote.</p>
</blockquote>
<blockquote cite="https://example.com">
  <p>Another quote with attribution.</p>
</blockquote>
```

### Tables

Tables can have IALs applied on a separate line after the table:

```markdown
| Key | Value |
| --- | :---: |
| one |   1   |
| two |   2   |
{: #data-table .striped .bordered}
```

Output:
```html
<table id="data-table" class="striped bordered">
  <!-- table content -->
</table>
```

**Pandoc table_attributes extension:**

Apex also supports Pandoc's `table_attributes` extension, which allows IAL attributes to be specified in table captions. When using Pandoc-style captions with the `: Caption` syntax, IAL attributes in the caption are extracted and applied to the table:

```markdown
| Key | Value |
| --- | :---: |
| one |   1   |
| two |   2   |

: Key value table {#table-id .testing key="value"}
```

This is equivalent to:

```markdown
| Key | Value |
| --- | :---: |
| one |   1   |
| two |   2   |
{: #table-id .testing key="value"}
```

Both Kramdown-style IALs (`{: #id .class}`) and Pandoc-style IALs without the colon (`{#id .class}`) are supported in table captions.

**Note:** The `: Caption` syntax only works when adjacent to a table to avoid conflicts with definition list syntax. See [Syntax](Syntax) for more details on table captions.

## Inline IALs

Inline IALs appear immediately after the element they apply to, within the same paragraph.

### Links

```markdown
This is a [regular link](https://example.com) without attributes.

Here's a [styled link](https://example.com){:.button} with a button class.

Here's a [Pandoc-style link](https://example.com){#link-id .button} with attributes.

You can have [multiple links](https://example.com){:.link-primary} with [different classes](https://example.com){:.link-secondary} in the same paragraph.

A link with [custom attributes](https://example.com){:rel="nofollow" title="External Link"}.
```

Output:
```html
<p>This is a <a href="https://example.com">regular link</a> without attributes.</p>
<p>Here's a <a href="https://example.com" class="button">styled link</a> with a button class.</p>
<p>Here's a <a href="https://example.com" id="link-id" class="button">Pandoc-style link</a> with attributes.</p>
<p>You can have <a href="https://example.com" class="link-primary">multiple links</a> with <a href="https://example.com" class="link-secondary">different classes</a> in the same paragraph.</p>
<p>A link with <a href="https://example.com" rel="nofollow" title="External Link">custom attributes</a>.</p>
```

### Images

```markdown
![Regular image](image.png)

![Styled image](logo.png){:.logo .centered}

![Image with ID](icon.png){:#site-icon .icon}

![Image with title](photo.jpg){:title="Photo Title" alt="Photo description"}
```

Output:
```html
<p><img src="image.png" alt="Regular image" /></p>
<p><img src="logo.png" alt="Styled image" class="logo centered" /></p>
<p><img src="icon.png" alt="Image with ID" id="site-icon" class="icon" /></p>
<p><img src="photo.jpg" alt="Image with title" title="Photo Title" alt="Photo description" /></p>
```

### MultiMarkdown-style image attributes

In **MultiMarkdown** and **unified** modes, Apex also understands
MultiMarkdown-style attributes on images, both inline and reference-style.
These attributes are parsed before the Markdown is sent to the core parser and
are applied to the resulting `<img>` element in the same way as IALs.

#### Inline images

You can place attributes directly inside the image parentheses:

```markdown
![Inline no title](/images/test-inline-1.jpg width=200)

![Inline with title](/images/test-inline-2.jpg "Falafel" width=300)

![Inline percent](/images/test-inline-3.jpg width=50%)

![Inline classes](/images/test-inline-4.jpg "Caption" class=center shadow width=250 height=60%)
```

Produces HTML equivalent to:

```html
<img src="/images/test-inline-1.jpg" alt="Inline no title" width="200">
<img src="/images/test-inline-2.jpg" alt="Inline with title" title="Falafel" width="300">
<img src="/images/test-inline-3.jpg" alt="Inline percent" style="width: 50%">
<img src="/images/test-inline-4.jpg" alt="Inline classes" class="center shadow" width="250" style="height: 60%" title="Caption">
```

#### Reference-style images

The same attribute syntax works on reference definitions:

```markdown
![Ref with attrs][ref-inline-1]

[ref-inline-1]: /images/test-ref-1.jpg width=200

![Ref with title][ref-inline-2]

[ref-inline-2]: /images/test-ref-2.jpg "Falafel" width=300

![Ref percent][ref-inline-3]

[ref-inline-3]: /images/test-ref-3.jpg width=50%

![Ref classes][ref-inline-4]

[ref-inline-4]: /images/test-ref-4.jpg "Caption" class=center shadow width=250 height=60%
```

Here Apex stores the attributes on the reference definition and applies them to
every image that uses that reference, including images inside fenced divs
(::: ... :::) and other HTML elements with markdown="1".

### Bear image attribute comments

Bear stores image metadata in a JSON comment immediately after the image.
Apex reads supported values from the comment while preserving the comment in
the rendered output:

```markdown
![](emperor-1.jpg)<!-- {"width":259} -->
```

With raw HTML enabled:

```html
<img src="emperor-1.jpg" alt="" width="259"><!-- {"width":259} -->
```

The comment must appear on the same line and immediately follow the image,
apart from optional spaces or tabs:

```markdown
![](emperor-1.jpg)	<!-- {"width":259,"class":"portrait"} -->
```

The syntax is recognized in CommonMark, GFM, MultiMarkdown, and unified
modes. Kramdown mode does not interpret Bear comments as image attributes.

#### Reference images

A Bear comment on an explicit reference image applies only to that use:

```markdown
![Small portrait][emperor]
![Large portrait][emperor]<!-- {"width":520} -->

[emperor]: emperor-1.jpg
```

A comment on the reference definition supplies attributes to every image
that uses the reference:

```markdown
![Portrait][emperor]
![Portrait again][emperor]

[emperor]: emperor-1.jpg <!-- {"width":259,"height":194} -->
```

Definition attributes are the baseline. When an explicit
`![alt][reference]` use has its own Bear comment, its values override
conflicting definition attributes for that image only. Existing image
attribute syntaxes are merged first, so an adjacent Bear comment wins when
the same key is specified more than once.

#### Supported values and safety

Apex allows the same image attributes accepted by its existing IAL and
MultiMarkdown handling:

- `width`
- `height`
- `style`
- `class`
- `id`
- `rel`
- `title`

Unknown keys and object or array values are ignored. `width` and `height`
accept strings or numbers; the other allowed keys accept strings only.
Boolean and `null` values do not add attributes. Invalid JSON does not add
any Bear attributes.

With raw HTML enabled, the source comment remains in the output. A comment on
a reference definition is rendered once, not once per image use. In safe
CommonMark output, Apex still applies the supported attributes, but cmark's
normal safe-HTML behavior replaces the comment with
`<!-- raw HTML omitted -->`.

#### URL handling and attributes

In both inline and reference-style image syntax, a **space after the URL**
separates the URL from attributes. The URL is everything before that space (or
before the first `key=value` or `@2x`). URLs that contain a protocol
(http://, https://) are not URL-encoded by Apex, so query parameters
(e.g. `?size=250x83`) and ampersands in the URL are preserved in the output.
You can safely use long or parameterized image URLs and add attributes
after a space:

```markdown
[logo]: https://cdn.example.com/badge.png?size=250x83&amp;v=2 width=250 height=83
```

#### Width and height handling

When MultiMarkdown-style attributes or IALs specify `width` or `height`, Apex
normalizes them as follows (in all modes that support image attributes):

- Percentages such as `width=50%` become `style="width: 50%"`.
- Integer pixel values such as `width=300px` become `width="300"`.
- Bare integers such as `width=300` become `width="300"`.
- Other units (em, rem, vw, vh, etc.) are added to the `style` attribute
  (for example `width=5em height=10rem` becomes
  `style="width: 5em; height: 10rem"`).

### Emphasis and Strong

```markdown
This paragraph has **bold text**{:.bold-style} with a custom class and *italic text*{:.italic-style} with another class.

You can combine **bold**{:.bold} and *italic*{:.italic} in the same paragraph with different styles.

Nested **bold with *italic*{:.nested-italic} inside**{:.bold-wrapper} works too.
```

Output:
```html
<p>This paragraph has <strong class="bold-style">bold text</strong> with a custom class and <em class="italic-style">italic text</em> with another class.</p>
<p>You can combine <strong class="bold">bold</strong> and <em class="italic">italic</em> in the same paragraph with different styles.</p>
<p>Nested <strong class="bold-wrapper">bold with <em class="nested-italic">italic</em> inside</strong> works too.</p>
```

### Code Spans

```markdown
Use `inline code`{:.code-inline} for code snippets with styling.

You can have multiple `code spans`{:.code-1} and `more code`{:.code-2} with different classes.
```

Output:
```html
<p>Use <code class="code-inline">inline code</code> for code snippets with styling.</p>
<p>You can have multiple <code class="code-1">code spans</code> and <code class="code-2">more code</code> with different classes.</p>
```

## Attribute Syntax

IALs support three types of attributes:

### 1. IDs

Use `#` followed by the ID name:

```markdown
# Heading {: #section-1}
```

Output: `<h1 id="section-1">Heading</h1>`

### 2. Classes

Use `.` followed by the class name. Multiple classes can be specified:

```markdown
Paragraph.
{: .important .note .highlight}
```

Output: `<p class="important note highlight">Paragraph.</p>`

**Note:** Multiple `.class` specifiers are equivalent to a single `class` attribute with space-separated values.

### 3. Key-Value Pairs

Use `key="value"` or `key='value'` for custom attributes. Values can be quoted (single or double quotes) or unquoted:

```markdown
Paragraph.
{: title="Important Note" lang="en" data-id="123"}

Link with attributes.
[Click here](url){:rel="nofollow" target="_blank"}
```

Output:
```html
<p title="Important Note" lang="en" data-id="123">Paragraph.</p>
<p>Link with attributes.
<a href="url" rel="nofollow" target="_blank">Click here</a></p>
```

**Quoted values:** Use quotes when values contain spaces or special characters:
```markdown
{: title="This is a title with spaces" lang="en-US"}
```

**Unquoted values:** Simple values without spaces can be unquoted:
```markdown
{: lang=en data-visible=true}
```

**Escaping quotes:** Inside quoted values, escape quotes with backslash:
```markdown
{: title="He said \"Hello\""}
```

### Combining Attributes

All three types can be combined in a single IAL:

```markdown
# Heading
{: #section-1 .important .highlight title="Section Title" lang="en"}
```

Output: `<h1 id="section-1" class="important highlight" title="Section Title" lang="en">Heading</h1>`

## Attribute List Definitions (ALDs)

ALDs let you define reusable attribute sets that can be referenced multiple times. This is useful for maintaining consistent styling across a document.

### Defining ALDs

ALDs use the syntax `{:ref-name: attributes}` and can appear anywhere in your document (though typically at the end for organization):

```markdown
# Header 1
{:header-style}

# Header 2
{:header-style}

# Header 3
{:header-style}

{:header-style: #section-title .large .bold lang="en"}
```

Output:
```html
<h1 id="section-title" class="large bold" lang="en">Header 1</h1>
<h1 id="section-title" class="large bold" lang="en">Header 2</h1>
<h1 id="section-title" class="large bold" lang="en">Header 3</h1>
```

### ALD Syntax

ALD definitions follow the same attribute syntax as IALs:

```markdown
{:my-style: #my-id .class1 .class2 title="My Title" lang="en"}
```

### Referencing ALDs

Reference an ALD in an IAL using just the reference name:

```markdown
# Heading
{:my-style}

Paragraph.
{:my-style}
```

If the ALD `{:my-style: ...}` is defined, both elements will receive those attributes.

### Mixed Usage

You can mix ALD references with additional attributes in the same IAL. The additional attributes override or extend the ALD:

```markdown
{:base-style: #main .class1 .class2}

# Heading 1
{:base-style}

# Heading 2
{:base-style .class3}

# Heading 3
{:base-style #override-id}

# Heading 4
{:base-style .class3 rel="nofollow"}
```

Output:
```html
<h1 id="main" class="class1 class2">Heading 1</h1>
<h1 id="main" class="class1 class2 class3">Heading 2</h1>
<h1 id="override-id" class="class1 class2">Heading 3</h1>
<h1 id="main" class="class1 class2 class3" rel="nofollow">Heading 4</h1>
```

**Behavior:**
- **Classes**: Additional classes are appended to the ALD classes
- **IDs**: If an ID is specified in the IAL, it overrides the ALD's ID
- **Key-value attributes**: If a key exists in both ALD and IAL, the IAL value overrides the ALD value

## Important Notes

### Block-Level IAL Positioning

For block-level elements, the IAL **must** appear immediately after the element with **no blank line** between them:

**Correct:**
```markdown
Paragraph text.
{: .class}
```

**Incorrect:**
```markdown
Paragraph text.

{: .class}
```

The blank line will cause the IAL to be treated as a separate paragraph.

### Inline IAL Positioning

For inline elements, the IAL must appear immediately after the element, with optional whitespace:

```markdown
[link](url){:.class} text after
**bold**{:.bold-style} more text
```

### Multiple Elements with Same Attributes

When multiple links share the same URL, IALs are correctly matched using element indexing:

```markdown
Here's a [regular link](https://example.com) and [another link](https://example.com){:.button}.
```

Both links point to the same URL, but only the second one receives the `button` class.

### Nested Elements

IALs work with nested inline elements:

```markdown
**Bold text with *italic*{:.nested} inside**{:.wrapper}
```

The italic element gets the `nested` class, and the bold element gets the `wrapper` class.

## Examples

### Complete Example

```markdown
# Main Title
{: #main-title .page-title}

## Section 1
{:section-heading}

This paragraph has [a link](https://example.com){:.external-link} with styling.

Another paragraph with **bold text**{:.highlight}.

## Section 2
{:section-heading}

More content here.

{:section-heading: .section .important lang="en"}
```

Output:
```html
<h1 id="main-title" class="page-title">Main Title</h1>
<h2 class="section important" lang="en">Section 1</h2>
<p>This paragraph has <a href="https://example.com" class="external-link">a link</a> with styling.</p>
<p>Another paragraph with <strong class="highlight">bold text</strong>.</p>
<h2 class="section important" lang="en">Section 2</h2>
<p>More content here.</p>
```

### Using ALDs for Consistent Styling

```markdown
# Introduction
{:intro}

## Overview
{:intro}

## Details
{:intro}

{:intro: .chapter .first lang="en"}

# Conclusion
{:conclusion}

## Summary
{:conclusion}

{:conclusion: .chapter .last lang="en"}
```

This allows you to maintain consistent styling across multiple elements by defining the attributes once and referencing them multiple times.

## Related

- [Syntax](Syntax) - Complete syntax reference
- [Modes](Modes) - Understanding processor modes (IALs available in Kramdown and unified modes)

