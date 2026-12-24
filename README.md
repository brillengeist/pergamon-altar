![Pergamon Altar](banner.png)

# Pergamon Altar

A seated, narrated tour in VR. In about a quarter of an hour you spend a whole day at the Great Altar of Pergamon, from first light until night. The narration is in English, German or Japanese.

- [Open it in the browser, or download it on itch.io](https://brillengeist.itch.io/pergamon-altar)
- [Downloads on GitHub](https://github.com/brillengeist/pergamon-altar/releases)
- [The tour, hour by hour](https://brillengeist.github.io/pergamon-altar.html)

This repository holds the downloads, not the source code.

## What it runs on

| Headset | File | Tested |
| --- | --- | --- |
| Steam Frame | `android.apk` | yes, with version 0.9.0 |
| Quest 2, 3, 3S and Pro | `android.apk` | not yet |
| Pico and Vive standalone headsets | `android.apk` | not yet |
| PC headsets on Windows, with OpenXR | `windows.zip` | not yet |
| Browser, with mouse or finger | on itch.io | Chrome and Brave on a Mac |
| Browser, with a headset (WebXR) | on itch.io | not yet on a real headset |

If you try it on one of the others, please [open an issue](https://github.com/brillengeist/pergamon-altar/issues) and say what happened.

## Install

**Standalone headsets:** switch on developer mode on the headset, then install the `.apk` with SideQuest or `adb install`.

**Windows:** unpack the `.zip`, connect the headset, start its software (for example SteamVR) and run `pergamon-altar.exe`. Windows may warn about an unknown publisher, because the app is not signed.

## Controls

| | |
| --- | --- |
| Point and trigger, or look for 3 seconds | choose a line on a board |
| Trigger, twice | next stop |
| B or Y | menu: pause, subtitles, list of stops |

## Credits

The voices are computer generated, made with ElevenLabs. AI tools also helped with the code, the graphics and the texts. The sources of the scans, photographs, maps and sounds are in [CREDITS.txt](CREDITS.txt).
