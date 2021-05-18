## Rust
Rust **1.48.0 or later** is required to build librespot, we recommend installing rust using [rustup](https://www.rustup.rs/).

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
| `rodiojack-backend` | Audio playback using [JACK](http://www.jackaudio.org/) via [Rodio](https://github.com/RustAudio/rodio). This backend is only supported on linux as is. |
| `sdl-backend`       | Audio playback using [SDL2](https://www.libsdl.org/). |
| `gstreamer-backend` | Audio playback using [GStreamer](https://gstreamer.freedesktop.org/). |
| `with-tremor`       | Vorbis decoding using the fixed-point [Tremor](https://github.com/plietar/rust-tremor) library. |
| `with-vorbis`       | Vorbis decoding using [libvorbis bindings](https://github.com/tomaka/vorbis-rs). |
| `with-dns-sd`       | LAN discovery using avahi or bonjour daemon instead of responding on dns-sd requests itself. Does not work on Windows. For more details see below. |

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
### Rodiojack backend
On debian / ubuntu, the following command will install these dependencies :

```
apt install libjack-dev
```

### GStreamer backend
Building requires a C compiler and an installation of GStreamer **1.x** (so, the old 0.10.x releases _will not work_). It is highly recommended to have _at least_ the gst-plugins-base and gst-plugins-good sets of plugins installed. plugins-bad and plugins-ugly will improve your selection of plugins.

The OS-independent `cargo` build command with GStreamer support is as follows:

```shell
cargo build --release --features gstreamer-backend
```

#### GStreamer on Ubuntu/Debian/Mint/Pop_OS:

```shell
sudo apt install build-essential gstreamer1.0-plugins-good gstreamer1.0-plugins-base libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev
```

For additional plugins, add packages of `gstreamer1.0-plugins-X` replacing `X` with "bad", "ugly", "ffmpeg", etc. in the above command.

Then, to enable the GStreamer backend during your librespot build using cargo:

#### GStreamer on MacOS:

Using Homebrew, you can find gstreamer plugin packages. For example, [here](https://formulae.brew.sh/formula/gst-plugins-bad) is the recipe for the -bad plugins. Here's how you'd install all the main plugin packages:

```shell
brew install gst-plugins-good gst-plugins-bad gst-plugins-ugly
```

This _should_ bring in the -base plugins as well as C development headers as dependencies, but if not, use `brew search` to your advantage to discover additional packages.

#### GStreamer on Windows:

On Windows, you can configure your build toolchain using one of two approaches: the **Visual C++ toolchain** or the **MinGW64 toolchain**. This Wiki does not currently document how to use the Visual C++ toolchain. The MinGW64 toolchain is quite straightforward.

For MinGW64, you should do the following things:

* Install MSYS2 from [here](https://www.msys2.org/).
* Install Rust within MSYS's environment (bash) using `pacman -S mingw-w64-x86_64-rust`.
* Install GStreamer and dependencies within MSYS using `pacman -S mingw-w64-x86_64-gst-plugins-base mingw-w64-x86_64-gst-plugins-good mingw-w64-x86_64-gst-plugins-bad mingw-w64-x86_64-gst-plugins-ugly mingw-w64-x86_64-gstreamer mingw-w64-x86_64-gcc`
* Build librespot normally using `cargo`.
* Copy the librespot.exe binary into the `bin` directory where all your MinGW DLLs are. You may have to copy some DLLs as well.
* If librespot.exe crashes or fails to launch due to missing DLLs, you can always copy them from wherever they are in the MinGW/MSYS folder structure into the same directory as librespot.

It is also possible to use third-party GStreamer builds in many cases, because Windows doesn't care whether compiled .DLL files were built with MinGW or Visual C++. There are official GStreamer binaries for Windows available [here](https://gstreamer.freedesktop.org/data/pkg/windows/) and you can drop the DLLs into the same directory as your librespot.exe to have it pick them up.

As a final option, in case commonly available builds don't have the plugins you're looking for, you can build GStreamer from source. By far, the easiest way to build GStreamer from source on Windows is using MSYS2.

### With DNS-SD

This feature is currently not available for Windows, but we're working on better solutions.

On debian / ubuntu, the following command will install the build dependencies:
```shell
apt install libavahi-compat-libdnssd-dev pkg-config
```

If `with-dns-sd` is enabled, librespot will crash if avahi or bonjour is not running. On the other hand, if `with-dns-sd` was not enabled, librespot might interfere with avahi, bonjour or other librespot instances if running, or even crash on some OSs.

