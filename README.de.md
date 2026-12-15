<p align="center">
  <img src="Resources/Assets.xcassets/AppIcon.appiconset/icon_128x128@2x.png" alt="App-Symbol von Motiv" width="128">
</p>

<h1 align="center">Motiv</h1>

<p align="center">Ein kostenloser, quelloffener Bildbetrachter für macOS. Deine Ordner, deine Bilder.</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6816479220"><strong>Im Mac App Store laden</strong></a>
</p>

<p align="center">
  <a href="https://stefanradermacher.com/projects/motiv">Website</a> ·
  <a href="docs/Motiv-Handbuch.pdf">Handbuch</a> ·
  <a href="README.md">English</a>
</p>

![Motiv vergleicht vier Ansichten von Köln im Raster zwei mal zwei](docs/screenshots/3-vergleich.jpg)

## Worum es geht

Motiv zeigt deine Bilder dort, wo sie liegen: in deinen Ordnern. Ohne Mediathek, ohne Import, ohne Anmeldung. Durchstöbere deine Sammlung, vergleiche Bilder nebeneinander und sieh dir ihre Metadaten an.

Motiv ist ein Betrachter, kein Editor, und verändert deine Dateien nie.

## Funktionen

- **Ordner statt Mediathek:** einen Ordner einmal freigeben und mit allen Unterordnern durchsehen. Oft gebrauchte Ordner werden Favoriten.
- **Vergleichen:** zwei bis vier Bilder nebeneinander mit gekoppeltem Zoom, gleicher Ausschnitt oder gleiche Pixel.
- **Übereinander:** umschalten, stufenlos überblenden oder eine Trennlinie ziehen, um Unterschiede zu finden.
- **Metadaten:** Datei, Aufnahme und EXIF, Ort und Beschreibung in der Seitenleiste.
- **Einzelansicht:** Zoom, Einpassen an Fenster, Breite oder Höhe, Drehen und Spiegeln nur in der Ansicht.
- **Diashow:** im Vollbild mit wählbarem Übergang.
- **Spielt mit dem Mac zusammen:** Bilder in andere Apps ziehen, kopieren, teilen, drucken oder in Vorschau öffnen.
- **Viele Formate:** JPEG, PNG, HEIC, TIFF, GIF, WebP, AVIF, SVG, Kamera-RAW und alles, was macOS sonst lesen kann. Videos erscheinen mit Standbild und öffnen sich im Standardprogramm.

![Die Übersicht mit Ordnern in der Seitenleiste und Miniaturen](docs/screenshots/1-uebersicht.jpg)

![Zwei Bilder im Vergleich mit verschiebbarer Trennlinie](docs/screenshots/4-trennlinie.jpg)

## Voraussetzungen

- macOS 15 oder neuer
- Deutsch und Englisch

Motiv ist kostenlos, mit allen Funktionen. Keine Werbung, keine Abonnements. Die optionalen In-App-Käufe sind freiwillige Trinkgelder und schalten nichts frei.

## Datenschutz

Kein Tracking, keine Analyse, keine Datensammlung. Motiv baut selbst keine Verbindung ins Internet auf; nur das freiwillige Trinkgeld läuft über den App Store. Deine Bilder und Einstellungen bleiben auf deinem Mac. Siehe [Datenschutzerklärung](https://stefanradermacher.com/projects/motiv/datenschutz).

## Dokumentation und Hilfe

- [Handbuch](docs/Motiv-Handbuch.pdf), auch in der App unter „Hilfe“
- [Versionshinweise](CHANGELOG.md)
- [Hilfe](https://stefanradermacher.com/projects/motiv/support)
- [Fehler melden oder Funktion vorschlagen](https://github.com/stefanradermacher/motiv/issues) (bitte keine privaten Fotos anhängen)

## Selbst bauen

Nötig ist Xcode 27 oder neuer. `Motiv.xcodeproj` öffnen und ⌘R drücken, oder ohne Xcode-Oberfläche und ohne Installation:

```sh
./build.sh --no-install
```

Die App liegt dann unter `build/Motiv.app`. Ohne `--no-install` installiert das Skript sie außerdem nach `/Applications`. Ein Entwicklerkonto ist nicht nötig; ein ad hoc signierter Build läuft vollständig, prüft nur keine sensiblen Inhalte. Alles Weitere steht in der [Entwicklerdokumentation](docs/development.md).

Die offizielle fertige App gibt es nur im Mac App Store.

## Lizenz und Kennzeichen

Der Quellcode steht unter der [Apache-Lizenz 2.0](LICENSE). Der Name „Motiv“, das App- und das Dokumentsymbol, die Monogramme und das Skript, das die Symbole zeichnet, sind nicht Teil des lizenzierten Werks; siehe [TRADEMARKS.md](TRADEMARKS.md) und [NOTICE](NOTICE).

---

**[SR Projects](https://stefanradermacher.com/projects/)** · Kleine, schnelle Werkzeuge. Ohne Tracking. Ohne Werbung. Ohne Schnickschnack.

Ebenfalls von SR Projects: [Leser](https://github.com/stefanradermacher/leser), ein PDF-Betrachter für macOS.
