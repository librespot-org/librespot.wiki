## Rust
Rust 1.32.0 or later is required to build librespot.  
Please install rust using [rustup](https://www.rustup.rs/)

**If you are building librespot on macOS, the homebrew provided rust may fail due to the way in which homebrew installs rust. In this case, uninstall the homebrew version of rust and use [rustup](https://www.rustup.rs/), and librespot should then build.**  

**A kernel version of 3.9 or higher is required, for versions below this please see [here](Compile-librespot-for-kernel-prior-3.9).**

## Dependencies
### Default backend - `Rodio`
Rodio is a high-level audio library built on top of CPAL. It is the default as it does not require any non-rust dependencies on windows or MacOS, and is able to use the native audio engines.

### Portaudio backend
Building requires a C compiler, with portaudio.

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

### Alsa backend
Additionally requires `pkg-config` and `alsa` libs to be installed.

On debian / ubuntu, the following command will install these dependencies :
```shell
apt install libasound2-dev pkg-config
```

## Build

Once you've cloned this repository you can build *librespot* using `cargo`.
```shell
cargo build --release
```


### Addition features
The default for librespot is to build with `rodio-backend`, and to use [lewton](https://github.com/RustAudio/lewton) as the decoder (pure rust build with only cargo dependencies).

| Flag               | Feature                      |
|--------------------|------------------------------|
| `rodio-backend`      | Support for WASAPI, CoreAudio and alsa via [Rodio](https://github.com/RustAudio/rodio). |
| `alsa-backend`       | Support for [alsa](https://alsa-project.org).            |
| `portaudio-backend`  | Support for [PortAudio](http://www.portaudio.com/).      |
| `pulseaudio-backend` | Support for [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/). |
| `jackaudio-backend`  | Support for [JACK](http://www.jackaudio.org/). |
| `sdl-backend`        | Support for [SDL2](https://www.libsdl.org/). |
| `with-tremor`        | [A fixed point Vorbis decoder.](https://github.com/plietar/rust-tremor) |
| `with-vorbis`        | [Rust libvorbis bindings.](https://github.com/tomaka/vorbis-rs) |
| `with-dns-sd`        | Uses [dns-sd](http://www.dns-sd.org/) instead of the default [mDNS](http://www.multicastdns.org/) for LAN discovery. |
