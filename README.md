# Schmackabra

Rezeptverwaltung für die Küche: Rezepte von Webseiten übernehmen oder selbst eintragen, Mengen umrechnen, Einkaufsliste, Drucken, Teilen
und Abgleich zwischen deinen Geräten. Ohne Konto und ohne Anmeldung, deine Rezepte liegen auf deinem Rechner.

![Rezeptsammlung als Liste](bilder/rezepte.png)

## Was Schmackabra kann

**Rezepte sammeln**

- Rezepte von vielen Rezeptseiten übernehmen: Adresse einfügen, prüfen, speichern. Die Quelle bleibt immer dabei.
- Eigene Rezepte eintragen, mit Vorbereitung, Zubereitung, Serviertipps und Notizen. Jeder Schritt kann Dauer, Temperatur und Ofen-Modus haben.
- Bis zu 10 Bilder je Rezept, aus einer Datei oder der Zwischenablage.
- Kategorien, Küchengeräte, Ernährungsform, Allergene, Nährwerte und Sterne. Eigene Kategorien und Geräte sind möglich.

**Finden und kochen**

- Nach Namen oder nach Zutaten suchen, nach Kategorien filtern, als Kacheln oder als sortierbare Liste.
- Mengen auf jede Personenzahl umrechnen.
- Helle und dunkle Darstellung.

| Mengen umrechnen | Dunkle Darstellung |
|---|---|
| ![Rezept, umgerechnet auf 6 Stück](bilder/rezept.png) | ![Zubereitung in dunkler Darstellung](bilder/dunkel.png) |

**Einkaufen**

- Zutaten mit einem Klick auf die Einkaufsliste. Gleiche Zutaten werden zusammengezählt, und du siehst, für welches Rezept sie sind.
- Übergabe an die Einkaufs-App Bring. Für die Einkaufsliste und eigene Rezepte braucht das einen eigenen Server, siehe unten.

![Einkaufsliste](bilder/einkaufsliste.png)

**Drucken und teilen**

- Rezepte als PDF im Format A4, als Text oder als Datei, die andere wieder in Schmackabra einlesen können.
- Als Link, der 30 Tage gilt (mit eigenem Server oder im Heimnetz). Notizen und Sterne bleiben privat.

**Auf mehreren Geräten**

- **Im Heimnetz:** Einschalten, Code mit dem Handy scannen, und Rezepte und Einkaufsliste öffnen sich dort im Browser, solange das
  Programm am Rechner läuft. Zugang hat nur, wer den Code oder den Schlüssel kennt.
- **Überall:** Ein eigener Server hält alle Geräte mit Schmackabra auf demselben Stand. Dafür reicht gewöhnlicher Webspace mit PHP und
  https; Server und Anleitung sind im Programm enthalten. Einen zentralen Server gibt es nicht.
- **Ohne Server:** Alle Rezepte samt Bildern als Sicherungsdatei speichern und auf einem anderen Rechner einspielen.

| Rezept am Handy | Einkaufsliste am Handy |
|---|---|
| <img src="bilder/handy-rezept.png" alt="Rezept im Browser des Handys" width="260"> | <img src="bilder/handy-einkaufsliste.png" alt="Einkaufsliste im Browser des Handys" width="260"> |

**Mit KI, wenn du möchtest**

- KI-Programme wie Claude Code können Rezepte aus Scans, Fotos oder Textdateien eintragen und in deiner Sammlung nach Kochideen suchen.
  Zwei fertige Anleitungen (Skills) dafür liegen bei. Löschen kann die KI nichts. Sie sieht dabei deine Rezepte und Notizen.
- Ohne diese Einrichtung hat keine KI Zugang.

## Herunterladen

| System | Datei |
|---|---|
| Linux Mint ab 22, Ubuntu ab 24.04 | [Schmackabra-Mint-Ubuntu.deb](https://github.com/bany08/schmackabra-downloads/releases/latest/download/Schmackabra-Mint-Ubuntu.deb) |
| Andere Linux-Systeme (64 Bit) | [Schmackabra-Linux.tar.gz](https://github.com/bany08/schmackabra-downloads/releases/latest/download/Schmackabra-Linux.tar.gz) |
| Windows (64 Bit) | [Schmackabra-Windows.zip](https://github.com/bany08/schmackabra-downloads/releases/latest/download/Schmackabra-Windows.zip) |
| macOS ab 11, Apple-Chip | [Schmackabra-macOS-Apple.zip](https://github.com/bany08/schmackabra-downloads/releases/latest/download/Schmackabra-macOS-Apple.zip) |
| macOS ab 11, Intel | [Schmackabra-macOS-Intel.zip](https://github.com/bany08/schmackabra-downloads/releases/latest/download/Schmackabra-macOS-Intel.zip) |

Das Paket für Mint und Ubuntu mit einem Doppelklick installieren. Danach steht Schmackabra im Menü unter „Zubehör“, und neue
Fassungen kommen über die Aktualisierungsverwaltung. Alle anderen Dateien entpacken und Schmackabra starten.

Erprobt ist bisher nur die Linux-Fassung. Die Fassungen für Windows und macOS werden automatisch gebaut und sind noch nicht ausprobiert.

Das Programm ist nicht signiert, deshalb warnen Windows und macOS beim ersten Start:

- **Windows:** „Weitere Informationen“, dann „Trotzdem ausführen“.
- **macOS:** Die Meldung schließen, dann in den Systemeinstellungen unter „Datenschutz & Sicherheit“ auf „Dennoch öffnen“ klicken.

## Nutzung

Schmackabra für Linux, Windows und macOS darf kostenlos benutzt werden.
Verkaufen, verändern oder selbst zum Herunterladen anbieten ist nicht erlaubt.

Copyright © 2026 bany08. Für die verwendeten Bibliotheken und Schriften gelten deren eigene Lizenzen, sie liegen jedem Download bei.
