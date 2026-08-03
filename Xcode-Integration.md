# Xcode Integration

This guide covers integrating Apex into Xcode projects for macOS and iOS applications.

## Production Readiness

**Important:** Apex is currently in a pre-1.0 development stage. The API and implementation are still evolving, and breaking changes may occur between versions. Apex should only be used for testing and development purposes at this time.

Once Apex reaches version 1.0, the project will follow [Semantic Versioning](https://semver.org/). This means:
- **Major versions** (1.0, 2.0, etc.) may include breaking API changes
- **Minor versions** (1.1, 1.2, etc.) will add new features while maintaining backward compatibility
- **Patch versions** (1.0.1, 1.0.2, etc.) will only include bug fixes and will maintain full backward compatibility

For production use, please wait for the stable 1.0 release. Until then, please report any issues or provide feedback to help shape the final API.

## Swift Package Manager (SPM) - Recommended

The easiest way to integrate Apex into your Xcode project is using Swift Package Manager.

### Adding Apex via SPM

1. In Xcode, select your project in the navigator
2. Select your target
3. Go to the "Package Dependencies" tab
4. Click the "+" button
5. Enter the repository URL: `https://github.com/ApexMarkdown/apex`
6. Select the version or branch you want to use
7. Click "Add Package"
8. Select the "Apex" library product
9. Click "Add Package"

### Using Apex in Your Code

Once added via SPM, simply import and use:

```swift
import Apex

// Basic usage
let markdown = "# Hello World"
let html = markdown.apexHTML()

// With mode
let html2 = markdown.apexHTML(mode: .gfm)

// With options
var options = ApexOptions()
options.pretty = true
options.generateHeaderIDs = true
let html3 = markdown.apexHTML(mode: .unified, options: options)

// RTF string
let rtf = markdown.apexRTF()

// NSAttributedString — RTF importer by default (preferred); HTML as explicit fallback
let attr = markdown.apexAttributedString()
let attrFromHTML = markdown.apexAttributedString(source: .html)
```

### RTF and NSAttributedString

SPM's `Apex` product can emit Rich Text Format and build `NSAttributedString` values for AppKit/UIKit:

| API | Result |
|---|---|
| `apexRTF()` / `apexRTF(mode:options:)` | RTF document string (`{\rtf1...}`) |
| `apexAttributedString()` | `NSAttributedString` via RTF (default) |
| `apexAttributedString(source: .html)` | Same via the HTML importer |

Set `ApexOptions.outputFormat = "rtf"` when using `apexHTML`-style option dictionaries if you need the raw RTF string through the shared convert path.

For clipboard or document export, write the RTF string to a `.rtf` file or load it with `NSAttributedString.DocumentType.rtf`. Piping RTF through `pbcopy` only places plain-text RTF source on the pasteboard — see [Command Line Options](Command-Line-Options#rtf-output-and-the-clipboard).

### Platform Support

- **macOS**: 10.13+ (High Sierra)
- **iOS**: 11.0+

### SPM Benefits

- Automatic dependency management
- No manual framework embedding
- Works with both macOS and iOS
- Easy version updates
- Integrated with Xcode's build system

## Framework Build (Alternative)

Apex can also be built as a framework for manual integration:

```bash
cd apex
mkdir build && cd build
cmake -DBUILD_FRAMEWORK=ON ..
make
```

The framework will be at `build/Apex.framework`.

## Adding to Xcode Project

### Method 1: Swift Package Manager (Recommended)

See the SPM section above for the easiest integration method.

### Method 2: Framework Reference

1. Drag `Apex.framework` into your Xcode project
2. Add to "Frameworks, Libraries, and Embedded Content"
3. Set "Embed & Sign" for the framework

### Method 3: CMake Integration

If your project uses CMake:

```cmake
add_subdirectory(apex)
target_link_libraries(your_app Apex)
```

## Objective-C Wrapper

Apex includes an Objective-C wrapper for easy integration:

**Files:**
- `apex/objc/NSString+Apex.h`
- `apex/objc/NSString+Apex.m`

### Basic Usage

```objective-c
#import "NSString+Apex.h"

// Convert with default unified mode
NSString *html = [NSString convertWithApex:markdownText];

// Convert with specific mode using constants (recommended)
NSString *gfmHtml = [NSString convertWithApex:markdownText mode:ApexModeGFM];
NSString *mmdHtml = [NSString convertWithApex:markdownText mode:ApexModeMultiMarkdown];
NSString *kramdownHtml = [NSString convertWithApex:markdownText mode:ApexModeKramdown];
NSString *commonmarkHtml = [NSString convertWithApex:markdownText mode:ApexModeCommonmark];
NSString *unifiedHtml = [NSString convertWithApex:markdownText mode:ApexModeUnified];

// String literals also work (for backward compatibility)
NSString *gfmHtml2 = [NSString convertWithApex:markdownText mode:@"gfm"];
NSString *mmdHtml2 = [NSString convertWithApex:markdownText mode:@"multimarkdown"];

// RTF
NSString *rtf = [markdownText apexRTF];
NSAttributedString *attr = [markdownText apexAttributedString];
NSAttributedString *attrHTML = [markdownText apexAttributedStringUsingHTML:YES];
```

### API

```objective-c
// Mode constants
extern NSString * const ApexModeCommonmark;
extern NSString * const ApexModeGFM;
extern NSString * const ApexModeMultiMarkdown;
extern NSString * const ApexModeKramdown;
extern NSString * const ApexModeUnified;

@interface NSString (Apex)

// Basic conversion methods
+ (NSString *)convertWithApex:(NSString *)markdown;
+ (NSString *)convertWithApex:(NSString *)markdown mode:(NSString *)mode;

// Standalone HTML document generation
+ (NSString *)convertWithApex:(NSString *)markdown
                         mode:(NSString *)mode
                   standalone:(BOOL)standalone
                    stylesheet:(NSString * _Nullable)stylesheetPath
                         title:(NSString * _Nullable)title;

// Pretty-printed HTML output
+ (NSString *)convertWithApex:(NSString *)markdown
                         mode:(NSString *)mode
                        pretty:(BOOL)pretty;

// Dictionary-based options configuration
// Pass @"outputFormat": @"rtf" for RTF instead of HTML
+ (NSString *)convertWithApex:(NSString *)markdown
                         mode:(NSString *)mode
                    options:(NSDictionary<NSString *, id> * _Nullable)options;

// Swift-friendly convenience method with common options
+ (NSString *)convertWithApex:(NSString *)markdown
                         mode:(NSString *)mode
              generateHeaderIDs:(BOOL)generateHeaderIDs
                    hardBreaks:(BOOL)hardBreaks
                        pretty:(BOOL)pretty;

// Instance methods for convenient usage
- (NSString *)apexHTML;
- (NSString *)apexHTMLWithMode:(NSString *)mode;
- (NSString *)apexRTF;
- (NSString *)apexRTFWithMode:(NSString *)mode;
- (NSString *)apexRTFWithMode:(NSString *)mode
                      options:(NSDictionary<NSString *, id> * _Nullable)options;
- (NSAttributedString * _Nullable)apexAttributedString;
- (NSAttributedString * _Nullable)apexAttributedStringUsingHTML:(BOOL)useHTML;
- (NSAttributedString * _Nullable)apexAttributedStringWithMode:(NSString *)mode
                                                       options:(NSDictionary<NSString *, id> * _Nullable)options
                                                     usingHTML:(BOOL)useHTML;

// Structured table of contents (flat outline entries)
+ (NSArray<NSDictionary<NSString *, id> *> *)tableOfContentsWithApex:(NSString *)markdown;
+ (NSArray<NSDictionary<NSString *, id> *> *)tableOfContentsWithApex:(NSString *)markdown
                                                                mode:(NSString *)mode
                                                             options:(NSDictionary<NSString *, id> * _Nullable)options;
- (NSArray<NSDictionary<NSString *, id> *> *)apexTableOfContents;
- (NSArray<NSDictionary<NSString *, id> *> *)apexTableOfContentsWithMode:(NSString *)mode
                                                                 options:(NSDictionary<NSString *, id> * _Nullable)options;

@end
```

**Parameters:**
- `markdown` - Input Markdown text
- `mode` - Processor mode: Use `ApexMode*` constants (recommended) or string literals:
  - `ApexModeCommonmark` or `@"commonmark"` - Pure CommonMark specification
  - `ApexModeGFM` or `@"gfm"` - GitHub Flavored Markdown
  - `ApexModeMultiMarkdown` or `@"multimarkdown"` / `@"mmd"` - MultiMarkdown compatibility
  - `ApexModeKramdown` or `@"kramdown"` - Kramdown compatibility
  - `ApexModeUnified` or `@"unified"` - All features enabled (default)

**Returns:** HTML string (autoreleased)

**Note:** Using the `ApexMode*` constants is recommended to avoid typos and provides autocomplete support in Xcode. String literals are still supported for backward compatibility.

### Table of Contents (outline data)

For collapsible section UIs, use the structured TOC helpers instead of parsing HTML. Each entry is a dictionary:

| Key | Type | Meaning |
|-----|------|---------|
| `level` | `NSNumber` | Heading level 1–6 |
| `text` | `NSString` | Display title |
| `id` | `NSString` | Fragment id (same rules as `--id-format` / manual IDs) |

Optional `options` keys for TOC extraction:
- `idFormat` — `@"gfm"`, `@"mmd"`, or `@"kramdown"`
- `tocMinMax` — `@"2,4"` or `@[@2, @4]` (default depth is 1–3)

```objective-c
NSArray *entries = [NSString tableOfContentsWithApex:markdown
                                                mode:ApexModeUnified
                                             options:@{ @"tocMinMax": @"1,4" }];

for (NSDictionary *entry in entries) {
    NSLog(@"h%@ %@ (#%@)", entry[@"level"], entry[@"text"], entry[@"id"]);
}
```

```swift
let entries = markdown.apexTableOfContents()
// or:
let entries = NSString.tableOfContents(
    withApex: markdown,
    mode: ApexModeUnified,
    options: ["tocMinMax": "1,4", "idFormat": "gfm"]
)

// Build nested outline rows from flat levels:
// - deeper level => child of previous open section
// - shallower/equal level => close sections until the parent fits
```

Headings marked `{:.no_toc}` are omitted. See [C API](C-API#structured-toc-entries) for the underlying `apex_markdown_to_toc_entries` function and [Command Line Options](Command-Line-Options) for `-t toc`.

### Convenience Methods

Apex provides additional convenience methods for common use cases:

#### Standalone HTML Documents

Generate complete HTML5 documents with stylesheet and title:

```objective-c
// Generate standalone HTML document
NSString *html = [NSString convertWithApex:markdown
                                     mode:ApexModeUnified
                               standalone:YES
                                stylesheet:@"style.css"
                                     title:@"My Document"];

// Without stylesheet or title
NSString *html2 = [NSString convertWithApex:markdown
                                       mode:ApexModeGFM
                                 standalone:YES
                                  stylesheet:nil
                                       title:nil];
```

#### Pretty-Printed HTML

Generate formatted HTML with indentation:

```objective-c
// Pretty-print HTML output
NSString *html = [NSString convertWithApex:markdown
                                     mode:ApexModeUnified
                                    pretty:YES];
```

#### Dictionary-Based Options

Configure multiple options at once using a dictionary:

```objective-c
// Configure multiple options
NSDictionary *options = @{
    @"pretty": @YES,
    @"standalone": @YES,
    @"stylesheet": @"style.css",
    @"title": @"My Document",
    @"hardBreaks": @YES,
    @"generateHeaderIDs": @YES,
    @"headerAnchors": @NO,
    @"obfuscateEmails": @YES,
    @"embedImages": @NO
};

NSString *html = [NSString convertWithApex:markdown
                                     mode:ApexModeUnified
                                   options:options];
```

**Supported dictionary keys:**
- `@"pretty"` - NSNumber (BOOL): Pretty-print HTML with indentation
- `@"standalone"` - NSNumber (BOOL): Generate complete HTML5 document
- `@"stylesheet"` - NSString: Path to CSS file to link in document head
- `@"title"` - NSString: Document title
- `@"hardBreaks"` - NSNumber (BOOL): Treat newlines as hard breaks
- `@"generateHeaderIDs"` - NSNumber (BOOL): Generate IDs for headers
- `@"unsafe"` - NSNumber (BOOL): Allow raw HTML in output
- `@"headerAnchors"` - NSNumber (BOOL): Generate anchor tags instead of header IDs
- `@"obfuscateEmails"` - NSNumber (BOOL): Obfuscate email links using HTML entities
- `@"embedImages"` - NSNumber (BOOL): Embed local images as base64 data URLs
- `@"enablePlugins"` - NSNumber (BOOL): Enable external plugin processing during conversion

#### Swift-Friendly Convenience Method

Combine common options in a single method call (ideal for Swift):

```objective-c
// Combine common options
NSString *html = [NSString convertWithApex:markdown
                                     mode:ApexModeUnified
                          generateHeaderIDs:YES
                                hardBreaks:YES
                                    pretty:YES];
```

#### Instance Methods

Use instance methods for more natural, fluent syntax:

```objective-c
// Instance method with default unified mode
NSString *markdown = @"# Hello World";
NSString *html = [markdown apexHTML];

// Instance method with specific mode
NSString *html2 = [markdown apexHTMLWithMode:ApexModeGFM];
```

## Mode Constants

Apex provides NSString constants for processor modes to avoid ambiguity and typos:

```objective-c
// Available constants
ApexModeCommonmark      // @"commonmark"
ApexModeGFM             // @"gfm"
ApexModeMultiMarkdown   // @"multimarkdown"
ApexModeKramdown        // @"kramdown"
ApexModeUnified         // @"unified"
```

**Benefits:**
- **Type safety**: Xcode autocomplete suggests available modes
- **No typos**: Compile-time checking prevents invalid mode strings
- **Self-documenting**: Constants make code more readable
- **Refactoring**: Easy to find all usages if mode names change

**Example:**
```objective-c
// Good: Using constants
NSString *html = [NSString convertWithApex:markdown mode:ApexModeMultiMarkdown];

// Also works: String literals (for backward compatibility)
NSString *html2 = [NSString convertWithApex:markdown mode:@"multimarkdown"];
```

## Direct C API Usage

For more control, use the C API directly:

```objective-c
#include <Apex/apex.h>

- (NSString *)convertMarkdown:(NSString *)markdown {
    apex_options opts = apex_options_default();
    opts.pretty = true;

    const char *md = [markdown UTF8String];
    char *html = apex_markdown_to_html(md, strlen(md), &opts);

    if (html) {
        NSString *result = [NSString stringWithUTF8String:html];
        apex_free_string(html);
        return result;
    }

    return nil;
}
```

## Integration Example

### Adding to Marked

Here's how to add Apex support to an existing Marked-style application:

**1. Add to processor selection:**

```objective-c
// In MKConductorTransformer.m or similar
} else if ([processor isEqualToString:@"Apex"]) {
    result = [NSString convertWithApex:text];
} else if ([processor isEqualToString:@"MultiMarkdown"]) {
    result = [NSString convertWithMultiMarkdown:text];
}
```

**2. Add to preferences:**

```objective-c
// In processor dropdown
NSArray *processors = @[
    @"MultiMarkdown",
    @"Discount (GFM)",
    @"CommonMark",
    @"Kramdown",
    @"Apex"  // Add this
];
```

**3. Handle custom processor rules:**

```objective-c
// In custom processor handling
} else if ([outputString.uppercaseString isEqualToString:@"APEX"]) {
    [defaults setValue:@"Apex" forKey:@"defaultProcessor"];
}
```

## Build Settings

### Header Search Paths

Add to "Header Search Paths":
```
$(SRCROOT)/apex/include
```

### Framework Search Paths

Add to "Framework Search Paths":
```
$(SRCROOT)/apex/build
```

### Other Linker Flags

If using static library:
```
-L$(SRCROOT)/apex/build -lapex
```

### Swift API Support

To use the idiomatic Swift API (`Apex.swift`):

1. **If using the framework:** The Swift file is automatically included when you link `Apex.framework`
2. **If using source files directly:** Add `apex/objc/Apex.swift` to your Xcode project
3. **Swift/Objective-C Bridging:** Xcode will automatically create a bridging header if needed

The Swift API provides:
- Type-safe `ApexMode` enum instead of string constants
- `ApexOptions` struct for configuration
- Idiomatic String extensions
- Static `Apex` converter struct

## Swift Integration

Apex provides an idiomatic Swift API wrapper (`Apex.swift`) that offers type-safe enums and structs over the Objective-C API.

### Idiomatic Swift API (Recommended)

```swift
import Foundation
// Import Apex.swift (automatically available when framework is linked)

// Basic conversion with default unified mode
let markdown = "# Hello World"
let html = markdown.apexHTML()

// With type-safe mode enum
let gfmHtml = markdown.apexHTML(mode: .gfm)
let mmdHtml = markdown.apexHTML(mode: .multimarkdown)
let kramdownHtml = markdown.apexHTML(mode: .kramdown)
let commonmarkHtml = markdown.apexHTML(mode: .commonmark)
let unifiedHtml = markdown.apexHTML(mode: .unified)

// Using ApexOptions struct (type-safe)
var options = ApexOptions()
options.pretty = true
options.standalone = true
options.stylesheet = "style.css"
options.title = "My Document"
options.generateHeaderIDs = true
options.hardBreaks = true
options.obfuscateEmails = true

let configuredHtml = markdown.apexHTML(mode: .unified, options: options)

// Or use static Apex converter
let html2 = Apex.convert(markdown)
let html3 = Apex.convert(markdown, mode: .gfm)
let html4 = Apex.convert(markdown, mode: .unified, options: options)

// Standalone HTML document
let standaloneHtml = markdown.apexHTML(
    mode: .unified,
    standalone: true,
    stylesheet: "style.css",
    title: "My Document"
)

// Pretty-printed HTML
let prettyHtml = markdown.apexHTML(pretty: true, mode: .unified)

// Common options combined
let commonOptionsHtml = markdown.apexHTML(
    mode: .unified,
    generateHeaderIDs: true,
    hardBreaks: true,
    pretty: true
)
```

### ApexMode Enum

Type-safe processor mode enum:

```swift
public enum ApexMode: String, CaseIterable {
    case commonmark
    case gfm
    case multimarkdown
    case kramdown
    case unified
}
```

### ApexOptions Struct

Type-safe options configuration:

```swift
public struct ApexOptions {
    public var pretty: Bool = false
    public var standalone: Bool = false
    public var stylesheet: String? = nil
    public var title: String? = nil
    public var hardBreaks: Bool = false
    public var generateHeaderIDs: Bool = false
    public var unsafe: Bool = false
    public var headerAnchors: Bool = false
    public var obfuscateEmails: Bool = false
    public var embedImages: Bool = false
    public var enablePlugins: Bool = false

    public static let `default` = ApexOptions()
}
```

**Example usage:**
```swift
var options = ApexOptions.default
options.pretty = true
options.generateHeaderIDs = true
let html = markdown.apexHTML(mode: .gfm, options: options)
```

### ApexOptions vs apex_options

Use `ApexOptions` for most Swift code, and use `apex_options` only for low-level or plugin-focused use cases.

- `ApexOptions` is the high-level Swift API and is the recommended default for app code.
- `apex_options` is the C struct and exposes advanced flags that may not be surfaced in `ApexOptions`.
- For direct C struct field access in Swift, import both modules:

```swift
import Apex
import ApexC
```

You can get a default C options struct from the Objective-C bridge:

```swift
var cOptions = NSString.defaultApexOptions()
cOptions.enable_callouts = true
cOptions.enable_plugins = true
```

Use this pattern when integrating plugins or other advanced features that require direct control over C-level options.

### Objective-C Bridge (Alternative)

You can also use the Objective-C API directly from Swift:

```swift
import Foundation

// Use Objective-C wrapper
let html = NSString.convert(withApex: markdownText)

// With mode constants
let gfmHtml = NSString.convert(withApex: markdownText, mode: ApexModeGFM)

// Dictionary-based options
let options: [String: Any] = [
    "pretty": true,
    "standalone": true,
    "stylesheet": "style.css"
]
let configuredHtml = NSString.convert(
    withApex: markdownText,
    mode: ApexModeUnified,
    options: options
)
```

For direct C API access, create a Swift bridging header:

```swift
// Bridging header
#import <Apex/apex.h>

// Swift code
func convertMarkdown(_ text: String) -> String? {
    let opts = apex_options_default()
    let cString = text.utf8CString
    guard let html = apex_markdown_to_html(cString, text.utf8.count, &opts) else {
        return nil
    }
    defer { apex_free_string(html) }
    return String(cString: html)
}
```

## Plugin Catalog and Installation

Apex exposes a first-class API for building plugin picker UIs in macOS and iOS apps. Fetch the central plugin directory, list installed plugins, and install or uninstall without shelling out to the CLI.

### Swift API (recommended)

```swift
import Apex

// Fetch available plugins from apex-plugins.json
let available = try ApexPluginManager.fetchAvailable()

for plugin in available {
    print(plugin.id, plugin.title ?? "", plugin.repo ?? "")
}

// List installed plugins (project + user-global)
let installed = ApexPluginManager.installed(baseDirectory: documentFolder.path)

// Install from the curated directory
try ApexPluginManager.install(id: "kbd")

// Install from a Git URL (requires explicit opt-in)
try ApexPluginManager.install(
    idOrRepository: "https://github.com/ApexMarkdown/apex-plugin-kbd.git",
    allowUntrustedSource: true
)

// Uninstall from ~/.config/apex/plugins
try ApexPluginManager.uninstall(id: "kbd")

// Enable plugins when converting
var options = ApexOptions()
options.enablePlugins = true
let html = markdown.apexHTML(mode: .unified, options: options)
```

`ApexPluginInfo` is `Identifiable` and includes `id`, `title`, `description`, `author`, `homepage`, and `repo`.

### Objective-C API

```objective-c
#import "NSString+ApexPlugins.h"

NSError *error = nil;
NSArray<ApexPluginInfo *> *available =
    [ApexPluginCatalog fetchAvailablePlugins:&error];
if (!available) {
    NSLog(@"Fetch failed: %@", error);
}

NSArray<ApexPluginInfo *> *installed =
    [ApexPluginCatalog installedPluginsWithBaseDirectory:documentPath];

if (![ApexPluginCatalog installPluginWithId:@"kbd" error:&error]) {
    NSLog(@"Install failed: %@", error);
}

NSString *pluginsDir = [ApexPluginCatalog globalPluginsDirectory];
```

### C API

For direct C integration, see [C API - Plugin Catalog API](C-API#plugin-catalog-api). Include `apex/plugins.h` or `apexc.h`.

**Requirements:** Catalog fetch uses `curl`. Install/uninstall uses `git clone` and writes to `~/.config/apex/plugins` (or `$XDG_CONFIG_HOME/apex/plugins`). Confirm untrusted sources in your UI before calling install with `allowUntrustedSource: true`.

## Troubleshooting

### Swift Package Manager Issues

**Package Resolution Fails:**
- Ensure you have an active internet connection
- Check that the repository URL is correct: `https://github.com/ApexMarkdown/apex`
- Try cleaning derived data: `File > Packages > Reset Package Caches`
- Verify your Xcode version supports the required Swift tools version (5.7+)

**Build Errors:**
- Ensure your deployment target matches Apex's requirements (macOS 10.13+, iOS 11+)
- Clean build folder: `Product > Clean Build Folder` (Shift+Cmd+K)
- Try removing and re-adding the package dependency

**Module Not Found:**
- Ensure you've imported the module: `import Apex`
- Check that the Apex library product is added to your target's dependencies
- Verify the package resolved successfully in the Package Dependencies tab

**C options visible but fields unavailable:**
- If `apex_options` appears in quick help but field access fails, add `import ApexC` next to `import Apex`
- Clean and rebuild (`Product > Clean Build Folder`) to refresh Xcode indexing and module cache

### Framework Not Found

Ensure the framework is:
1. Added to "Frameworks, Libraries, and Embedded Content"
2. Set to "Embed & Sign"
3. Framework search paths are correct

### Linker Errors

- Ensure `Apex.framework` is linked (or Apex package is added via SPM)
- Check framework search paths
- Verify architecture matches (arm64 vs x86_64)

### Runtime Errors

- Ensure framework is embedded (not just linked) if using framework method
- Check code signing settings
- Verify framework is built for correct deployment target
- For SPM: Ensure the package is properly resolved and built

## Performance

Apex is built on cmark-gfm, which is highly optimized:
- Small documents (< 10KB): < 10ms
- Medium documents (< 100KB): < 100ms
- Large documents (< 1MB): < 1s

The Objective-C wrapper adds minimal overhead.

## Module Map

Apex includes a module map (`include/apex/module.modulemap`) that allows Swift to import the C API directly:

```swift
import Apex

// Direct C API access (advanced usage)
let opts = apex_options_default()
// ... configure options ...
let html = apex_markdown_to_html(markdown, markdown.count, &opts)
```

The module map is automatically included when using SPM or the framework.

## Comparison of Integration Methods

| Method | Ease of Use | Platform Support | Maintenance |
|--------|-------------|------------------|-------------|
| **Swift Package Manager** | ⭐⭐⭐⭐⭐ | macOS + iOS | Automatic updates |
| Framework | ⭐⭐⭐ | macOS only | Manual updates |
| CMake | ⭐⭐ | macOS + Linux | Manual integration |

**Recommendation:** Use Swift Package Manager for the easiest integration and best cross-platform support.

## Related

- [C API](C-API) - Direct C API documentation (includes plugin catalog API)
- [Plugins](Plugins) - Plugin syntax and CLI install flags
- [Usage](Usage) - Basic usage examples
- [Modes](Modes) - Processor mode details

