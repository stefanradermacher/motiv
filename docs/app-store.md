# App-Store-Unterlagen

Vorbereitete Texte und Angaben für den Eintrag in App Store Connect. Zeichenzahlen sind Apples Obergrenzen.

**Stand 15.12.2026:** Schlüsselwörter, Beschreibungseinleitungen und Screenshot-Reihenfolge sind für das nächste Update überarbeitet und noch nicht in App Store Connect eingetragen.

## Grunddaten

| Feld | Wert |
|---|---|
| Name (30) | Motiv – Bildbetrachter (Deutsch), Motiv – Image Viewer (Englisch) |
| Untertitel (30) | Deine Ordner, deine Bilder |
| Bundle-ID | com.stefanradermacher.motiv |
| SKU | motiv-macos |
| Primäre Sprache | Deutsch (zusätzlich Englisch) |
| Kategorie | Foto und Video (zweite: Dienstprogramme) |
| Altersfreigabe | 4+ |
| Preis | Kostenlos, mit In-App-Käufen |
| Copyright | 2026 Stefan Radermacher |
| Mindestens | macOS 15 |
| Support-URL | https://stefanradermacher.com/projects/motiv/support |
| Marketing-URL | https://stefanradermacher.com/projects/motiv |
| Datenschutz-URL | https://stefanradermacher.com/projects/motiv/datenschutz |

Für Englisch (USA und UK) ist „Motiv“ in App Store Connect bereits reserviert. Beide englischen Fassungen heißen deshalb „Motiv – Image Viewer“; der deutsche Eintrag heißt „Motiv – Bildbetrachter“, auf dem Mac selbst bleibt es „Motiv“. Im App Store gibt es weitere Apps mit „Motiv“ im Namen, darunter Shures „MOTIV Video“; das halten wir für unbedenklich.

Der Untertitel ist zugleich der Claim von Motiv, wie „PDFs lesen, sonst nichts“ bei Leser. In englischen Texten heißt es immer „image“, nie „picture“.

## Werbetext (170)

Motiv zeigt deine Bilder dort, wo sie liegen: in Ordnern, schnell und ohne Import. Vergleichen, Informationen, Favoriten. Kostenlos, werbefrei, ohne Datensammlung.

## Beschreibung (4000)

Motiv ist ein kostenloser, quelloffener Bildbetrachter für macOS, der direkt mit deinen Ordnern arbeitet. Durchstöbere deine Bildsammlung, ohne sie in eine Mediathek zu importieren, vergleiche bis zu vier Bilder nebeneinander und untersuche detaillierte Bildmetadaten. Deine Bilder bleiben dort, wo sie sind, und Motiv modifiziert nie eine Datei.

Alle Funktionen sind kostenlos verfügbar. Keine Abonnements, keine Werbung, keine gesperrten Funktionen. Optionale In-App-Käufe sind ausschließlich freiwillige Trinkgelder zur Unterstützung der Entwicklung.

Ordner statt Mediathek
• Freigegebene Ordner und Favoriten in der Seitenleiste, Unterordner als Leiste über den Miniaturen
• Miniaturen in stufenloser Größe, sortiert nach Name, Aufnahmedatum, Änderungsdatum, Größe oder Art
• Auf Wunsch mit allen Unterordnern, gegliedert nach Ordner
• Bild per Namen finden, einfach den Anfang eintippen

Ansehen
• Einzelansicht mit Zoom, Einpassen an Fenster, Breite oder Höhe
• Drehen und Spiegeln nur in der Ansicht – die Datei bleibt unverändert
• Nur das Bild im Vollbild, ohne Leisten und Mauszeiger
• Diashow mit wählbarem Übergang: Überblenden, Schieben, Wischen, Uhrzeiger oder Kreisblende
• Trackpad: mit zwei Fingern blättern, drehen und zoomen

Vergleichen
• Zwei bis vier Bilder nebeneinander, vier als 2 × 2, mit gekoppeltem Zoom
• Gleicher Ausschnitt oder gleiche Pixel, auch bei unterschiedlicher Auflösung
• Übereinander umschalten, stufenlos überblenden oder mit einer Trennlinie vergleichen

Informationen
• Datei, Bild, Aufnahme und EXIF, Ort, Beschreibung und alle Metadaten in der Seitenleiste
• Schnellinfo direkt im Bild
• Orte öffnet Motiv auf Wunsch in Karten

Angenehm im Alltag
• Videos erscheinen mit Standbild und öffnen sich per Doppelklick im Standardprogramm
• In Vorschau öffnen, Öffnen mit, Teilen, im Finder zeigen
• Drucken, ein Bild pro Seite, passend zum Papier gedreht und skaliert
• Ist der Hinweis für sensible Inhalte in macOS eingeschaltet, zeigt Motiv betroffene Bilder weichgezeichnet
• JPEG, PNG, HEIC, TIFF, GIF, WebP, AVIF, SVG, RAW und alles, was macOS lesen kann

Ehrlich und offen
• Kostenlos und quelloffen unter der Apache-Lizenz 2.0
• Keine Werbung, kein Tracking, keine Analyse
• Motiv baut selbst keine Verbindung ins Internet auf; nur das freiwillige Trinkgeld läuft über den App Store. Deine Bilder und Einstellungen bleiben auf deinem Mac

## Schlüsselwörter (100, mit Komma, ohne Leerzeichen)

Fotos,Galerie,Viewer,EXIF,Vergleich,Metadaten,HEIC,RAW,Diashow,Fotografie,Bildbrowser,WebP

## Neue Funktionen (4000)

Für Version 1.1.3. Ausführlich steht alles in `CHANGELOG.md` und `CHANGELOG.en.md`.

Neu in Version 1.1.3

• Bilder aus der Übersicht und der Einzelansicht in den Finder oder in andere Apps ziehen
• Ein mit ⌘C kopiertes Bild lässt sich auch direkt in Mail, Nachrichten oder Pages einfügen

Neu in Version 1.1.2

• Ordner freigeben per Tastatur: ⇧⌘O, nur bis zum Beenden ⌃⌥⌘O
• Auf Wunsch wechselt Motiv nach dem Freigeben eines Ordners zur Übersicht
• Einstellungen in Tabs
• Auf MacBooks mit Notch beginnt das Bild im Vollbild direkt unter der Notch und wird dadurch größer

Behoben in Version 1.1.1

• Auf einem MacBook mit Notch zeigten die Diashow und „Nur das Bild“ Scrollbalken, obwohl das Bild eingepasst war

Neu in Version 1.1

• Diashow: die Leertaste in der Übersicht zeigt die ausgewählten Bilder oder den ganzen Ordner im Vollbild
• Übergänge nach Wahl: Überblenden, Schieben, Wischen, Uhrzeiger oder Kreisblende; die Dauer pro Bild und was nach dem letzten Bild geschieht, legst du in den Einstellungen fest
• Eigene Akzentfarbe, das Petrol des Symbols, wenn in macOS die Akzentfarbe „Mehrfarbig“ gewählt ist

Behoben in Version 1.1

• Auf manchen Macs erschienen die Miniaturen von Fotos aus Apples Kamera-App schwarz
• Bei „Nur das Bild“ blieb oben ein grauer Streifen stehen

Version 1.0.1: Drucken, mit Optionen zum Drehen und Skalieren.
Version 1.0: Erste Version.

## Englische Texte

Für die Sprachen „Englisch (USA)“ und „Englisch (UK)“ in App Store Connect, beide mit denselben Texten und Screenshots.

**Name (30):** Motiv – Image Viewer

**Untertitel (30):** Your folders, your images

**Werbetext (170):**

Motiv displays your images where they are: in folders, fast and without importing. Compare, inspect, keep favorites. Free, ad-free, no data collection.

**Beschreibung (4000):**

Motiv is a free, open-source image viewer for Mac that works directly with your folders. Browse your photo collection without importing it into a library, compare up to four images side by side, and inspect detailed image metadata. Your images stay where they belong, and Motiv never modifies a file.

All features are available for free. No subscriptions, no ads, no locked features. Optional in-app purchases are simply voluntary tips to support development.

Folders instead of a library
• Folders you granted access to and favorites in the sidebar, subfolders as a strip above the thumbnails
• Thumbnails in any size, sorted by name, capture date, modification date, size or kind
• Optionally with all subfolders, grouped by folder
• Find an image by typing the beginning of its name

Viewing
• Single image view with zoom, fit to window, width or height
• Rotate and flip in the view only – the file stays unchanged
• Just the image in full screen, without bars or pointer
• Slideshow with a choice of transitions: dissolve, push, wipe, clock wipe, or iris
• Trackpad: page, rotate and zoom with two fingers

Comparing
• Two to four images side by side, four as 2 × 2, with linked zoom
• Same area or same pixels, even at different resolutions
• Toggle on top of each other, blend smoothly or compare with a split line

Information
• File, image, capture and EXIF, location, description and all metadata in the sidebar
• Quick info right in the image
• Motiv opens locations in Maps on request

Pleasant every day
• Videos appear with a still frame and open in their default app on double-click
• Open in Preview, Open With, Share, Show in Finder
• Printing, one image per page, rotated and scaled to suit the paper
• If Sensitive Content Warning is switched on in macOS, Motiv displays affected images blurred
• JPEG, PNG, HEIC, TIFF, GIF, WebP, AVIF, SVG, RAW and everything macOS can read

Honest and open
• Free and open source under the Apache License 2.0
• No ads, no tracking, no analytics
• Motiv itself never connects to the internet; only the voluntary tip goes through the App Store. Your images and settings stay on your Mac

**Schlüsselwörter (100):**

photo,gallery,browser,picture,EXIF,compare,metadata,HEIC,RAW,slideshow,photography,webp,avif

**Neue Funktionen (4000):**

New in version 1.1.3

• Drag images from the overview and the single image view to the Finder or into other apps
• An image copied with ⌘C can also be pasted right into Mail, Messages, or Pages

New in version 1.1.2

• Grant access to a folder by keyboard: ⇧⌘O, or ⌃⌥⌘O only until Motiv quits
• If you like, Motiv switches to the overview after you grant access to a folder
• Settings in tabs
• On MacBooks with a notch, the image in full screen starts right below the notch and is therefore larger

Fixed in version 1.1.1

• On a MacBook with a notch, the slideshow and “Just the image” showed scroll bars although the image was fitted

New in version 1.1

• Slideshow: in the overview, the space bar displays the selected images or the whole folder in full screen
• A choice of transitions: dissolve, push, wipe, clock wipe, or iris; the time per image and what happens after the last image are set in Settings
• An accent colour of its own, the petrol of the icon, when the accent colour “Multicolour” is chosen in macOS

Fixed in version 1.1

• On some Macs, thumbnails of photos from Apple’s Camera app appeared black
• In “Just the image”, a grey strip remained at the top

Version 1.0.1: Printing, with options to rotate and scale.
Version 1.0: First release.

## In-App-Käufe

Typ für alle drei: Verbrauchsartikel. Sie schalten nichts frei.

| Referenzname | Produkt-ID | Anzeigename | Beschreibung | Preis |
|---|---|---|---|---|
| Trinkgeld Kaffee | com.stefanradermacher.motiv.tip.coffee | Ein Kaffee | Ein kleines Trinkgeld für Motiv. | 1,99 € |
| Trinkgeld Frühstück | com.stefanradermacher.motiv.tip.breakfast | Ein Frühstück | Ein mittleres Trinkgeld für Motiv. | 4,99 € |
| Trinkgeld Abendessen | com.stefanradermacher.motiv.tip.dinner | Ein Abendessen | Ein großzügiges Trinkgeld für Motiv. | 9,99 € |

Als Prüfbild für jeden Artikel dient `screenshots/trinkgeld.png`.

Die Beschreibung darf in App Store Connect höchstens 45 Zeichen lang sein, der Anzeigename 30. Auf Englisch (USA und UK) heißen die Artikel „Coffee“, „Breakfast“ und „Dinner“ mit „A small/medium/generous tip for Motiv.“

Wie bei Leser zeigt das Trinkgeldfenster die Namen aus der App, damit sie der Sprache der App folgen; aus dem Store kommt nur der Preis. Die Namen hier sollten mit denen in der App übereinstimmen, damit Apples Kaufbestätigung zum gedrückten Knopf passt.

## Datenschutzangaben im Fragebogen

„Es werden keine Daten erfasst.“ Motiv sendet nichts an eigene oder fremde Server. Einstellungen, freigegebene Ordner und Favoriten liegen ausschließlich lokal. Die Prüfung auf sensible Inhalte läuft auf dem Mac, Ergebnisse werden weder übertragen noch gespeichert. Käufe wickelt Apple ab.

Dieselbe Aussage steht maschinenlesbar in `Resources/PrivacyInfo.xcprivacy`: kein Tracking, keine Tracking-Domains, keine erfassten Datentypen. Begründungen für „Required Reason APIs“ verlangt Apple nur auf iOS, iPadOS, tvOS, visionOS und watchOS; auf macOS bleibt die Liste leer.

Die Datenschutzerklärung selbst steht auf der Webseite (Datenschutz-URL oben).

## Hinweise für die Prüfung

Deutsch zum Nachlesen; in App Store Connect kommt die englische Fassung darunter.

Motiv ist ein reiner Bild- und Galeriebetrachter und verändert Dateien nie; Drehen und Spiegeln wirken nur in der Ansicht. Es gibt keine Anmeldung, kein Konto und keine Testzugangsdaten.

Zum Testen: „Ordner hinzufügen …“ unten in der Seitenleiste und einen beliebigen Ordner mit Bildern wählen, etwa „Bilder“. Motiv arbeitet mit ganzen Ordnern, weil die Sandbox nach dem Öffnen einer einzelnen Datei nur diese eine Datei lesbar macht. Die Freigabe wird als Nur-Lesen-Bookmark gespeichert; das Entitlement ist `files.user-selected.read-only`.

Sensible Inhalte: Motiv hat das Entitlement `com.apple.developer.sensitivecontentanalysis.client`. Es benutzt damit Apples Framework SensitiveContentAnalysis, und zwar nur, wenn der Benutzer in den Systemeinstellungen unter „Datenschutz & Sicherheit → Hinweis für sensible Inhalte“ die Funktion eingeschaltet hat oder die Kommunikationssicherheit der Bildschirmzeit aktiv ist. Dann zeigt Motiv Bilder und Videostandbilder, die sensible Inhalte enthalten können, weichgezeichnet, bis der Benutzer „Anzeigen“ wählt; ⇧⌘U setzt das bis zum Beenden aus. Bei Kommunikationssicherheit für ein Kind (descriptiveInterventions) zeigt Motiv in der Übersicht eine graue Fläche statt der Miniatur; wird ein solches Bild geöffnet, bedeckt eine bildfüllende Hinweisfläche mit kindgerechten Worten die ganze Ansicht, mit einem Knopf „Zurück“. Weder Anzeigen noch Aussetzen ist dann möglich. Die Prüfung läuft auf dem Mac; nichts wird übertragen oder gespeichert. Ist die Funktion aus, prüft Motiv nichts. Motiv hat bewusst keine eigene Einstellung dafür, es folgt der Systemeinstellung.

Die drei In-App-Käufe sind freiwillige Trinkgelder für die Weiterentwicklung. Sie schalten keine Funktionen frei; alle Funktionen sind ohne Kauf verfügbar. Zu finden sind sie unter „Motiv → Über Motiv“ und „Hilfe → Motiv unterstützen …“.

Standard-App: Motiv fragt an seltenen Stellen, ob es die Standard-App für Bilder werden soll. Die Frage erscheint als schmale Leiste im Fenster, erst nachdem Motiv an drei verschiedenen Tagen benutzt wurde, höchstens zweimal insgesamt mit mindestens 30 Tagen Abstand. Die Umstellung läuft über `NSWorkspace.setDefaultApplication`, macOS fragt für jedes Format selbst nach. In den Einstellungen lässt sich das pro Format festlegen und wieder zurücksetzen; Motiv gibt dann jedes Format der App zurück, die es vorher hatte, sonst Vorschau. RAW-Formate bietet Motiv dabei bewusst nicht an.

Videos erkennt Motiv, spielt sie aber nicht ab; ein Doppelklick öffnet sie im Standardprogramm.

Drucken (neu in 1.0.1): „Ablage → Drucken …“ (⌘P) druckt das gezeigte Bild oder die ausgewählten Bilder; dafür hat Motiv das Entitlement `com.apple.security.print`. Motiv darf weiterhin nur lesen. „Als PDF sichern …“ im PDF-Menü des Druckdialogs braucht Schreibrechte und bleibt deshalb ohne Wirkung; ein PDF entsteht über „PDF → In Vorschau öffnen“.

Diashow (neu in 1.1): In der Übersicht startet die Leertaste eine Diashow im Vollbild, mit den ausgewählten Bildern oder allen Bildern des Ordners; ebenso „Darstellung → Diashow“ (⇧⌘F). Die Leertaste hält an, die Pfeiltasten blättern, Esc beendet sie. Übergang, Dauer pro Bild und das Verhalten nach dem letzten Bild stehen in den Einstellungen.

**Englische Fassung für App Store Connect:**

Motiv is a pure image and gallery viewer and never changes files; rotating and flipping affect the view only. There is no sign-in, no account and no demo credentials.

To test: click “Add Folder …” at the bottom of the sidebar and choose any folder with images, such as “Pictures”. Motiv works with whole folders because the sandbox only makes a single file readable when one file is opened. The folder is kept as a read-only security-scoped bookmark; the entitlement is files.user-selected.read-only.

Sensitive content: Motiv has the entitlement com.apple.developer.sensitivecontentanalysis.client. It uses Apple’s SensitiveContentAnalysis framework only when the user has switched on Sensitive Content Warning under “Privacy & Security” in System Settings, or when Screen Time Communication Safety is active. Motiv then shows images and video still frames that may contain sensitive content blurred until the user chooses “Show”; ⇧⌘U pauses this until Motiv quits. With Communication Safety for a child (descriptiveInterventions), the overview shows a plain grey area instead of the thumbnail; opening such an image covers the whole view with a full-view notice in child-appropriate language and a “Back” button. Neither showing nor pausing is possible then. The analysis runs on the Mac; nothing is transmitted or stored. With the feature off, Motiv analyses nothing. Motiv deliberately has no setting of its own and follows the system setting.

The three in-app purchases are voluntary tips for further development. They unlock no features; everything is available without a purchase. They are under “Motiv → About Motiv” and “Help → Support Motiv…”.

Default app: Motiv occasionally asks whether it should become the default app for images. The question appears as a slim bar in the window, only after Motiv was used on three different days, at most twice in total and at least 30 days apart. The change uses NSWorkspace.setDefaultApplication; macOS asks the user to confirm each format. In Settings this can be set and reset per format; Motiv then gives each format back to the app it had before, otherwise Preview. Camera RAW formats are deliberately not offered.

Videos are recognised but not played; a double-click opens them in their default app.

Printing (new in 1.0.1): “File → Print…” (⌘P) prints the image displayed or the selected images; for this Motiv has the entitlement com.apple.security.print. Motiv still has read-only file access. “Save as PDF…” in the PDF menu of the print dialog needs write access and therefore has no effect; a PDF can be made with “PDF → Open in Preview”.

Slideshow (new in 1.1): in the overview, the space bar starts a full-screen slideshow with the selected images or all images in the folder, as does “View → Slideshow” (⇧⌘F). The space bar pauses, the arrow keys page through the images, and Esc ends it. The transition, the time per image, and what happens after the last image are set in Settings.

## Screenshots

Reihenfolge in App Store Connect ab dem nächsten Update: Übersicht, Vergleich, Trennlinie, Einzelansicht (`1-uebersicht`, `3-vergleich`, `4-trennlinie`, `2-einzelansicht`, englisch entsprechend). Die Dateinamen bleiben.

In `docs/screenshots/`, 2880 × 1800 Pixel, aufgenommen als Fenster mit 1440 × 900 Punkten (`screencapture -o -l <Fenster-ID>`) und als JPEG in Qualität 90 gespeichert, die transparenten Fensterecken auf Weiß; das Prüfbild für die Trinkgelder bleibt PNG:

| Datei | Inhalt |
|---|---|
| 1-uebersicht.jpg | Übersicht von „Köln“ mit Unterordnern, Favorit, Ordnerleiste und markiertem Bild |
| 2-einzelansicht.jpg | ICE in Köln Messe/Deutz mit Aufnahme- und Ortsangaben in der Seitenleiste und Schnellinfo |
| 3-vergleich.jpg | Vier Bilder als 2 × 2: zwei historische Ansichten von Deutz, ein Holzschnitt, die Hohenzollernbrücke bei Nacht |
| 4-trennlinie.jpg | Trennlinie zwischen „Köln von Deutz gesehen“ (schwarzweiß) und der Ponton-Brücke um 1900 (farbig) |
| trinkgeld.png | Fenster „Motiv unterstützen“ mit Preisen, Prüfbild für die In-App-Käufe |

Für den englischen Eintrag derselbe Satz mit englischer Oberfläche in `docs/screenshots/en/` (`1-overview.jpg`, `2-viewer.jpg`, `3-compare.jpg`, `4-split.jpg`), aufgenommen nach `open -a Motiv --args -AppleLanguages "(en)"`.

Die Bilder im Ordner „Köln“ (`Testdateien/Köln`, nicht im Repository) stammen von Wikimedia Commons und sind CC0 oder gemeinfrei. Das Handbuch zeigt dieselben Aufnahmen (1 bis 3).

Das Prüfbild für die Trinkgelder braucht Preise. Die liefert StoreKit nur aus dem App Store oder, beim Start aus Xcode, aus `Config/Motiv.storekit`; in der installierten App steht stattdessen „Ein Trinkgeld ist in der Version aus dem App Store möglich.“ Also Motiv in Xcode mit ⌘R starten und dann „Hilfe → Motiv unterstützen …“ aufnehmen.

## Vor dem Hochladen

Konto-Angaben sind schon von Leser vorhanden:

- [x] Vertrag für kostenpflichtige Apps aktiv, Steuer- und Bankdaten hinterlegt
- [x] Händlerstatus für die EU erklärt (DSA); Name, Anschrift, Telefonnummer und E-Mail erscheinen im App Store
- [x] DAC7-Angaben unter „Geschäftliches → Compliance“

Für Motiv:

- [x] Support- und Datenschutzseite online
- [x] Capability „Sensitive Content Analysis“ an der App-ID (steht im Provisioning-Profil)
- [x] App-Eintrag angelegt (Deutsch „Motiv“, Englisch „Motiv – Image Viewer“); Bundle-ID unter „Identifiers“ registriert (hat Xcode beim Signieren bereits getan)
- [x] Drei Verbrauchsartikel angelegt
- [x] Screenshots erstellt (deutsch und englisch)
- [x] Prüfbild für die Trinkgelder (Start aus Xcode)
- [x] Build-Nummer höher als beim letzten Upload (`./scripts/bump-build.sh`)
- [x] Archiv erstellt, validiert und hochgeladen; beim Archivieren prüfen, dass das Distributionsprofil das Entitlement für sensible Inhalte enthält

## Einreichen

Wie bei Leser ist die Reihenfolge wichtig, weil der erste Verbrauchsartikel nur zusammen mit einer App-Version geprüft wird:

1. Auf der Versionsseite den Build auswählen und „Zur Prüfung hinzufügen“. Das legt einen Übermittlungsentwurf an. Dafür müssen unter „App-Informationen“ Kategorie und Inhaltsrechte gesetzt sein.
2. Auf der Seite jedes In-App-Kaufs „Zur Prüfung hinzufügen“. Sein Status „In Vorbereitung zur Übermittlung“ ist dabei normal.
3. Im Entwurf prüfen, dass Version und alle Käufe enthalten sind, dann „Zur Prüfung übermitteln“.

Version 1.0 (Build 46) mit den drei Trinkgeldern wurde am 27. September 2026 eingereicht; der Stand trägt den Tag `v1.0-build46`.

Nach zwei Rückfragen nach Guideline 2.1 (Video und Antworten, dann wo die In-App-Käufe zu finden sind; die Käufe waren korrekt in der Übermittlung, Antwort mit dem Weg über „Hilfe → Motiv unterstützen …“) ist Motiv 1.0 seit dem 7. Oktober 2026 im App Store: https://apps.apple.com/app/id6816479220. Die Homepage zeigt das Abzeichen und „live · 1.0“; bei einem Update ändert sich dort nur `VERSIONS` in `projects/assets/js/app.js`.

## App-Sandbox in App Store Connect

Unter „Informationen zur App-Sandbox“ steht zu jedem Entitlement eine Begründung. Mit 1.0.1 kommt dazu:

| Entitlement | Nutzungsinformation |
|---|---|
| com.apple.security.print | Used only when the user chooses File → Print… (⌘P) to print the image displayed or the selected images. Motiv hands the images to the macOS print system; it writes no files. |

## Version 1.0.1

Bringt das Drucken nach, das von Anfang an hätte dabei sein sollen, deshalb 1.0.1 und nicht 1.1. Dazu „Erneut versuchen“ im Trinkgeldfenster, wenn die Preise nicht laden. Die drei Trinkgelder sind seit 1.0 freigegeben und müssen nicht erneut eingereicht werden.

1. Archivieren (Xcode: Product → Archive), validieren und hochladen. Die Build-Nummer ist schon erhöht.
2. In App Store Connect unter „macOS-App“ mit „+“ die Version 1.0.1 anlegen.
3. „Neue Funktionen“ auf Deutsch und Englisch eintragen (oben), die Beschreibung um die Zeile zum Drucken ergänzen.
4. Den Build wählen, unter „Informationen zur App-Sandbox“ `com.apple.security.print` mit der Begründung oben ergänzen und den Absatz zum Drucken an die Hinweise für die Prüfung anhängen.
5. „Zur Prüfung hinzufügen“ und übermitteln, den Stand mit `v1.0.1-build<Nummer>` taggen.

Version 1.0.1 (Build 53) wurde am 13. Oktober 2026 eingereicht und am 14. Oktober 2026 veröffentlicht; der Stand trägt den Tag `v1.0.1-build53`.

## Version 1.1

Bringt die Diashow (Wunsch aus GitHub-Issue #1), die eigene Akzentfarbe und zwei Korrekturen: die schwarzen Miniaturen, die ein Nutzer unter macOS 15 und 27.0 gemeldet hat, und den grauen Streifen bei „Nur das Bild“. Eine Version 1.0.2 nur mit der Korrektur der Miniaturen gibt es nicht; sie ist in 1.1 aufgegangen, und der Nutzer prüft mit 1.1. Neue Entitlements gibt es nicht.

1. Archivieren (Xcode: Product → Archive), validieren und hochladen. Build 65 ist der Stand mit allen Änderungen; erst nach weiteren Änderungen `./scripts/bump-build.sh`.
2. In App Store Connect unter „macOS-App“ mit „+“ die Version 1.1 anlegen.
3. „Neue Funktionen“ auf Deutsch und Englisch eintragen (oben), die Beschreibung um die Zeile zur Diashow ergänzen.
4. Den Build wählen und den Absatz zur Diashow an die Hinweise für die Prüfung anhängen.
5. „Zur Prüfung hinzufügen“ und übermitteln, den Stand mit `v1.1-build<Nummer>` taggen.

Version 1.1 (Build 65) wurde am 26. Oktober 2026 eingereicht und freigegeben; der Stand trägt den Tag `v1.1-build65`.

## Version 1.1.1

Behebt die Scrollbalken, die die Diashow und „Nur das Bild“ auf MacBooks mit Notch zeigten (GitHub-Issue #1). Seit 1.1 reichte die Bildfläche im Vollbild bis an den oberen Rand; AppKit rückte den Inhalt dann um die Höhe der Notch ein, das eingepasste Bild war dadurch höher als der sichtbare Bereich. Neue Entitlements oder Texte außer „Neue Funktionen“ gibt es nicht.

1. Archivieren (Xcode: Product → Archive), validieren und hochladen.
2. In App Store Connect unter „macOS-App“ mit „+“ die Version 1.1.1 anlegen und „Neue Funktionen“ auf Deutsch und Englisch eintragen (oben).
3. Den Build wählen, „Zur Prüfung hinzufügen“ und übermitteln, den Stand mit `v1.1.1-build<Nummer>` taggen.

Build 67 wurde vor dem Einreichen über TestFlight auf einem MacBook mit Notch geprüft (Diashow, „Nur das Bild“, Zoomen, Bildlaufleisten immer sichtbar). Version 1.1.1 (Build 67) wurde am 4. November 2026 eingereicht und am selben Tag freigegeben; der Stand trägt den Tag `v1.1.1-build67`.

## Version 1.1.2

Bringt die Tastaturkürzel für „Ordner freigeben …“ (⇧⌘O, ⌃⌥⌘O), die Einstellung „Nach dem Freigeben eines Ordners zur Übersicht wechseln“, die Einstellungen in Tabs und größere Bilder im Vollbild auf MacBooks mit Notch (GitHub-Issue #2: unter der Notch blieb auch der Platz der ausgeblendeten Symbolleiste frei). Neue Entitlements oder Texte außer „Neue Funktionen“ gibt es nicht.

1. Archivieren (Xcode: Product → Archive), validieren und hochladen.
2. In App Store Connect unter „macOS-App“ mit „+“ die Version 1.1.2 anlegen und „Neue Funktionen“ auf Deutsch und Englisch eintragen (oben).
3. Den Build wählen, „Zur Prüfung hinzufügen“ und übermitteln, den Stand mit `v1.1.2-build<Nummer>` taggen.

Build 71 wurde vor dem Einreichen als Ad-hoc-Build auf einem MacBook mit Notch geprüft. Version 1.1.2 (Build 71) wurde am 24. November 2026 eingereicht und am 26. November 2026 freigegeben; der Stand trägt den Tag `v1.1.2-build71`.

## Version 1.1.3

Bringt das Ziehen von Bildern in den Finder und in andere Apps und Bilddaten beim Kopieren eines einzelnen Bildes. Motiv selbst schreibt dabei keine Datei: Kopieren oder Verschieben übernimmt die App, die die Bilder empfängt. Neue Entitlements oder Texte außer „Neue Funktionen“ gibt es nicht.

1. Archivieren (Xcode: Product → Archive), validieren und hochladen.
2. In App Store Connect unter „macOS-App“ mit „+“ die Version 1.1.3 anlegen und „Neue Funktionen“ auf Deutsch und Englisch eintragen (oben).
3. Den Build wählen, „Zur Prüfung hinzufügen“ und übermitteln, den Stand mit `v1.1.3-build<Nummer>` taggen.

Version 1.1.3 (Build 73) wurde am 29. November 2026 eingereicht; der Stand trägt den Tag `v1.1.3-build73`.

## Nach der Freigabe einer neuen Version

- [ ] In `CHANGELOG.md` und `CHANGELOG.en.md` „noch nicht veröffentlicht“ durch das Datum der Freigabe ersetzen.
- [ ] Webseite: In `projects/assets/js/app.js` des Homepage-Repos die Version in `VERSIONS` (Eintrag `motiv`) anpassen und, weil sich `app.js` ändert, den Cache-Breaker `?v=` in allen Seiten hochsetzen.
- [ ] Webseite: Den neuen Abschnitt aus beiden Changelogs in `projects/motiv/neuigkeiten/index.html` übernehmen, oben in den Block der jeweiligen Sprache.
- [ ] Webseite: Haben sich Funktionen, Tastaturkürzel oder gespeicherte Daten geändert, Produktseite, Hilfe und Datenschutz (mit neuem Stand) anpassen. Für 1.0.1: Drucken und ⌘P in der Hilfe, Drucken unter „Teilen und andere Apps“ im Datenschutz. Für 1.1: die Diashow auf der Produktseite und in der Hilfe (Leertaste, ⇧⌘F).
- [ ] Die Änderungen pushen.
- [ ] Für 1.1: dem Nutzer mit den schwarzen Miniaturen Bescheid geben, dass er mit 1.1 prüfen kann.
- [ ] Für 1.1.1: GitHub-Issue #1 (Diashow, Scrollbalken) schließen.

Der Link zum Store (`https://apps.apple.com/app/id6816479220`) bleibt bei Updates gleich.
