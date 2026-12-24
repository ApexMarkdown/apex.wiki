# Generating RTF

Apex can convert Markdown to **Rich Text Format** with its native writer. Use **`-t rtf`** (or **`--to rtf`**) to produce a complete RTF document that opens in TextEdit, Word, Pages, and similar apps.

```bash
apex document.md -t rtf -o document.rtf
```

You do not need Pandoc for RTF. Prefer Apex’s built-in writer unless you specifically need Pandoc’s RTF dialect. See [Integrating with Pandoc](Pandoc-Integration).

## Write a `.rtf` file

`-t rtf` writes the RTF document to stdout, or to a file with `-o`:

```bash
# Write a real .rtf file
apex document.md -t rtf -o document.rtf

# Or redirect
apex document.md -t rtf > document.rtf
```

The file is a complete RTF document (`{\rtf1...}`). Open it in a word processor, or load it into `NSAttributedString` with `NSRTFTextDocumentType`.

## Clipboard notes

**Redirecting or piping RTF as plain text is not the same as rich paste.**
Commands like `apex doc.md -t rtf | pbcopy` put the *RTF source characters* on
the pasteboard as plain text. Pasting then inserts the literal `{\rtf1...}`
string instead of formatted text.

On macOS, to place *rich* RTF on the clipboard from a file (AppleScript):

```bash
apex document.md -t rtf -o /tmp/apex-out.rtf
osascript -e 'set the clipboard to (read POSIX file "/tmp/apex-out.rtf" as «class RTF »)'
```

In an AppKit/UIKit app, prefer the Swift/ObjC helpers that build
`NSAttributedString` from Apex RTF (or HTML) and then write that object to
`NSPasteboard` / `UIPasteboard`. See [Xcode Integration](Xcode-Integration#rtf-and-nsattributedstring).

## Images

Local PNG/JPEG files are embedded as RTF `\pict` automatically
(relative paths resolve with `--base-dir`). Remote `http(s)` images are not
downloaded; Apex emits a hyperlink using the alt text (or the label `image`
when alt is empty). Unlike HTML, RTF embedding does not require
`--embed-images`.

## Related

- **[Command Line Options](Command-Line-Options#rtf-output-and-the-clipboard)** - `-t`/`--to` formats, including RTF and clipboard notes
- **[Integrating with Pandoc](Pandoc-Integration)** - DOCX, PDF, and other formats Apex does not emit natively
- **[C API](C-API#rich-text-format-rtf)** - `APEX_OUTPUT_RTF` and `apex_cmark_to_rtf`
- **[Xcode Integration](Xcode-Integration#rtf-and-nsattributedstring)** - `apexRTF()` and `NSAttributedString`
