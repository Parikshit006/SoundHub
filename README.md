# SoundHub

**Play three virtual instruments in the browser with your keyboard.**

![HTML](https://img.shields.io/badge/HTML-9A1218?style=flat-square) ![CSS](https://img.shields.io/badge/CSS-313946?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-475569?style=flat-square)

[Choose an instrument](#choose-an-instrument) · [Run locally](#run-locally) · [System map](#system-map) · [Recording and replay](#recording-and-replay) · [Source map](#source-map) · [Browser checks](#browser-checks) · [Contributing](#contributing)

SoundHub pairs a shared landing page with three independent browser instruments. Each page owns its input mapping, sound files and visual feedback. The drum pad and piano can also remember the timing of a performance for replay.

## Choose an instrument

| Instrument | Keyboard controls | Source |
| --- | --- | --- |
| Drum pad | Q W E · A S D · Z X C | [Drum pad](drumpad.html) |
| Piano | A S D F G H J K L and semicolon for white keys | [Piano](piano.html) |
| Shamisen | A S D F G | [Shamisen](shamisen.html) |

## Run locally

Serve the repository root so all instruments can load their relative assets.

```sh
python -m http.server 5500
```

Open [SoundHub](http://localhost:5500), select an instrument and interact with the page to enable audio in your browser.

## System map

```mermaid
flowchart TD
 A[Keyboard or pointer] --> B[Instrument handler]
 B --> C[Resolve local sample]
 C --> D[Browser audio]
 B --> E[Visual key feedback]
 B --> F[Timestamped events]
 F --> G[Timed replay]
 D --> H[MediaRecorder capture]
```

## Recording and replay

Two different representations matter when debugging a recording.

| Representation | What it contains | Why it matters |
| --- | --- | --- |
| Recorded events | A key and its offset from the start | The page can replay the interaction using its current sample map. |
| Captured stream | Audio chunks from the recording destination | Browser recording support and routing affect the exported audio. |

Inspect [the drum pad event list](drumpad-script.js) and [the piano replay loop](piano-script.js) side by side. The event arrays retain timing while the stream recorder captures audio. If keys animate during replay but the export is silent, inspect the stream destination before changing the keyboard map.

## Source map

| Page | Interaction logic | Presentation |
| --- | --- | --- |
| [Home](index.html) | [Landing script](script.js) | [Site styles](style.css) |
| [Drum pad](drumpad.html) | [Pad events](drumpad-script.js) | [Pad states](drumpad-style.css) |
| [Piano](piano.html) | [Key mapping](piano-script.js) | [Keyboard layout](piano-style.css) |
| [Shamisen](shamisen.html) | [String input](shamisen-app.js) | [Instrument layout](shamisen-style.css) |

## Browser checks

- Open each instrument through the landing page and confirm its assets load without a missing-file response.
- Compare keyboard and pointer input. Check that the visual active state clears after repeated presses.
- Check an empty recording, a short capture and a second capture in the same session. The second take should start without events from the first.
- If the browser suspends the audio context, interact with the page. If a sample alone is silent, inspect the filename and case in [the sound directory](assets/sounds/).

The sample maps contain relative paths. Hosting from a subdirectory can resolve parent-directory references differently from a site served at the domain root.

## Contributing

When changing a key binding, update both the on-screen label and the keyboard handler. Test repeated presses and switching pages.

## License

This project is open source and available under the MIT license as described in the original project notes.

## Acknowledgments

- Audio samples and instrument sounds
- Cultural research and historical context
- Design inspiration from traditional and modern music interfaces

[Earlier project notes](https://github.com/Parikshit006/SoundHub/blob/80a869d351970ede413f7c15f0dec3a9c4d16df4/README.md)
