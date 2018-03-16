| Type     | Short | Long                | Description                                     | Hint        |
|----------|-------|---------------------|-------------------------------------------------|-------------|
| Option   | c     | cache               | Path to a directory where files will be cached. | CACHE       |
| Flag     |       | disable-audio-cache | Disable caching of the audio data.              |             |
| Required | n     | name                | Device name                                     | NAME        |
| Option   |       | device-type         | Displayed device type                           | DEVICE_TYPE |
| Option   | b     | bitrate             | Bitrate (96, 160 or 320). Defaults to 160       | BITRATE     |
| Option   |       | onevent             |                                                 | PROGRAM     |
| Flag     | v     | verbose             | Enable verbose output                           | PROGRAM     |
| Option   | u     | username            | Username to sign in with                        | USERNAME    |
| Option   | p     | password            | Password                                        | PASSWORD    |
| Flag     |       | disable-discovery   | Disable discovery mode                          |             |
| Option   |       | backend             | Audio backend to use. Use '?' to list options   | BACKEND     |
| Option   |       | device              | Audio device to use. Use '?' to list options  (Only with the portaudio backend)  | DEVICE      |
| Option   |       | mixer               | Mixer to use                                    | MIXER       |
| Option   |       | initial-volume      | Initial volume in %, once connected [0-100]     | VOLUME      |
| Flag     |       | enable-volume-normalisation | Enables volume normalisation for librespot |          |
| Flag     |       | linear-volume      | Enables linear volume scaling instead of logarithmic (default) scaling     |             |