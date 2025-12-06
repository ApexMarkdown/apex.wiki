# Installation

Apex must be built from source. This guide covers building on macOS, Linux, and other Unix-like systems.

## Prerequisites

- CMake 3.10 or later
- C compiler (GCC or Clang)
- Make
- Git (for cloning the repository)

## Building from Source

### 1. Clone the Repository

```bash
git clone https://github.com/ttscoff/apex.git
cd apex
```

### 2. Create Build Directory

```bash
mkdir build && cd build
```

### 3. Configure with CMake

```bash
cmake ..
```

This will:
- Detect your compiler
- Configure the build system
- Download and build cmark-gfm (Apex's Markdown parser)

### 4. Build

```bash
make
```

Or for parallel builds:

```bash
make -j4
```

### 5. Install (Optional)

```bash
sudo make install
```

This installs:
- `apex` binary to `/usr/local/bin`
- Libraries to `/usr/local/lib`
- Headers to `/usr/local/include/apex`

## Build Outputs

After building, you'll find:

- `apex` - Command-line binary
- `libapex.dylib` (macOS) or `libapex.so` (Linux) - Shared library
- `libapex.a` - Static library
- `Apex.framework` (macOS only) - Framework for Xcode integration

## Building for Xcode

To build the macOS framework for Xcode integration:

```bash
cd build
cmake -G Xcode ..
open Apex.xcodeproj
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

