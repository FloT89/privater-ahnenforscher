# Vom Arbeitsstand in ein Stammbaumprogramm

Der Arbeitsstand ist die führende private Datei, solange kein anderes Programm als führender Baum gewählt ist. Daraus schreibst du eine neue GEDCOM-Datei der Version 5.5.1. Sie lässt sich in Programme einlesen, die diese Version unterstützen, etwa Gramps, webtrees, Ahnenblatt oder MyHeritage. Das Plugin meldet sich dort nicht an und überträgt nichts.

Prüfe zuerst den [Arbeitsstand](ausgabe.md). Schreibe unter einem freien Dateinamen mit der Endung .ged und lass den Arbeitsstand unverändert. Ohne Dateiausgabe gib den Text zum Kopieren aus.

## Zuerst auswählen und schützen

1. Übernimm nur Aussagen und Beziehungen mit dem Status `belegt`. Zähle, was wegfällt, und nenne die Zahl.
2. Personen mit dem Status `lebend` oder `unbekannt` heißen in der Datei nur „Geschützte Person“. Ihr Datensatz enthält Kennung und Familienverweise, sonst nichts. Kein Geschlecht, kein Ereignis, keine Notiz und keine Quelle. Eine Trauung, eine Eheangabe und jede Beziehungsnotiz entfallen, sobald eine geschützte Person beteiligt ist.
3. Durchsuche danach **jeden** Satz, Wortlaut, Quellentitel und jede Rolle nach den Namen der geschützten Personen, auch nach Vornamen, Geburtsnamen und Umschreibungen. Steht einer noch darin, halte an und kläre die Stelle in einer Kopie. Gib vorher keine Datei aus.
4. Lebende nur mit Namen aufnehmen, wenn der Nutzer es ausdrücklich für ein privates Programm auf dem eigenen Gerät verlangt. Nie für einen Onlinedienst oder eine Weitergabe.
5. Journal, nächster Schritt, Kurzbelege und private Zusatzfelder gehören nicht in die Datei.

## Aufbau

UTF-8, eine Angabe je Zeile, keine Zeile über 200 Zeichen. So sieht eine kleine erfundene Datei aus.

```text
0 HEAD
1 SOUR AHNENFORSCHER
1 SUBM @U1@
1 GEDC
2 VERS 5.5.1
2 FORM LINEAGE-LINKED
1 CHAR UTF-8
0 @U1@ SUBM
1 NAME Nicht angegeben
0 @I0021@ INDI
1 NAME Klara /Muster/
1 CHR
2 DATE 3 FEB 1861
2 NOTE Datum laut Arbeitsstand: 3. Februar 1861. Klara wurde in Musterdorf getauft.
2 SOUR @Q0011@
3 PAGE Seite 4, Nr. 2
1 DEAT Y
1 FAMC @F0001@
1 REFN P0021
0 @I0022@ INDI
1 NAME Anton /Muster/
1 SEX M
1 DEAT Y
1 FAMS @F0001@
1 REFN P0022
0 @F0001@ FAM
1 HUSB @I0022@
1 CHIL @I0021@
1 NOTE Anton Muster ist für Klara Muster als „Vater laut Taufeintrag“ verzeichnet.
1 SOUR @Q0011@
2 PAGE Seite 4, Nr. 2
0 @Q0011@ SOUR
1 TITL Taufbuch C1
1 NOTE Herkunft: Erfundene Pfarre Musterdorf
0 TRLR
```

- **Kennungen.** Aus P0021 wird I0021. Quellen behalten ihre Nummer. Nur verwendete Quellen aufnehmen. Die eigene Kennung steht zusätzlich unter REFN.
- **Namen.** Der Nachname steht zwischen Schrägstrichen. Bei „geb.“ zählt der Geburtsname, der volle Name kommt in eine Notiz. Der Arbeitsstand hat kein eigenes Feld dafür. Nenne deshalb die Nachnamen, die du angenommen hast, und frage bei Zweifeln.
- **Geschlecht.** Nur eintragen, wenn eine belegte Rolle wie „Mutter“, „Vater“ oder „Ehemann“ es nennt. Nie aus dem Vornamen ableiten.
- **Ereignisse.** Geburt BIRT, Taufe CHR, Tod DEAT, Begräbnis BURI, Konfirmation CONF, Beruf OCCU, Wohnsitz RESI, Auswanderung EMIG, Einwanderung IMMI. Alles andere wird EVEN mit der Ereignisart unter TYPE. Eine Taufe ist keine Geburt. Bei gesichertem Tod ohne eigenes Ereignis genügt DEAT mit dem Wert Y.
- **Orte.** Einen Ort unter PLAC nur angeben, wenn er für dieses Ereignis ausdrücklich genannt ist.
- **Daten.** Monate heißen JAN FEB MAR APR MAY JUN JUL AUG SEP OCT NOV DEC. „Um 1850“ wird ABT 1850, „vor 1900“ BEF 1900, „nach 1900“ AFT 1900, „zwischen 1850 und 1855“ BET 1850 AND 1855. Was sich nicht sicher übertragen lässt, bleibt als kurzer Wortlaut in runden Klammern. Der ursprüngliche Wortlaut steht immer in der Notiz. Nicht in einen anderen Kalender umrechnen.
- **Texte.** Lange Texte mit CONC eine Ebene tiefer fortsetzen und nicht an einem Leerzeichen trennen. Ein Zeilenumbruch wird CONT. Ein @ im Text verdoppeln. Ein erlaubter Wortlaut steht unter der Quelle als DATA mit TEXT darunter.

## Familien

- Eine Familie entsteht nur aus den Eltern, die für **dieses** Kind belegt sind. Geschwister übernehmen keinen Elternteil voneinander und können deshalb in getrennten Familien stehen. Ist dasselbe Paar auch als Paar erfasst, verwende dieselbe Familie.
- Jede Verbindung steht auf beiden Seiten. Zu CHIL gehört FAMC beim Kind, zu HUSB oder WIFE gehört FAMS bei der Person.
- Adoption und Pflege erhalten unter FAMC die Zeile PEDI mit adopted oder foster und eine eigene Familie. Stiefeltern und andere Verbindungen stehen nur als Notiz bei der Person.
- MARR nur bei belegter Ehe. „Ehemann“, „Ehefrau“ und „verheiratet“ genügen. „Braut“, „Bräutigam“, Verlobung, Aufgebot, Partnerschaft und gemeinsame Kinder genügen nicht. Eine Trauung mit Datum gehört nur dann zur Familie, wenn genau ein verheiratetes Paar infrage kommt. Sonst bleibt sie ein Ereignis der Person.
- GEDCOM 5.5.1 kennt je Familie nur HUSB und WIFE. Bei zwei Männern, zwei Frauen oder unbekanntem Geschlecht belegen sie bloß einen technischen Platz.
- Bei mehr als zwei belegten Eltern derselben Art nicht auswählen. Nenne den Widerspruch und lege für jeden Elternteil eine eigene Familie an.

## Danach prüfen

1. Lies die fertige Datei erneut und kontrolliere sie nach [GEDCOM lesen](../../stammbaum-pruefen/references/gedcom.md). Jeder Verweis braucht einen Datensatz und einen Rückverweis. Suche noch einmal nach den Namen geschützter Personen.
2. Nenne die Zahl der Personen, Familien, Aussagen und Quellen, die Auslassungen und die angenommenen Nachnamen. Papierbach ergibt vier Personen, zwei Familien, drei Aussagen und zwei Quellen. Die Trauung vom 14. Oktober 1911 steht bei Marta Lind und Georg Kern. Die Fotonotiz fehlt.
3. Der Nutzer importiert die Datei zuerst in einen **leeren Testbaum**. Ein zweiter Import in einen gefüllten Baum erzeugt meist Dubletten. Manche Programme übernehmen Quellen, Notizen oder die Kennung aus REFN nur teilweise.
4. Vergleiche ein Kind mit beiden Eltern, eine Trauung, eine ungenaue Datierung, einen Umlaut und eine Quelle mit Seitenangabe.
5. Lege fest, wo künftig geändert wird. Bleibt der Arbeitsstand führend, wird nach Änderungen neu exportiert. Wird das Programm führend, dient sein Rückexport der Kontrolle. Eine GEDCOM-Datei lässt sich nicht automatisch in den Arbeitsstand zurückführen.
