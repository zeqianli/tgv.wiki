
## Common errors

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