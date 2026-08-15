# Installation

## Quick Install with Homebrew

The easiest way to install Apex on macOS is using [Homebrew](https://brew.sh):

```bash
brew tap ttscoff/thelab
brew install ttscoff/thelab/apex
```

## Pre-built Binaries

Download pre-built binaries from the [latest release](https://github.com/ApexMarkdown/apex/releases/latest). Binaries are available for:
- macOS (Universal binary for arm64 and x86_64)
- Linux (x86_64 and arm64)

Simply download the appropriate archive for your platform, extract it, and add the `apex` binary to your PATH.

## Building from Source

Apex can also be built from source. This guide covers building on macOS, Linux, and other Unix-like systems.

To produce a binary that runs on Ubuntu 22.04 from macOS or a newer Linux host, see [Building for Ubuntu 22](Building-for-Ubuntu-22).

### Prerequisites

- CMake 3.10 or later
- C compiler (GCC or Clang)
- Make
- Git (for cloning the repository)

### 1. Clone the Repository

```bash
git clone https://github.com/ApexMarkdown/apex.git
cd apex
git submodule update --init --recursive
```

### 2. Configure with CMake

```bash
cmake -S . -B build
```

This will:
- Detect your compiler
- Configure the build system
- Generate the build cache

**Important:** You must run the configuration step first. If you get a "could not load cache" error, it means this step hasn't been run yet.

### 3. Build

```bash
cmake --build build
```

This compiles the project using the configured build system.

### 4. Install (Optional)

```bash
cmake --install build
```

This installs:

- `apex` binary to `/usr/local/bin`
- Libraries to `/usr/local/lib`
- Headers to `/usr/local/include/apex`

## Build Outputs

After building, you'll find in the `build/` directory:

- `apex` - Command-line binary
- `libapex.dylib` (macOS) or `libapex.so` (Linux) - Shared library
- `libapex.a` - Static library
- `Apex.framework` (macOS only) - Framework for Xcode integration

## Building for Xcode

To build the macOS framework for Xcode integration:

```bash
cmake -G Xcode -S . -B build
cmake --build build --target Apex
```

Or open and build in Xcode directly:

```bash
cmake -G Xcode -S . -B build
open build/Apex.xcodeproj
```

Then build the "Apex" target in Xcode.

## Troubleshooting

### CMake not found

Install CMake:
- macOS: `brew install cmake`
- Ubuntu/Debian: `sudo apt-get install cmake`
- Fedora: `sudo dnf install cmake`

### Compilation errors

Ensure you have a C99-compatible compiler:
- macOS: Xcode Command Line Tools (`xcode-select --install`)
- Linux: `sudo apt-get install build-essential`

### Linking errors

Make sure all dependencies are installed. Apex uses cmark-gfm which is included as a submodule and built automatically.

## Verification

Test your installation:

```bash
./apex --version
echo "# Test" | ./apex
```

You should see version information and HTML output.

## Next Steps

- See [Usage](Usage) for basic usage examples
- Check [Xcode Integration](Xcode-Integration) for macOS development
- Review [C API](C-API) for programmatic use

