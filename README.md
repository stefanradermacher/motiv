<p align="center">
  <img src="Resources/Assets.xcassets/AppIcon.appiconset/icon_128x128@2x.png" alt="Motiv app icon" width="128">
</p>

<h1 align="center">Motiv</h1>

<p align="center">A free, open-source image viewer for Mac. Your folders, your images.</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6816479220"><strong>Download on the Mac App Store</strong></a>
</p>

<p align="center">
  <a href="https://stefanradermacher.com/projects/motiv">Website</a> ·
  <a href="docs/Motiv-Manual.pdf">User Manual</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

![Motiv comparing four views of Cologne in a two by two grid](docs/screenshots/en/3-compare.jpg)

## Overview

Motiv displays your images where they are: in your folders. There is no library, no import and no sign-in. Browse a collection, compare images side by side and inspect their metadata.

It is a viewer, not an editor, and never modifies your files.

> “Motiv” [moˈtiːf] is the German word for the subject of an image.

## Features

- **Folders instead of a library:** grant access to a folder once and browse it with all its subfolders. Mark the ones you need often as favorites.
- **Comparison:** two to four images side by side with linked zoom, showing the same area or the same pixels.
- **On top of each other:** toggle, blend smoothly or drag a split line to spot differences.
- **Metadata:** file, capture and EXIF data, location and description in the sidebar.
- **Single image view:** zoom, fit to window, width or height, rotate and flip in the view only.
- **Slideshow:** full screen with a choice of transitions.
- **Works with your Mac:** drag images to other apps, copy, share, print, or open in Preview.
- **Many formats:** JPEG, PNG, HEIC, TIFF, GIF, WebP, AVIF, SVG, camera RAW and everything else macOS can read. Videos appear with a still frame and open in their default app.

![The overview with folders in the sidebar and thumbnails](docs/screenshots/en/1-overview.jpg)

![Two images compared with a split line that can be dragged](docs/screenshots/en/4-split.jpg)

## Requirements

- macOS 15 or later
- English and German

Motiv is free, with all features included. There are no ads and no subscriptions. The optional in-app purchases are voluntary tips that unlock nothing.

## Privacy

No tracking, no analytics, no data collection. Motiv itself never connects to the internet; only a voluntary tip goes through the App Store. Your images and settings stay on your Mac. See the [privacy policy](https://stefanradermacher.com/projects/motiv/datenschutz).

## Documentation and Support

- [User Manual](docs/Motiv-Manual.pdf), also available in the app under Help
- [Changelog](CHANGELOG.en.md)
- [Support](https://stefanradermacher.com/projects/motiv/support)
- [Report a bug or suggest a feature](https://github.com/stefanradermacher/motiv/issues) (please do not attach private photos)

## Building from Source

You need Xcode 27 or later. Open `Motiv.xcodeproj` and press ⌘R, or build from the command line without installing:

```sh
./build.sh --no-install
```

The app is written to `build/Motiv.app`. Without `--no-install`, the script also installs it in `/Applications`. No developer account is needed; an ad hoc signed build works fully, except that it does not check for sensitive content. Details are in the [development documentation](docs/development.md) (in German).

The official prebuilt app is distributed only through the Mac App Store.

## License and Trademarks

The source code is licensed under the [Apache License 2.0](LICENSE). The name “Motiv”, the app and document icons, the monograms and the script that draws the icons are not part of the licensed work; see [TRADEMARKS.md](TRADEMARKS.md) and [NOTICE](NOTICE).

---

**[SR Projects](https://stefanradermacher.com/projects/)** · Small, fast tools. No tracking. No ads. No nonsense.

Also from SR Projects: [Leser](https://github.com/stefanradermacher/leser), a PDF reader for Mac.
