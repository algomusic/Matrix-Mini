# Matrix-Mini
A virtual patch-matrix synth for sProject board

The Matrix Mini is an EMS VCS3-inspired monophonic synth with two oscillators, one filter, one envelope, stereo ping-pong delay and stereo reverb. Its 4×4 matrix has 32 implemented A/B routes. It uses the [M16](https://github.com/algomusic/M16) audio libray and the [MultiControl](https://github.com/algomusic/MultiControl) UI library.

The synth targets the blue sProject PCB with ESP32-S3, 8 MB flash and OPI PSRAM. Stereo audio runs at 48 kHz.

The board is fitted with 7 potentiometers, **Dials 1–3** edit the source, and **5–7** edit the destination, and **dial 4** control the connection level. An OLED display is navigated with a rotatoy click encoder. A keyboard comprises 7 capacitive touch pads for triggering notes. The sProject boards has MIDI and Audio Sync in/out sockets.
