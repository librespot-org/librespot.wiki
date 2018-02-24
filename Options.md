| Type     | Short | Long                | Description                                     | Hint        |
|----------|-------|---------------------|-------------------------------------------------|-------------|
| Option   | c     | cache               | Path to a directory where files will be cached. | CACHE       |
| Flag     |       | disable-audio-cache | Disable caching of the audio data.              |             |
| Required | n     | name                | Device name                                     | NAME        |
| Option   |       | device-type         | Displayed device type                           | DEVICE_TYPE |
| Option   | b     | bitrate             | Bitrate (96, 160 or 320). Defaults to 160       | BITRATE     |
| Option   |       | onstart             | Run PROGRAM when playback is about to begin.    |             |
| Option   |       | onstop              | Run PROGRAM when playback has ended.            | PROGRAM     |
| Flag     | v     | verbose             | Enable verbose output                           | PROGRAM     |
| Option   | u     | username            | Username to sign in with                        | USERNAME    |
| Option   | p     | password            | Password                                        | PASSWORD    |
| Flag     |       | disable-discovery   | Disable discovery mode                          |             |
| Option   |       | backend             | Audio backend to use. Use '?' to list options   | BACKEND     |
| Option   |       | device              | Audio device to use. Use '?' to list options  (Only with the portaudio backend)  | DEVICE      |
| Option   |       | mixer               | Mixer to use                                    | MIXER       |
| Option   |       | initial-volume      | Initial volume in %, once connected [0-100]     | VOLUME      |

Taken from here:
https://github.com/librespot-org/librespot/blob/master/src/main.rs#L88