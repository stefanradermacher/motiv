# Änderungen

Was sich in Motiv von Version zu Version geändert hat. English version: [CHANGELOG.en.md](CHANGELOG.en.md).

## Unveröffentlicht

### Verbessert

**Standard-App unter macOS 15.** macOS 15 erlaubt Apps aus dem App Store nicht, sich selbst zur Standard-App zu machen. Statt eines Knopfs, der dort nichts bewirkt, zeigen die Einstellungen jetzt, wie es im Finder geht.

## 1.1.3 – 1. Dezember 2026

### Neu

**Bilder ziehen.** Ausgewählte Bilder aus der Übersicht und das gezeigte Bild der Einzelansicht lassen sich in den Finder oder in andere Apps ziehen. Der Finder kopiert oder verschiebt sie wie gewohnt; werden sie verschoben, liest Motiv den Ordner neu ein. In der Einzelansicht geht das, solange das ganze Bild zu sehen ist, sonst verschiebt Ziehen weiter den Ausschnitt.

### Verbessert

**Kopieren mit ⌘C.** Ein einzelnes kopiertes Bild lässt sich jetzt auch direkt in Apps wie Mail, Nachrichten oder Pages einfügen, nicht nur als Datei im Finder.

## 1.1.2 – 26. November 2026

### Neu

**Ordner freigeben per Tastatur.** Hast du ein einzelnes Bild aus dem Finder geöffnet, gibt ⇧⌘O seinen Ordner frei, ⌃⌥⌘O nur bis zum Beenden von Motiv. Beide Befehle stehen auch im Menü „Ablage“.

**Nach dem Freigeben zur Übersicht.** Eine neue Einstellung lässt Motiv nach dem Freigeben eines Ordners zur Übersicht wechseln, mit dem geöffneten Bild markiert. Sonst bleibt Motiv wie bisher beim Bild.

### Verbessert

**Einstellungen in Tabs.** Die Einstellungen sind in „Allgemein“, „Darstellung“ und „Diashow“ aufgeteilt und passen so auch auf kleine Bildschirme.

**Größere Bilder auf MacBooks mit Notch.** Bei „Nur das Bild“ und in der Diashow beginnt das Bild jetzt direkt unter der Notch. Bisher blieb darunter zusätzlich der Platz der ausgeblendeten Symbolleiste frei. Danke an Marcus für den Hinweis.

## 1.1.1 – 4. November 2026

### Behoben

**Scrollbalken in der Diashow.** Auf einem MacBook mit Notch zeigten die Diashow und „Nur das Bild“ rechts einen Scrollbalken, bei breiten Bildern auch unten, obwohl das Bild ins Fenster eingepasst war. Im Vollbild bleibt das Bild jetzt unterhalb der Notch, und Scrollbalken erscheinen dort gar nicht mehr. Danke an Marcus für den Hinweis.

## 1.1 – 26. Oktober 2026

### Neu

**Diashow.** Die Leertaste startet in der Übersicht eine Diashow, ebenso „Darstellung → Diashow“ (⇧⌘F). Sind mehrere Bilder ausgewählt, zeigt sie genau diese, sonst alle Bilder des Ordners ab dem markierten; Videos lässt sie aus. Die Bilder füllen den Bildschirm und wechseln mit einem Übergang nach Wahl: Überblenden (voreingestellt), Schieben, Wischen, Uhrzeiger wie in Star Wars, Kreisblende oder ohne Übergang. Die Leertaste hält an und lässt weiterlaufen, die Pfeiltasten blättern, Esc führt zurück zur Übersicht. In den Einstellungen wählst du, wie lange jedes Bild bleibt (2 bis 10 Sekunden, voreingestellt 4) und ob die Diashow nach dem letzten Bild von vorn beginnt, anhält oder zur Übersicht zurückkehrt. Danke an Marcus für die Idee.

### Verbessert

**Eigene Akzentfarbe.** Motiv hat jetzt eine eigene Akzentfarbe, das Petrol seines Symbols. Ist in den Systemeinstellungen unter „Erscheinungsbild“ die Akzentfarbe „Mehrfarbig“ gewählt, nehmen Knöpfe, Schalter und Auswahl in Motiv diese Farbe an; bei jeder anderen Wahl bleibt es bei der Farbe des Systems.

### Behoben

**Schwarze Miniaturen.** Auf manchen Macs zeigte Motiv die Miniaturen von Fotos aus Apples Kamera-App als schwarze Flächen; die Einzelansicht war richtig. Motiv zeichnet Miniaturen jetzt immer als gewöhnliche Bilder ohne HDR-Angaben.

**Vollbild.** Bei „Nur das Bild“ und in der Diashow reicht das Bild jetzt bis an den oberen Bildschirmrand; zuvor blieb dort ein grauer Streifen für die ausgeblendete Titelleiste.

## 1.0.1 – 14. Oktober 2026

### Neu

**Drucken.** „Ablage → Drucken …“ (⌘P) druckt das gezeigte Bild oder alle ausgewählten, jedes auf einer eigenen Seite. In der Einzelansicht kommt das Bild so gedreht und gespiegelt aufs Papier, wie du es siehst; für breite Bilder ist das Querformat vorgewählt. „Ablage → Papierformat …“ (⇧⌘P) legt Papier und Ausrichtung fest. Videos und weichgezeichnete sensible Bilder druckt Motiv nicht.

**Druckoptionen.** Ein eigener Bereich „Motiv“ im Druckdialog dreht Bilder auf Wunsch automatisch passend zum Papier und bietet Originalgröße nach der Auflösung des Bildes, „Große Bilder verkleinern“ und „Auf Papierformat skalieren“. Motiv merkt sich die Wahl für den nächsten Druck. Ein PDF entsteht über „PDF → In Vorschau öffnen“, denn Motiv selbst schreibt keine Dateien.

### Verbessert

**Trinkgeld.** Können die Preise gerade nicht vom App Store geladen werden, sagt das Fenster „Motiv unterstützen“ das jetzt und bietet „Erneut versuchen“ an.

**Handbuch.** Das Handbuch beschreibt das Drucken, und die letzte Zeile längerer Absätze ist nicht mehr angeschnitten.

## 1.0 – 7. Oktober 2026

Erste Version.
