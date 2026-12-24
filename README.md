# SoundHub

**Play three virtual instruments in the browser with your keyboard.**

![HTML](https://img.shields.io/badge/HTML-9A1218?style=flat-square) ![CSS](https://img.shields.io/badge/CSS-313946?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-475569?style=flat-square)

[Choose an instrument](#choose-an-instrument) · [Run locally](#run-locally) · [Explore the code](#explore-the-code) · [Contributing](#contributing) · [License](#license)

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

## Explore the code

The [landing page](index.html) links to individual instruments. Compare [drum pad input](drumpad-script.js), [piano controls](piano-script.js) and [shamisen interaction](shamisen-app.js). The [assets directory](assets/) holds the supporting media.

## Contributing

When changing a key binding, update both the on-screen label and the keyboard handler. Test repeated presses and switching pages.

## License

This project is open source and available under the MIT license as described in the original project notes.

## Acknowledgments

- Audio samples and instrument sounds
- Cultural research and historical context
- Design inspiration from traditional and modern music interfaces

[Earlier project notes](https://github.com/Parikshit006/SoundHub/blob/80a869d351970ede413f7c15f0dec3a9c4d16df4/README.md)
