# llmctl

## Prerequisites (macOS)

- **Homebrew** — [install](https://brew.sh) if needed:
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
  Then follow the printed "Next steps" to add `brew` to your PATH.

- **Xcode Command Line Tools** (for Clang):
  ```bash
  xcode-select --install
  ```

## Install dependencies

```bash
brew install cmake ninja
```

Optional: for a specific Clang/LLVM version instead of Apple’s:
```bash
brew install llvm
# Use: /opt/homebrew/opt/llvm/bin/clang (Apple Silicon) or /usr/local/opt/llvm/bin/clang (Intel)
```

## Verify

Run each command on its own line (no inline comments):

```bash
cmake --version
ninja --version
go version
clang++ --version
```

You want roughly: CMake 3.26+, Ninja installed, Go 1.22+, Clang 16+.

## Build


