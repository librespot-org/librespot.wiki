## Rust
Rust **1.32.0 or later** is required to build librespot, we recommend installing rust using [rustup](https://www.rustup.rs/).

**If you are building librespot on macOS, the homebrew provided rust may fail due to the way in which homebrew installs rust. In this case, uninstall the homebrew version of rust and use [rustup](https://www.rustup.rs/), and librespot should then build.**  

**A kernel version of 3.9 or higher is required. For info on compiling for older kernels see: [Compile-librespot-for-kernel-prior-3.9](Compile-librespot-for-kernel-prior-3.9)**

## Build
Once you've cloned this repository you can build *librespot* using `cargo`.
```shell
cargo build --release
```
The default for librespot is to build with [Rodio](https://github.com/RustAudio/rodio) for audio playback, and to use [lewton](https://github.com/RustAudio/lewton) as the decoder, which is a pure rust build on Windows and MacOS.

On Linux you'll need to follow the instructions for the ALSA backend.

### Optional features
However you can use cargo's feature flags to change these defaults e.g:
```
cargo build --release --no-default-features --features portaudio-backend
```

Here is a full list of available "features" and a short description.

| Flag               | Feature                      |
|--------------------|------------------------------|
| `rodio-backend`     | Audio playback using WASAPI/CoreAudio/ALSA via [Rodio](https://github.com/RustAudio/rodio). |
| `alsa-backend`      | Audio playback using [alsa](https://alsa-project.org). |
| `portaudio-backend` | Audio playback using [PortAudio](http://www.portaudio.com/).      |
| `pulseaudio-backend`| Audio playback using [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/). |
| `jackaudio-backend` | Audio playback using [JACK](http://www.jackaudio.org/). |
| `sdl-backend`       | Audio playback using [SDL2](https://www.libsdl.org/). |
| `with-tremor`       | Vorbis decoding using the fixed-point [Tremor](https://github.com/plietar/rust-tremor) library. |
| `with-vorbis`       | Vorbis decoding using [libvorbis bindings](https://github.com/tomaka/vorbis-rs). |
| `with-dns-sd`       | LAN discovery using [dns-sd](http://www.dns-sd.org/) instead of the default [mDNS](http://www.multicastdns.org/). |

## Dependencies
### Default backend - Rodio
Rodio is a high-level audio library built on top of CPAL. It is the default as it does not require any non-rust dependencies on windows or MacOS, and is able to use the native audio engines. On Linux the dependencies are the same for the ALSA backend.

### Alsa backend (including Rodio when on linux)
Additionally requires `pkg-config` and `alsa` libs to be installed.

On debian / ubuntu, the following command will install these dependencies :
```shell
apt install libasound2-dev pkg-config
```

Or on fedora the `alsa-lib-devel` package.

### Portaudio backend
Building requires a C compiler, and of-course portaudio.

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
Finally enable the feature in cargo:
```
cargo build --release --features portaudio-backend
```
