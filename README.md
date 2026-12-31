# Privater Ahnenforscher

Familienforschung mit Claude, Schritt für Schritt und mit Belegen. Das Plugin hilft dir, den nächsten Nachweis für deinen Stammbaum zu finden, alte Einträge zu lesen, Verwechslungen zu erkennen und daraus eine Familiengeschichte zu machen. Du brauchst keine Vorkenntnisse.

*Genealogy research with Claude in German: find records in Austria, Germany, Switzerland and Czechia, read old documents, check a GEDCOM file, export your tree and turn it into a family book. [English summary](#english-summary)*

## Ausprobieren

Diese Sätze funktionieren ohne eigene Unterlagen:

- „Starte mit der Übung Papierbach.“
- „Wo kann ich nach einem Wiener Wohnsitz von 1920 suchen?“
- „Auf welches Datum fiel der Pfingstsonntag 1890 im gregorianischen Kalender?“
- „Mach aus der Papierbach-Familie eine GEDCOM-Datei und erkläre mir, was darin steht.“

## Was enthalten ist

| Skill | Wofür |
| --- | --- |
| `stammbaum-start` | Erste Schritte, Familiengespräch, leere Arbeitsmappe, Übung mit einer erfundenen Familie |
| `familienquellen` | Urkunden und Kirchenbücher lesen, Belege vergleichen, gleichnamige Personen trennen |
| `archivsuche` | Den passenden Bestand für Ort, Zeit und Ereignis finden |
| `stammbaum-pruefen` | GEDCOM-Datei prüfen, Dubletten klären, Baum pflegen und sichern |
| `familiengeschichte` | Familienbuch, Handyansicht und GEDCOM-Export aus deinem Arbeitsstand |

Dazu kommt der Recherchedienst „Ahnenforscher“ mit fünf Werkzeugen, die nur lesen: Archivfinder, Historische Ortssuche, Kirchenbuchfinder, Historischer Kalender und Quellenverzeichnis. Er kennt eine Auswahl von Orten und Beständen in Österreich, Deutschland, der Schweiz und Tschechien. Er durchsucht keine Archive live und findet keine Personen.

## Einrichten

In Claude Code:

```text
/plugin install ahnenforscher --marketplace FloT89/privater-ahnenforscher
```

In Claude im Web und in der Desktop-App öffnest du die [Plugin-Seite](https://claude.ai/customize/plugins) und fügst das Plugin dort hinzu. Verbinde den Recherchedienst auf der Seite des Plugins unter „Connectors“. Er braucht weder Konto noch Passwort. Ohne ihn funktioniert alles außer den fünf Werkzeugen.

Familienbuch, Handyansicht, Arbeitsmappe, GEDCOM-Prüfung und GEDCOM-Export erstellt Claude nach den Anleitungen in den Skills. Das Plugin enthält dafür keine Programme. Damit Claude dir Dateien geben kann, muss das Erstellen von Dateien in deinen Einstellungen eingeschaltet sein.

## Wo dein Stammbaum liegt

Es gibt keinen Server für Stammbäume. Dein Baum steht in einer Datei, dem Arbeitsstand. Claude gibt dir nach einer Sitzung eine neue Fassung, die du speicherst und beim nächsten Mal wieder mitgibst. Über den GEDCOM-Export kommt er in ein Stammbaumprogramm deiner Wahl.

## Was das Plugin sendet und ausführt

- **Recherchedienst.** Ein Aufruf geht an `https://ahnenforscher.ftfuture89.com/mcp`. Übertragen werden nur Auswahlwerte wie Ort, Land, Ereignis oder Buchart sowie historische Jahreszahlen, Daten und Altersangaben. Für Namen, Adressen, Dateien und Notizen gibt es keine Eingabefelder. Der Dienst speichert keine Suchhistorie. Beim Betrieb fallen technische Verbindungsdaten an.
- **Keine Programme.** Das Plugin besteht aus Anleitungen, Textvorlagen und Bildern. Wenn Claude für eine Ausgabe selbst Code schreibt und ausführt, geschieht das in deiner Claude-Umgebung und nach deren Einstellungen.
- **Keine Hintergrundarbeit.** Das Plugin enthält keine Hooks, keine Zeitpläne und keine Zugangsdaten. Es veröffentlicht, bestellt und verschickt nichts.
- **Deine Eingaben in Claude** verarbeitet Anthropic nach den Einstellungen deines Kontos. Gib keine Daten Minderjähriger, Adressen, Ausweisnummern oder Passwörter ein. Verwende für Lebende Kürzel.

[Datenschutz / Privacy policy](https://ahnenforscher.florian-tiefenbacher.chatgpt.site/datenschutz) · [Nutzungsbedingungen](https://ahnenforscher.florian-tiefenbacher.chatgpt.site/nutzung)

## Hilfe

- **Die fünf Werkzeuge fehlen.** Verbinde den Dienst auf der Seite des Plugins oder nutze die Archivwege im Skill `archivsuche`.
- **Dein Ort steht nicht in der Auswahl.** Frage nach dem Quellenverzeichnis für das heutige Land.
- **Claude gibt keine Datei aus.** Schalte die Ausführung von Code und das Erstellen von Dateien in den Einstellungen ein oder bitte um eine Tabelle zum Kopieren.
- **Der GEDCOM-Export bricht ab.** Meist steht der Name einer lebenden Person noch in einer Notiz. Kläre die genannte Stelle in einer Kopie.

Weitere Antworten und Kontakt stehen auf der [Hilfeseite](https://ahnenforscher.florian-tiefenbacher.chatgpt.site/hilfe). Bitte schicke keine Stammbäume, Fotos oder Dokumente mit.

KI kann Namen falsch lesen und Menschen verwechseln. Prüfe jede Zuordnung am Original.

## English summary

Privater Ahnenforscher is a German-language plugin for family history research. Five skills cover getting started, reading historical records, planning archive searches, checking a GEDCOM file, and producing a family book, a mobile reading copy or a GEDCOM 5.5.1 export. Claude can answer in your language, while templates and output are in German.

A read-only research service at `ahnenforscher.ftfuture89.com` suggests archives, historical place names and parish registers and converts Julian and Gregorian dates. It receives catalogue choices and historical numbers only, needs no account and does not look up people. The plugin contains instructions, text templates and images only, no programs.

Try: "Start with the Papierbach exercise", "Which records could show where my great-grandfather lived in Vienna in 1920?" or "Convert 18 February 1700 from the Julian to the Gregorian calendar."

## Lizenz

Kostenlos nutzbar und unverändert mit Namensnennung weiterzugeben. Einzelheiten stehen in der [Lizenz](LICENSE). Ein unabhängiges Projekt von Florian Tiefenbacher, ohne Verbindung zu Anthropic. Papierbach ist frei erfunden.
