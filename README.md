# FLYERALARM Print Advisor

Ein Claude-Skill, der aus einer Gestaltung und dem passenden FLYERALARM-Datenblatt eine Datei macht, die man direkt hochladen kann. Die Gestaltung darf als PDF, PNG, JPG, TIFF, WebP oder SVG kommen und auch kaputt sein: ohne Beschnitt, in RGB, im falschen Format oder mit Schnittmarken drin.

Der Skill liest die Maße aus dem Datenblatt, prüft das Original, korrigiert die technischen Fehler und liefert ein PDF/X samt kurzem Prüfprotokoll und Vorschau. Am Design selbst ändert er nichts. Tippfehler korrigiert er nur, wenn sie eindeutig sind oder du sie freigibst.

## Was geprüft und repariert wird

Format und Beschnitt rechnet der Skill aus dem Datenblatt nach (Datenformat minus Endformat, je Seite). Fehlt Beschnitt, spiegelt er die Randstreifen nach außen. Eine zu große Seite mit TrimBox schneidet er zu, bei falschem Seitenverhältnis fragt er nach, ob beschnitten, eingepasst oder skaliert werden soll.

Bei den Farben wandelt er RGB, Lab und Sonderfarben nach CMYK (Standard ist ISO Coated v2 300 % von der ECI) und begrenzt den Gesamtfarbauftrag auf 300 %. Schwarzer und grauer Text wird reines K100 und überdruckt. Sonderfarben bleiben nur, wenn das Datenblatt sie für Lack oder Folie verlangt.

Außerdem kontrolliert er Bildauflösung (300 ppi, ab A2 reichen 150), Schriftgröße ab 6 pt, Linienstärken, Sicherheitsabstand, Falzpositionen und versteckte Ebenen. Schriften werden eingebettet, Kommentare und Formularfelder fliegen raus, und am Ende steht ein PDF/X-3 oder, bei Transparenzen, ein PDF/X-4 mit OutputIntent.

Dazu kommt ein Lektorat nach Duden mit deutscher Typografie: Anführungszeichen, Halbgeviertstrich bei Zeitangaben, Telefonnummern nach DIN 5008. Datum und Wochentag rechnet er nach.

Manches kann er nur melden und nicht selbst lösen. Dazu gehören Text, der in den Sicherheitsabstand ragt, Haarlinien, Mini-Schrift und Bilder mit zu wenig Auflösung (Hochrechnen macht nichts schärfer). Die Endkontrolle mit `verify` ersetzt außerdem keinen Acrobat-Preflight. FLYERALARM prüft beim Upload noch einmal.

## Aufbau

```
flyeralarm-druckdaten/SKILL.md   der Skill, inklusive fa_tool.py im Anhang
tools/fa_tool.py                 dasselbe Tool als eigene Datei
```

Der Skill zieht sich `fa_tool.py` beim Start selbst aus dem Anhang seiner SKILL.md. Die Kopie unter `tools/` ist für alle, die das Tool ohne Claude nutzen wollen. Wenn du am Code etwas änderst, dann in der SKILL.md, und die Kopie neu erzeugen:

```bash
awk '/^# >>> fa_tool.py/{f=1;next} /^# <<< fa_tool.py/{f=0} f' flyeralarm-druckdaten/SKILL.md > tools/fa_tool.py
```

## Installation in Claude

Den Ordner `flyeralarm-druckdaten` als ZIP packen und in Claude unter Einstellungen bei den Skills hochladen:

```bash
zip -r flyeralarm-druckdaten.zip flyeralarm-druckdaten
```

Danach reicht ein Satz wie „Mach mir den Flyer druckfertig für FLYERALARM“ mit Datenblatt und Gestaltung im Anhang. Der Skill antwortet in der Sprache und Anrede, die du selbst benutzt, und fragt höchstens einmal nach, wenn etwas wirklich deine Entscheidung ist (Tippfehler, falsches Seitenverhältnis, zu niedrige Auflösung).

## Das Tool ohne Claude

Voraussetzungen sind Ghostscript, Poppler und die ECI-Profile aus `icc-profiles` (unter Debian und Ubuntu per apt), dazu Python 3 mit PyMuPDF, pikepdf, Pillow und NumPy.

```bash
sudo apt-get install -y ghostscript poppler-utils icc-profiles
pip install pymupdf pikepdf pillow numpy
python3 tools/fa_tool.py check-env
```

Auf macOS oder Windows liegen die ICC-Profile nicht am Linux-Standardort. Lade sie bei der ECI (eci.org) herunter und sag dem Tool, wo sie liegen: `export FA_ICC_DIR=/pfad/zu/den/profilen`.

Ein Flyer in DIN A6 mit 1 mm Beschnitt und 4 mm Sicherheitsabstand, Vorder- und Rückseite:

```bash
S="--trim 105 148 --bleed 1 --safe 4 --pages 2"
python3 tools/fa_tool.py inspect vorne.pdf hinten.pdf $S
python3 tools/fa_tool.py build vorne.pdf hinten.pdf -o Flyer_A6_4-4_FA-druckfertig.pdf $S
python3 tools/fa_tool.py verify Flyer_A6_4-4_FA-druckfertig.pdf $S
python3 tools/fa_tool.py proof Flyer_A6_4-4_FA-druckfertig.pdf $S --out vorschau
```

`verify` endet mit Exit-Code 1, wenn noch ein Fehler drin ist. Die weiteren Befehle sind `fixtext` für Tippfehler direkt im Original-PDF und `tiff` für CMYK-TIFFs, falls das Datenblatt TIF verlangt. `python3 tools/fa_tool.py -h` zeigt alle Optionen.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Du darfst den Code nutzen, ändern und weitergeben, auch kommerziell, solange der Lizenzhinweis dabei bleibt.

Eine Abhängigkeit hat strengere Regeln: PyMuPDF steht unter der AGPL-3.0 (oder einer kaufbaren kommerziellen Lizenz von Artifex). Für die eigene Nutzung spielt das keine Rolle. Wer das Tool aber zusammen mit PyMuPDF in ein Produkt packt oder als Dienst anbietet, sollte sich die AGPL-Bedingungen ansehen. Ghostscript (ebenfalls AGPL) wird nur als eigenes Programm aufgerufen. Die ECI-Profile liegen nicht im Repo.

## Hinweis

Das hier ist ein privates Projekt und hat nichts mit der FLYERALARM GmbH zu tun. Der Name steht nur da, weil sich der Skill an deren Datenblättern und Checkliste orientiert.
