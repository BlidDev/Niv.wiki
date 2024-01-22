# Overview:

This chapter will exaplain how to quickly get everything up and running for you to code in Niv.

___
## Precompiled binary
Precompiled binaries of Niv can be found and dowloaded [here](https://github.com/BlidDev/Niv/releases/tag/Latest). Once downloaded, you're good to continue on to the next tutorials.

___
## Building Niv from source


**Before starting**: Niv requires `sfml-rs` to be installed in order to get compiled succesfuly, so please make sure you follow the [sfml-rs installation guide](https://github.com/jeremyletang/rust-sfml/wiki) for your OS before building and running Niv.

Retrieve a copy of the git repo by dowloading an archive **.zip** file and extracting it or by running the following line in the terminal:

```Bash
git clone https://github.com/BlidDev/Niv
```

...`cd` into the folder:

```Niv
cd Niv
```

...and simply run
```Niv
cargo build --release
```

**The `Niv` executable file will be located in `target/release/YOUR_TARGET/niv(.exe)`**

Alternatively, you can just build and run it directly with:
```Niv
cargo run -- -f path/to/script.nst
```
