## Stable release

### Pre-built binaries
TODO

### Cargo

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

### Brew
TODO

### Conda 
TODO

### Docker
TODO

### Nix
TODO


## Latest development branch

```bash
git clone https://github.com/zeqianli/tgv.git
cd tgv

cargo install --path .
```


## Troubleshoot

When building from source / installing through `cargo install`, c compiler error is common:

```bash
error: linking with `cc` failed: exit status: 1

# or
Unable to find libclang: "the `libclang` shared library at ... could not be opened
```

Try installing the developer toolkits before building. 
- [Linux](https://stackoverflow.com/questions/52445961/how-do-i-fix-the-rust-error-linker-cc-not-found-for-debian-on-windows-10) 
  ```bash
  sudo apt install build-essential
  ```

- [MacOS](https://stackoverflow.com/questions/22733943/where-is-libclang-so)
  1. Upgrade the operating system. Some people have internet connection issue (with `reqwest`) with older systems.
  2. Install Xcode command line tools:
    ```bash
    xcode-select --install
    # Proceed in the pop-up window
    ```