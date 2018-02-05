## Rust
Rust 1.18.0 or later is required to build librespot.  
Please install rust using [rustup](https://www.rustup.rs/)

**If you are building librespot on macOS, the homebrew provided rust may fail due to the way in which homebrew installs rust. In this case, uninstall the homebrew version of rust and use [rustup](https://www.rustup.rs/), and librespot should then build.**  

**A kernel version of 3.9 or higher is required, for versions below this please see [here](Compile-librespot-for-kernel-prior-3.9).***

## Dependencies

It also requires a C, with portaudio.

On debian / ubuntu, the following command will install these dependencies :
```shell
sudo apt install build-essential portaudio19-dev
```

On Fedora systems, the following command will install these dependencies :
```shell
sudo dnf install portaudio-devel make gcc
```

On macOS, using homebrew :
```shell
brew install portaudio
```

## Build

Once you've cloned this repository you can build *librespot* using `cargo`.
```shell
cargo build --release
```


### Addition features
The default for librespot if to build with `portaudio-backend`.

| Flag               | Feature                      |
|--------------------|------------------------------|
| `alsa-backend`       | Support for [alsa](https://alsa-project.org).            |
| `portaudio-backend`  | Support for [PortAudio](http://www.portaudio.com/)  .      |
| `pulseaudio-backend` | Support for [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/).      |
| `jackaudio-backend` | Support for [JACK](http://www.jackaudio.org/).      |
| `with-tremor`        | [A fixed point Vorbis decoder.](https://github.com/plietar/rust-tremor) |
| `with-lewton`        | [Rust vorbis decoder.](https://github.com/RustAudio/lewton)          |
| `with-dns-sd`        | Builds librespot with [dns-sd](http://www.dns-sd.org/) instead of the default [mDNS](http://www.multicastdns.org/).         |
