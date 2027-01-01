# Schmackabra

Rezeptverwaltung für die Küche: eigene Rezepte sammeln, Mengen umrechnen, Einkaufsliste, Drucken, Teilen und Abgleich zwischen deinen
Geräten. Ohne Konto, ohne Anmeldung und ohne Server: Alles liegt auf deinem Rechner und funktioniert dort für sich allein.

![Rezeptsammlung als Liste](bilder/rezepte.png)

## Was Schmackabra kann

**Rezepte sammeln**

- Eigene Rezepte eintragen, mit Vorbereitung, Zubereitung, Serviertipps und Notizen. Jeder Schritt kann Dauer, Temperatur und Ofen-Modus haben.
- Bis zu 10 Bilder je Rezept, aus einer Datei oder der Zwischenablage. Ein Bild kann auch direkt bei einem Arbeitsschritt stehen.
- Kategorien, Küchengeräte, Ernährungsform, Allergene, Nährwerte und Sterne. Eigene Kategorien und Geräte sind möglich.
- Eigene Rezepte oder solche, die du für dich nutzen darfst, auch von Webseiten übernehmen: Adresse einfügen, prüfen, speichern. Die Quelle
  bleibt immer dabei. Bitte beachte das Urheberrecht und die Nutzungsbedingungen der jeweiligen Seite.

**Finden und kochen**

- Nach Namen oder nach Zutaten suchen, nach Kategorien filtern, als Kacheln oder als sortierbare Liste.
- Mengen auf jede Personenzahl umrechnen.
- Helle und dunkle Darstellung.

| Mengen umrechnen | Dunkle Darstellung |
|---|---|
| ![Rezept, umgerechnet auf 6 Stück](bilder/rezept.png) | ![Zubereitung in dunkler Darstellung](bilder/dunkel.png) |

**Einkaufen**

- Zutaten mit einem Klick auf die Einkaufsliste. Gleiche Zutaten werden zusammengezählt, und du siehst, für welches Rezept sie sind.
- Kommen mehr Gäste oder fällt ein Essen aus? Ein Rezept lässt sich auf der Liste auf andere Portionen umstellen oder ganz herunternehmen. Was
  du schon abgehakt oder von Hand eingetragen hast, bleibt stehen.
- Auf Wunsch Übergabe an die Einkaufs-App Bring. Nur dafür ist bei der Einkaufsliste und eigenen Rezepten ein eigener Server nötig, weil
  Bring die Zutaten aus dem Internet abholt. Die Einkaufsliste in Schmackabra selbst braucht keinen.

![Einkaufsliste](bilder/einkaufsliste.png)

**Drucken und teilen**

- Rezepte als PDF im Format A4 mit Bildern, als Text oder als Datei, die andere wieder in Schmackabra einlesen können.
- Als Link, der 30 Tage gilt (mit eigenem Server oder im Heimnetz). Notizen und Sterne bleiben privat.

**Auf mehreren Geräten**

- **Im Heimnetz:** Einschalten, Code mit dem Handy scannen, und Rezepte und Einkaufsliste öffnen sich dort im Browser, solange das
  Programm auf dem Rechner läuft. Zugang hat nur, wer den Code oder den Schlüssel kennt.
- **Überall (freiwillig):** Ein eigener Server hält alle Geräte mit Schmackabra auf demselben Stand. Dafür reicht ein gewöhnlicher Webspace
  mit PHP und einer sicheren Adresse (https). Die Dateien für den Server und eine Anleitung sind im Programm enthalten. Einen zentralen
  Server gibt es nicht.
- **Ohne Server:** Alle Rezepte samt Bildern als Sicherungsdatei speichern und auf einem anderen Rechner einspielen.

| Rezept auf dem Handy | Einkaufsliste auf dem Handy |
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
