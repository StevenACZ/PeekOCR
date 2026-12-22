<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="PeekOCR icon">
</p>
<h1 align="center">PeekOCR</h1>
<p align="center">Copy text from anything on your Mac screen.</p>
<p align="center"><strong>English</strong> &nbsp; <a href="README.es.md">Español</a></p>
<p align="center">
  <a href="https://github.com/StevenACZ/PeekOCR/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/PeekOCR?label=release&color=2563eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B-4b5563?logo=apple&logoColor=white" alt="macOS 15 or later">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="MIT license"></a>
  <a href="https://github.com/StevenACZ/PeekOCR"><img src="https://img.shields.io/github/stars/StevenACZ/PeekOCR?label=stars&color=f59e0b" alt="GitHub stars"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/PeekOCR/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac"></a>
  <a href="https://peekocr.stevenacz.com/"><img src="https://img.shields.io/badge/Website-4b5563?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Selecting a paragraph inside an image with PeekOCR and pasting its text">
</p>

## Features

- **Copy text from anything:** select an area of the screen and its text goes to your clipboard. It reads QR codes too.
- **Screenshots:** choose the format, quality, scale and folder.
- **Annotate before you save:** arrows, text, highlights and a freehand pen, with undo and redo.
- **GIF and MP4 clips:** record an area, trim it, save single frames and export.
- **Menus stay open:** the selection dims the screen without closing popovers, menus or hover states.
- **Recent captures:** the last ones are always in the menu bar panel.
- **Pause the shortcuts** from the panel when another app needs them.
- **English and Spanish:** follows your system language, or pick one in Settings.

### Default shortcuts

| Action | Shortcut |
| --- | --- |
| Copy text | `Shift + Space` |
| Screenshot | `Command + Shift + 4` |
| Annotated screenshot | `Command + Shift + 5` |
| Record a clip | `Command + Shift + 6` |

You can change all of them in Settings.

## Install

You need an Apple Silicon Mac (M1 or later) with macOS 15 or later.

**Download:** get the DMG from the [latest release](https://github.com/StevenACZ/PeekOCR/releases/latest), open it and drag PeekOCR to Applications. It is signed and notarized.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask peekocr
```

PeekOCR looks for new versions on GitHub every 30 minutes and when your Mac wakes. You install them with one click, and you can turn the check off in Settings.

## Permissions

- **Screen Recording:** to capture the area you select.
- **Accessibility:** for the global shortcuts.

PeekOCR never asks at launch without context: a guide in the app takes you to each permission. If macOS takes a moment to apply Screen Recording, reopen the app.

## Privacy

Text recognition runs on your Mac. Your captures and their text never leave it, and there are no analytics or accounts. The only connection is the update check on GitHub.

## Build from source

You need Xcode with its command line tools.

```sh
git clone https://github.com/StevenACZ/PeekOCR.git
cd PeekOCR
make tools
make ci-check
```

Then open `PeekOCR.xcodeproj` and run the `PeekOCR` scheme.

## Learn more

- [Development guide](docs/development.md)
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## License

[MIT](LICENSE)
