## Stable release

### homebrew

```bash
brew tap zeqianli/tgv
brew install tgv
```

### cargo

Prerequisite: rust
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Add Rust to your path (or restart your terminal):
source "$HOME/.cargo/env"
```

Install:
```bash
cargo install tgv
```

### Pre-built binaries

Pre-built binaries are found in [Github Releases](https://github.com/zeqianli/tgv/releases/tag). They are not tested on all operating system. Please report issues or try another installation method. 

Optional: Add to the system PATH:

```bash
# Pick a version at the release page
VERSION=____

# Linux: tgv-x86_64-linux-musl.tar.gz; MacOS: tgv-aarch64-apple-darwin.tar.gz 
FILENAME=____ 

curl -L https://github.com/zeqianli/tgv/releases/download/${VERSION}/${FILENAME}
tar -xzf tgv-aarch64-apple-darwin.tar.gz
sudo mv tgv /usr/local/bin/

# test
tgv --version
```


### conda 
TODO

### Nix
TODO


## Latest development branch

```bash
git clone https://github.com/zeqianli/tgv.git
cd tgv

# Rust is required
cargo install --path .
```


## Build troubleshoot

When building from source / installing through `cargo install`, c compiler error is common:

```bash
error: linking with `cc` failed: exit status: 1

# or
Unable to find libclang: "the `libclang` shared library at ... could not be opened
```

Try installing the developer toolkits before building. 
- [Linux](https://stackoverflow.com/questions/52445961/how-do-i-fix-the-rust-error-linker-cc-not-found-for-debian-on-windows-10) 
  ```bash
  sudo apt install build-essential libclang-dev
  ```

- [MacOS](https://stackoverflow.com/questions/22733943/where-is-libclang-so)
  1. Upgrade the operating system. Some people have internet connection issue (with `reqwest`) with older systems.
  2. Install Xcode command line tools:
    ```bash
    xcode-select --install
    # Proceed in the pop-up window
    ```