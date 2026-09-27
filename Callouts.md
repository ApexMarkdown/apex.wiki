# Callouts

Apex supports multiple callout syntaxes.

Some are always available, and some are intentionally gated behind flags to avoid conflicts with normal Markdown parsing.

## Obsidian / Bear Callouts

This syntax is supported directly:

```markdown
> [!NOTE] Title
> Note body

> [!WARNING] Warning title
> Warning body

> [!NOTE]+ Expanded collapsible
> Expanded content

> [!NOTE]- Collapsed collapsible
> Collapsed content
```

Renders as:

```html
<div class="callout callout-note">
  <div class="callout-title">Title</div>
  <div class="callout-content">
    <blockquote><p>Note body</p></blockquote>
  </div>
</div>

<div class="callout callout-warning">
  <div class="callout-title">Warning title</div>
  <div class="callout-content">
    <blockquote><p>Warning body</p></blockquote>
  </div>
</div>

<details class="callout callout-note" open>
  <summary>Expanded collapsible</summary>
  <div class="callout-content">
    <blockquote><p>Expanded content</p></blockquote>
  </div>
</details>

<details class="callout callout-note">
  <summary>Collapsed collapsible</summary>
  <div class="callout-content">
    <blockquote><p>Collapsed content</p></blockquote>
  </div>
</details>
```

### Title Markup and Nesting

Everything on the marker line after `[!TYPE]` is the title, including inline markup (bold, emphasis, code, links, emoji). Callouts can be nested with additional `>` levels, and callout bodies can contain GFM tables and task lists at any depth. A `>` line with nothing else on it separates sibling nested callouts:

```markdown
> [!info]+ **IN-FLIGHT STATUS**
> > [!info]+ **PROMISES**
> > | Who | Date |
> > | --- | ---- |
> > | Jane | 26-09-03 |
>
> > [!todo]- ⚡ **NEXT ACTIONS**
> > - [ ] Follow up
```

Renders the outer callout with `<summary><strong>IN-FLIGHT STATUS</strong></summary>` and two nested callouts inside it, one containing a table and one containing a task list checkbox.

## Python Markdown / markdown-callouts

This syntax is **disabled by default**.

Enable it with:

```bash
apex --py-callouts input.md
```

Supported forms include `!!!`, `NOTE: ...`, and collapsed `>? NOTE: ...`:

```markdown
!!! tip "Tip title"
    Tip body

NOTE: Lorem ipsum dolor sit amet, consectetur adipisicing elit.

>? NOTE: Collapsed title
> Collapsed body
```

Renders as (with `--py-callouts`):

```html
<div class="callout callout-tip">
  <div class="callout-title">Tip title</div>
  <div class="callout-content">
    <blockquote><p>Tip body</p></blockquote>
  </div>
</div>

<div class="callout callout-note">
  <div class="callout-title">note</div>
  <div class="callout-content">
    <blockquote><p>Lorem ipsum dolor sit amet, consectetur adipisicing elit.</p></blockquote>
  </div>
</div>

<details class="callout callout-note">
  <summary>Collapsed title</summary>
  <div class="callout-content">
    <blockquote><p>Collapsed body</p></blockquote>
  </div>
</details>
```

**Important:** `NOTE: ...` style callouts are only handled when `--py-callouts` is enabled.

## R Markdown / Quarto (`:::`)

Quarto callouts are **disabled by default**.

Enable them with:

```bash
apex --quarto-callouts input.md
```

Example:

```markdown
::: {.callout-tip}
## Tip title

Tip body
:::

::: {.callout-warning title="Warning title" collapse="true"}
Warning body
:::
```

Renders as (with `--quarto-callouts`):

```html
<div class="callout callout-tip">
  <div class="callout-title">Tip title</div>
  <div class="callout-content">
    <blockquote><p>Tip body</p></blockquote>
  </div>
</div>

<details class="callout callout-warning">
  <summary>Warning title</summary>
  <div class="callout-content">
    <blockquote><p>Warning body</p></blockquote>
  </div>
</details>
```

**Conflict note:** Quarto callouts use `:::` fences, which conflict with the Pandoc div extension syntax. Running `--quarto-callouts` disables Pandoc divs.
