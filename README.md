# Schweizer Kündigungsfristen-Verzeichnis (offene Daten)

Kündigungsfristen, Mindestlaufzeiten, erlaubte Kündigungswege und Kündigungsadressen von **152 Schweizer Anbietern** in 14 Branchen. Jede Angabe ist auf der Website oder in den AGB des Anbieters geprüft und mit Link zur Quelle und Prüfdatum versehen.

- **Herausgeber:** [AboQuit.ch](https://www.aboquit.ch/), Kreuzlingen
- **Stand:** 12. Dezember 2026
- **Lizenz:** [CC BY 4.0](LICENSE), frei nutzbar mit Quellenangabe
- **Online durchsuchbar:** [aboquit.ch/verzeichnis](https://www.aboquit.ch/verzeichnis/)
- **Projektseite:** [aboquit.github.io/schweizer-kuendigungsfristen-verzeichnis](https://aboquit.github.io/schweizer-kuendigungsfristen-verzeichnis/)
- **Spiegel auf Codeberg:** [Repository](https://codeberg.org/aboquit/schweizer-kuendigungsfristen-verzeichnis) · [Projektseite](https://aboquit.codeberg.page/schweizer-kuendigungsfristen-verzeichnis/)

## Dateien

| Datei | Inhalt |
| --- | --- |
| [`kuendigungsfristen.csv`](kuendigungsfristen.csv) | die Daten: eine Zeile pro Anbieter, UTF-8, Komma als Trennzeichen |
| [`datapackage.json`](datapackage.json) | Beschreibung der Spalten im Format [Frictionless Data Package](https://datapackage.org/) |
| [`CITATION.cff`](CITATION.cff) | Zitierangaben (GitHub zeigt sie unter «Cite this repository») |
| [`LICENSE`](LICENSE) | Lizenztext CC BY 4.0 |

Direkter Download der CSV: https://raw.githubusercontent.com/aboquit/schweizer-kuendigungsfristen-verzeichnis/main/kuendigungsfristen.csv

## Spalten

| Spalte | Inhalt |
| --- | --- |
| `anbieter` | Name des Anbieters |
| `kategorie` | Branche |
| `frist_kurz` | Kündigungsfrist in Kurzform, z. B. «60 Tage» (leer, wenn sie sich nicht kurz sagen lässt) |
| `kuendigungsfrist` | Frist und Termin im Wortlaut, Deutsch |
| `kuendigungsfrist_fr`, `kuendigungsfrist_it` | dasselbe auf Französisch und Italienisch |
| `mindestlaufzeit` | Mindestlaufzeit, falls der Anbieter eine nennt |
| `kuendigung_per_brief` | `ja`: Kündigung per Brief möglich · `nein`: der Anbieter verlangt einen anderen Weg (Telefon, Chat oder Online-Konto) · `keine Kündigung nötig`: der Vertrag läuft von selbst aus |
| `besonderheiten` | weitere Regeln des Anbieters, getrennt durch « \| » |
| `kuendigungsadresse` | Postadresse für die Kündigung |
| `quelle` | Seite des Anbieters, auf der die Angaben geprüft wurden |
| `geprueft_am` | Datum der Prüfung (JJJJ-MM-TT) |
| `aboquit_seite` | Seite des Anbieters auf aboquit.ch |

## Auszug

| Anbieter | Branche | Frist | Per Brief |
| --- | --- | --- | --- |
| [Swisscom](https://www.aboquit.ch/anbieter/swisscom/) | Telekom & Internet | 60 Tage | ja |
| [Sunrise](https://www.aboquit.ch/anbieter/sunrise/) | Telekom & Internet | 60 Tage | nein, anderer Weg |
| [Salt](https://www.aboquit.ch/anbieter/salt/) | Telekom & Internet | 60 Tage | ja |
| [Yallo](https://www.aboquit.ch/anbieter/yallo/) | Telekom & Internet | 2 Monate | nein, anderer Weg |
| [SBB GA](https://www.aboquit.ch/anbieter/sbb-ga/) | Transport & Clubs | 1 Monat | ja |
| [SBB Halbtax](https://www.aboquit.ch/anbieter/sbb-halbtax/) | Transport & Clubs | 1 Monat | ja |
| [Helsana](https://www.aboquit.ch/anbieter/helsana/) | Krankenkassen | Grundversicherung: Eingang bis letzter Arbeitstag im November · Zusatz: Eingang bis letzter Arbeitstag im September | ja |
| [CSS](https://www.aboquit.ch/anbieter/css/) | Krankenkassen | Grundversicherung: Eingang bis letzter Arbeitstag im November · Zusatz: Eingang bis letzter Arbeitstag im September | ja |
| [Swica](https://www.aboquit.ch/anbieter/swica/) | Krankenkassen | Grundversicherung: Eingang bis letzter Arbeitstag im November, 17 Uhr · Zusatz: Eingang bis letzter Arbeitstag im September, 17 Uhr | ja |
| [AXA](https://www.aboquit.ch/anbieter/axa/) | Versicherungen | 3 Monate | ja |
| [TCS](https://www.aboquit.ch/anbieter/tcs/) | Transport & Clubs | 3 Monate | ja |
| [ACTIV FITNESS](https://www.aboquit.ch/anbieter/activ-fitness/) | Fitness | 2 Monate | ja |
| [PureGym](https://www.aboquit.ch/anbieter/puregym/) | Fitness | 10 Tage | nein, anderer Weg |
| [Beobachter](https://www.aboquit.ch/anbieter/beobachter/) | Medien & Zeitschriften | Auf Laufzeitende | ja |

Alle 152 Anbieter stehen in der CSV-Datei. 12 von ihnen nehmen keine Kündigung per Brief an, bei 3 ist keine Kündigung nötig.

## Anbieter pro Branche

| Branche | Anbieter |
| --- | --- |
| Fitness | 8 |
| Krankenkassen | 15 |
| Versicherungen | 16 |
| Transport & Clubs | 8 |
| Telekom & Internet | 13 |
| Streaming, TV & Digital | 5 |
| Medien & Zeitschriften | 10 |
| Banken | 25 |
| Strom, Gas & Wasser | 13 |
| Kreditkarten | 5 |
| Spenden & Hilfswerke | 18 |
| Vereine & Verbände | 6 |
| Online-Dienste | 1 |
| Versandhandel & Kundenkarten | 9 |

## Rechtlicher Rahmen in der Schweiz

- **Form:** Grundsätzlich ist eine Kündigung an keine Form gebunden (Art. 11 OR). Haben die Parteien eine Form vereinbart, etwa «schriftlich», gilt diese im Zweifel als Voraussetzung für die Gültigkeit (Art. 16 OR). Schriftlich heisst mit eigenhändiger Unterschrift (Art. 13 f. OR). Eine E-Mail genügt nur, wenn der Anbieter sie akzeptiert.
- **Zugang statt Poststempel:** Eine Kündigung wirkt erst, wenn sie beim Anbieter eingetroffen ist. Der Poststempel zählt nicht, ausser der Vertrag sagt etwas anderes. Den Zugang muss im Streitfall beweisen, wer kündigt.
- **Vorgeschriebener Kanal:** Einige Anbieter lassen nur Telefon, Chat oder das Online-Konto zu (Spalte `kuendigung_per_brief` = `nein`). Ob solche Klauseln gegenüber Konsumenten gültig sind (Art. 8 UWG), ist umstritten. Sicher ist, den Kanal des Anbieters zu nutzen und einen Nachweis aufzubewahren.
- **Grundversicherung:** Nach der Mitteilung der neuen Prämie kann man mit einem Monat Frist auf Ende Jahr wechseln; die Kündigung muss also bis Ende November bei der Kasse eintreffen (Art. 7 Abs. 2 KVG, genauer Termin je Kasse in der CSV). Wer mit Prämien oder Kostenbeteiligungen im Rückstand ist, kann erst wechseln, wenn alles bezahlt ist (Art. 64a Abs. 6 KVG).
- **Zusatzversicherung:** Frist und Termin legt der Vertrag fest. Auf das Ende des dritten Versicherungsjahres ist jeder Vertrag mit 3 Monaten Frist kündbar, auch wenn er länger läuft (Art. 35a VVG).
- **Widerruf:** 14 Tage Widerrufsrecht gibt es nur bei Verträgen über CHF 100, die an der Haustür, am Telefon oder ähnlich zustande kamen, nicht bei Versicherungen (Art. 40a ff. OR). Für online abgeschlossene Verträge gibt es kein gesetzliches Widerrufsrecht.

## Checkliste

1. Frist, Termin und Mindestlaufzeit im Vertrag oder in dieser Liste nachsehen.
2. Prüfen, ob der Anbieter Briefe annimmt (Spalte `kuendigung_per_brief`).
3. So früh verschicken, dass die Kündigung vor Fristende ankommt. Bei Einschreiben einige Tage Puffer einplanen.
4. Kunden- oder Vertragsnummer, gewünschtes Enddatum und Unterschrift angeben.
5. Eine Bestätigung mit Enddatum verlangen und aufbewahren.

## Fehler melden

Stimmt eine Angabe nicht mehr? Bitte ein [Issue eröffnen](https://github.com/aboquit/schweizer-kuendigungsfristen-verzeichnis/issues/new) oder an info@aboquit.ch schreiben, am besten mit Link zur aktuellen Seite des Anbieters.

Die Angaben sind sorgfältig geprüft, aber ohne Gewähr, und ersetzen keine Rechtsberatung. Massgebend sind Ihr Vertrag und die AGB des Anbieters. Anbieter ändern ihre Bedingungen; das Prüfdatum steht in jeder Zeile.

## Lizenz und Quellenangabe

Die Daten stehen unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Sie dürfen sie kopieren, verändern und auch kommerziell nutzen, wenn Sie die Quelle nennen und angeben, ob Sie etwas verändert haben.

Quellenangabe als Text:

> Quelle: AboQuit.ch – Schweizer Kündigungsfristen-Verzeichnis, https://www.aboquit.ch/verzeichnis/, CC BY 4.0

Quellenangabe für Websites (HTML):

```html
Quelle: <a href="https://www.aboquit.ch/verzeichnis/">AboQuit.ch – Schweizer Kündigungsfristen-Verzeichnis</a>, <a href="https://creativecommons.org/licenses/by/4.0/deed.de">CC BY 4.0</a>
```

## Über den Herausgeber

[AboQuit.ch](https://www.aboquit.ch/) ist ein Online-Briefservice aus Kreuzlingen: Kündigungen werden online erstellt und per A-Post Plus oder Einschreiben verschickt. Das Verzeichnis entsteht bei der Recherche für die Anbieterseiten von AboQuit und wird dort laufend nachgeführt.

## English summary

Open dataset of notice periods, minimum terms, accepted cancellation channels and postal cancellation addresses for 152 Swiss providers in 14 sectors (telecom, health insurance, insurance, public transport, fitness, banks, utilities, media, charities and more). Each row links to the provider page it was checked against and gives the check date. Notice periods are given in German, French and Italian. Published by AboQuit.ch, Kreuzlingen, Switzerland, under CC BY 4.0. Data as of 12 December 2026.
