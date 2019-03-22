*librespot* supports various audio backends. Multiple backends can be enabled at compile time by enabling the
corresponding cargo feature. By default, only Rodio is enabled.

### Building
A specific backend can selected at runtime using the `--backend` switch.

```shell
cargo build --release --features portaudio-backend
target/release/librespot [...] --backend portaudio
```

The following backends are currently available:
- Rodio (Default)
- ALSA
- PortAudio
- PulseAudio
- JACK
- Pipe

### Usage
Most backends don't require specific setup. Some however do.

#### ALSA 
The right alsa device needs to be passed to `librespot` via the `--device` flag. The alsa terminology of `hw:X,Y` is used, where `X` is the card number, and `Y` is the device number.
```
