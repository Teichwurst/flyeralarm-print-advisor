---
name: "flyeralarm-druckdaten"
description: "Macht aus FLYERALARM-Datenblatt + eigener Gestaltung (PDF/PNG/JPG/SVG) eine druckfertige Upload-Datei – Format, Beschnitt, CMYK ISO Coated v2 300 %, PDF/X, Schwarz, Auflösung, Typo-Check."
---

# FLYERALARM-Druckdaten fertig machen

**Input:** Datenblatt von Flyeralarm (PDF/Bild), ggf. Kontext (Produkt, Firmenname, Fakten zum Gegencheck) und die Gestaltung – PDF, PNG/JPG/TIFF/WebP oder SVG, gern auch kaputt (kein/zu wenig Beschnitt, RGB, unscharf, falsches Format, Schnittmarken, Ebenen, Tippfehler).
**Output:** eine Datei, die der Nutzer direkt bei Flyeralarm hochladen kann + kurzes Prüfprotokoll + Vorschau. Sprache und Anrede (Du/Sie) vom Nutzer übernehmen; knapp bleiben.

Rangfolge: Datenblatt > Flyeralarm-Checkliste (Tabelle unten) > Defaults. Nur technisch korrigieren, nie das Design „verbessern“. Inhaltliche Änderungen (Tippfehler) nur nach OK oder wenn eindeutig (Checkpoint).

## 0. Setup (einmal pro Sitzung)
```bash
sudo apt-get update -qq && sudo apt-get install -y -qq ghostscript poppler-utils icc-profiles >/dev/null   # ohne sudo: Befehl ohne sudo bzw. Paketmanager des Systems
pip install -q --break-system-packages pymupdf pikepdf pillow numpy
W=$HOME/fa_job; mkdir -p $W/out
SK=$(find / \( -path /proc -o -path /sys -o -path /usr -o -path /dev \) -prune -o -path '*flyeralarm-druckdaten*' -name SKILL.md -print 2>/dev/null | head -1)
awk '/^# >>> fa_tool.py/{f=1;next} /^# <<< fa_tool.py/{f=0} f' "$SK" > $W/fa_tool.py
python3 $W/fa_tool.py check-env
```
Nennt der Skill-Aufruf ein Basisverzeichnis, dort SKILL.md nehmen. Liegen die ECI-Profile nicht in `/usr/share/color/icc` (z. B. macOS/Windows), den Ordner per `export FA_ICC_DIR=/pfad/zu/den/profilen` setzen; die Profile gibt es kostenlos bei eci.org. Wird keine SKILL.md gefunden: Code aus dem Anhang **unverändert** mit Write nach `$W/fa_tool.py` schreiben – nie nachbauen oder kürzen.
Anhänge finden (Upload-Ordner der Umgebung, z. B. `ls /mnt/user-data/uploads 2>/dev/null; ls`), nach `$W` kopieren, Originale nie ändern. Liegen die Dateien auf dem Rechner des Nutzers und gibt es ein Werkzeug dafür, sie von dort holen; sonst um den Upload bitten.

## 1. Datenblatt → Spezifikation
- Seiten rendern **und ansehen** (Maße stehen oft nur in der Zeichnung): `pdftoppm -r 80 -png DATENBLATT.pdf $W/ds` plus `pdftotext -layout`.
- Herausziehen: Produkt · Endformat B×H mm · Datenformat B×H mm · **Beschnitt je Seite = (Datenformat − Endformat) / 2 selbst rechnen** (die x/z-Beschriftung im Diagramm nicht blind zuordnen; ungleich je Seite → `--bleed L,R,O,U`) · Sicherheitsabstand (ab Endformat nach innen) · Seitenzahl + Reihenfolge (z. B. S.1 Vorderseite, S.2 Rückseite) · Ausrichtung · Falzart/-positionen · Farbigkeit (4/4, 4/0, Sonderfarben) · Veredelung · PDF-Standard · Profil · Dateiformat · Besonderheiten (Rückenstärke, Stanzkontur, Bohrlöcher …).
- Fehlt etwas, gilt die Flyeralarm-Checkliste:

| Punkt | Standard |
|---|---|
| Profil | ISO Coated v2 300 % (ECI) → `--profile isocoated300`; Werbetechnik/Plakate im Digitaldruck: ISO Coated v2 (ECI) → `--profile isocoated` |
| Gesamtfarbauftrag | max. 300 % → `--tac 300` |
| PDF | PDF/X-3 oder X-4 → `--pdfx auto` (X-3; bei Transparenzen X-4, damit Text/Vektoren bleiben). Verlangt das Datenblatt ausdrücklich nur X-3 → `--pdfx 3` (Seiten mit Transparenz werden dann gerastert – dem Nutzer sagen) |
| Auflösung | 300–356 ppi, ab DIN A2 100–150 ppi (`--minppi 150`) |
| Text | min. 6 pt; schwarzer Text = reines K100, überdruckend |
| Linien | positiv ≥ 0,25 pt, negativ (hell auf dunkel) ≥ 0,5 pt |
| Sonst | keine Schnitt-/Passermarken, keine Rahmen am Rand (wenn gewollt ≥ 4 mm), Hintergründe bis Datenformat, keine Hilfs-/Stanz-/Vorlagenebenen, keine Verschlüsselung, keine Seitendrehung |

- Spec als Variable: `S="--trim 105 148 --bleed 1 --safe 4"` (+ `--pages 2`, `--folds 99,198`, `--minppi 150`, `--tac 300` nach Bedarf). Spec einmal in einer Zeile an den Nutzer spiegeln.

## 2. Original analysieren
```bash
cd $W && python3 fa_tool.py inspect IN... $S --json out/inspect.json
python3 fa_tool.py proof IN... $S --out out/proof_orig --tiles
```
- `inspect` liefert je Seite den Modus (datenformat | endformat | trimbox | scaled | oversize | rotated | mismatch) und Befunde: Beschnitt, RGB/Lab/Sonderfarben, Transparenz, Farbauftrag, Bild-ppi, Schriften, Text < 6 pt bzw. außerhalb Sicherheitsabstand, Haar-/Negativlinien, Ebenen, Formulare.
- **Alle** `pNN_overlay.png` (rot = Beschnitt/Schnittkante, grün gestrichelt = Sicherheitsabstand, blau = Falz) und die 300-dpi-Kacheln `pNN_kachel_*.png` ansehen. Visuell prüfen: Rahmen/Linien nah an der Schnittkante (< 4 mm wirkt schief), sichtbare Schnittmarken/Stanz-/Vorlagenebenen, Wichtiges im Sicherheitsabstand oder über einer Falz, Unschärfe/Pixel/JPEG-Artefakte (v. a. bei Text), weiße Ränder, Seitenreihenfolge/kopfstehende Rückseite, Platzhalter („Lorem ipsum“, „XXX“), Wasserzeichen von Bildagenturen.

## 3. Lektorat
Basis: `out/proof_orig/text.txt`; Text in Bildern/Pfaden aus den Kacheln lesen.
- Rechtschreibung, Grammatik, Zeichensetzung (Duden), Tippfehler, doppelte Wörter/Leerzeichen.
- Typografie: „deutsche Anführungszeichen“, Apostroph ’, Halbgeviertstrich – bei Bis-Angaben (9–18 Uhr), Telefonnummern einheitlich nach DIN 5008 (07751 123456 / +49 7751 123456), Euro-Schreibweise einheitlich.
- Fakten: Datum ↔ Wochentag mit Python prüfen; Uhrzeiten, Preise, Adresse, PLZ/Ort, URL/E-Mail, Firmen-/Produktnamen gegen den Kontext des Nutzers. Fehlende Pflichtangaben (Veranstalter, Teilnahmebedingungen …) nur als Hinweis.
- Keine Stil-Umschreibungen, solange der Nutzer nicht fragt.

## 4. Checkpoint (höchstens einmal fragen)
Befunde kompakt an den Nutzer als Tabelle: Seite | Problem | Lösung (automatisch / brauche dich).
- **Automatisch, ohne Frage:** Beschnitt ergänzen/zuschneiden, Schnittmarken weg, RGB/Lab → CMYK, Sonderfarben → CMYK (außer Datenblatt verlangt sie), Farbauftrag begrenzen, schwarzer/grauer Text → reines K, Überdrucken, Schriften einbetten, ausgeblendete Ebenen/Kommentare/Formulare weg, Rotation, PDF/X + OutputIntent.
- **Frage nötig** (Rückfrage-Werkzeug der Umgebung, falls vorhanden, sonst im Chat; empfohlene Option zuerst): Tippfehler-Korrekturen (Liste; Default „alle eindeutigen korrigieren“), falsches Format/Seitenverhältnis (`--fit cover` beschneiden / `contain` einpassen / `scale`), zu große Seite ohne TrimBox (`--fit center` nach Sichtprüfung der Vorschau), Bilder < 150 ppi, sichtbare Hilfsebenen.
- **Nur melden** (nicht automatisch lösbar → in der Quelle fixen oder bewusst so drucken): Text außerhalb Sicherheitsabstand, Haarlinien, Text < 6 pt, Rahmen < 4 mm, nicht eingebettete Nicht-Standard-Schrift (Font-Datei anfordern).
- Nutzer antwortet nicht/Lauf ist unbeaufsichtigt: eindeutige Tippfehler korrigieren, mehrdeutige lassen, sonst Standard – alles im Protokoll markieren.
- Nichts Entscheidungsbedürftiges → ohne Frage weiter.

## 5. Korrigieren
- Tippfehler im **Original** (vor dem Build): `python3 fa_tool.py fixtext IN.pdf -o IN_fix.pdf --page N --old "Freitga" --new "Freitag"` – setzt den ganzen Textspan mit gleicher Schrift, Größe und exakter Farbe neu. Danach Ausschnitt vorher/nachher rendern und ansehen (Laufweite, Überlappung, Hinweis auf Ersatzschrift). Text in Pfaden/Bildern geht so nicht → dem Nutzer sagen.
- Rastergestaltung < 150 ppi mit viel Text: anbieten, den Text als Vektor neu zu setzen (nur mit OK). Sonst ehrlich: Hochrechnen macht nicht schärfer.

## 6. Bauen
```bash
python3 fa_tool.py build IN... -o out/NAME.pdf $S [Optionen]
```
Mehrere Dateien in der Reihenfolge des Datenblatts angeben (Vorderseite zuerst); `--select 1,2` wählt Seiten aus.

| Option | Wann |
|---|---|
| `--pdfx auto\|3\|4` | siehe Checkliste |
| `--profile isocoated300\|isocoated\|psocoated3\|psouncoated3\|PFAD.icc` | laut Datenblatt |
| `--fit cover\|contain\|center\|scale` | nur nach Checkpoint |
| `--keep-spots` | nur wenn das Datenblatt Sonderfarben/Veredelung verlangt; Farbnamen exakt laut Datenblatt |
| `--drop-layers "Stanz,Bemaß,Vorlage"` | sichtbare Hilfsebenen entfernen |
| `--no-upscale` | Nutzer will kein Hochrechnen von Rasterbildern |
| `--no-overprint` | schwarzer Text soll nicht überdrucken (selten) |

Was `build` macht: je Datei schwarzen/grauen Text → reines K, Ghostscript → CMYK (Bilder perzeptiv, Vektoren relativ farbmetrisch mit Tiefenkompensierung; vorhandenes DeviceCMYK bleibt 1:1), ausgeblendete Ebenen/Kommentare/Formulare raus, Schriften einbetten → Farbauftrag begrenzen → Seite auf Datenformat (TrimBox zuschneiden; fehlender Beschnitt wird aus den Randstreifen gespiegelt) → PDF/X mit OutputIntent → K100-Text überdruckend.

## 7. Endkontrolle (Pflicht)
```bash
python3 fa_tool.py verify out/NAME.pdf $S        # Exit 1 = FEHLER
python3 fa_tool.py proof out/NAME.pdf $S --out out/proof_final
```
- Ziel: 0 FEHLER, sonst zurück zu 5/6.
- `pNN_overlay.png` und `pNN_endformat.png` ansehen und mit dem Original vergleichen: nichts verschoben oder verloren, Spiegel-Beschnitt unauffällig, Farben plausibel, Text nicht gerastert (außer bewusst bei X-3), Rückseite richtig herum.
- Verlangt das Datenblatt TIF/JPG: `python3 fa_tool.py tiff out/NAME.pdf --out out/tif` (CMYK, 300 dpi, ICC eingebettet).

## 8. Liefern
- Dateiname: `<Kunde>_<Produkt>_<Format>_<Farbigkeit>_FA-druckfertig.pdf`, z. B. `Mustermann_Flyer_A6_4-4_FA-druckfertig.pdf`.
- Das PDF und die Endformat-Vorschau an den Nutzer übergeben (Datei-Werkzeug der Umgebung, sonst Pfad nennen).
- Kurzes Protokoll im Chat: was korrigiert wurde, was offen bleibt (Warnungen mit Seite), Hinweis: nach dem Upload die Vorschau im Flyeralarm-Kundenkonto checken (Veredelungen erscheinen dort magenta). Keine Schrittnacherzählung.
- Will der Nutzer die Datei in einem bestimmten Ordner und ist der erreichbar: zusätzlich dort ablegen.

## Sonderfälle
- **Falzflyer:** Datenformat = offener Bogen. `--folds` = Falzpositionen ab linker Schnittkante der Außenseite (Innenseite wird gespiegelt eingezeichnet). Wickelfalz: einklappende Seite ist schmaler – Maße aus dem Datenblatt; nichts Wichtiges über die Falz.
- **Visitenkarten/kleine Formate:** Sicherheitsabstand strikt, Schrift ≥ 6 pt.
- **Plakate/Werbetechnik ab A2:** `--minppi 150`, Profil laut Datenblatt.
- **Veredelung (Spot-Lack, Folie):** Datenblatt genau folgen (eigene Datei/Seite oder Sonderfarbe mit exaktem Namen, 100 %, überdruckend); im Zweifel den Nutzer fragen; mit `--keep-spots` bauen.
- **Broschüren:** Umschlag und Innenteil getrennt; das Umschlag-Datenformat hängt von der Rückenstärke ab (Tabelle im Datenblatt).
- **Mehrere Motive/Sorten:** je Motiv eine eigene Datei.

## Grenzen (offen sagen)
Hochrechnen erzeugt keine Details. Haarlinien, Sicherheitsabstand und Mini-Schrift werden nicht automatisch verschoben. Text in Pfaden/Bildern lässt sich nicht per `fixtext` ändern. PDF/X-3 + Transparenz → betroffene Seite wird mit 600 dpi gerastert. Weiß auf Überdrucken wird nur gezählt (INFO UEBERDRUCKEN) – visuell gegen das Original prüfen. Kein Acrobat-Preflight: `verify` prüft die Kernpunkte, Flyeralarm prüft beim Upload noch einmal.

## Anhang: fa_tool.py (nicht lesen – nur per Setup extrahieren)
```python
# >>> fa_tool.py
#!/usr/bin/env python3
"""fa_tool.py - Druckdaten fuer FLYERALARM pruefen, reparieren, verifizieren.

Befehle:
  check-env                         Abhaengigkeiten pruefen
  inspect IN... [spec]              Preflight des Originals (JSON + Klartext)
  proof   IN... [spec] --out DIR    Vorschau-PNGs mit Beschnitt/Endformat/Sicherheitslinien + Textauszug
  build   IN... -o OUT [spec]       Komplett-Pipeline -> druckfertiges PDF/X
  verify  OUT [spec]                Endkontrolle (Exit 1 bei FEHLER)
  fixtext IN -o OUT --page N --old A --new B   Tippfehler im Original-PDF korrigieren
  tiff    OUT --out DIR             CMYK-TIFF (300 dpi, ICC eingebettet), falls Datenblatt TIF verlangt

spec: --trim W H (Endformat mm)  --bleed B | L,R,T,B (mm/Seite)  --safe S (mm)
      [--tac 300] [--minppi 300] [--pages N] [--folds x1,x2 (mm ab linker Schnittkante, Seite 1)]
"""
import argparse, json, math, os, shutil, subprocess, sys, tempfile, zlib
from pathlib import Path

try:
    import numpy as np
    import pikepdf
    import pymupdf as fitz
    from PIL import Image, ImageCms, ImageDraw, ImageFilter, ImageOps
except ImportError as e:  # pragma: no cover
    sys.exit(f"Fehlende Python-Pakete ({e}). Installieren: pip install --break-system-packages pymupdf pikepdf pillow numpy")

MM = 72 / 25.4
ICC_DIR = Path(os.environ.get("FA_ICC_DIR", "/usr/share/color/icc"))
PROFILES = {  # key: (Datei, OutputCondition, OutputConditionIdentifier)
    "isocoated300": ("ISOcoated_v2_300_eci.icc", "ISO Coated v2 300% (ECI)", "FOGRA39"),
    "isocoated": ("ISOcoated_v2_eci.icc", "ISO Coated v2 (ECI)", "FOGRA39"),
    "psocoated3": ("PSOcoated_v3.icc", "PSO Coated v3", "FOGRA51"),
    "psouncoated3": ("PSOuncoated_v3_FOGRA52.icc", "PSO Uncoated v3 (FOGRA52)", "FOGRA52"),
}
RASTER = {".png", ".jpg", ".jpeg", ".tif", ".tiff", ".webp", ".bmp", ".gif"}
PROCESS = {"Cyan", "Magenta", "Yellow", "Black", "None", "All"}
TOL = 0.6  # mm Toleranz Formatvergleich


# ----------------------------------------------------------------- Helfer
def log(*a):
    print(*a, file=sys.stderr)


def run(cmd):
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode != 0:
        raise RuntimeError(f"Befehl fehlgeschlagen: {' '.join(map(str, cmd))}\n{r.stdout[-2000:]}\n{r.stderr[-2000:]}")
    return r.stdout


def icc_path(key):
    if os.path.isfile(key):
        return Path(key)
    p = ICC_DIR / PROFILES[key][0]
    if not p.exists():
        sys.exit(f"ICC-Profil fehlt: {p}\nInstallieren: sudo apt-get update && sudo apt-get install -y icc-profiles")
    return p


def add_spec_args(ap):
    ap.add_argument("--trim", nargs=2, type=float, required=True, metavar=("W", "H"), help="Endformat in mm")
    ap.add_argument("--bleed", required=True, help="Beschnittzugabe mm pro Seite, oder L,R,T,B")
    ap.add_argument("--safe", type=float, required=True, help="Sicherheitsabstand mm (ab Endformat nach innen)")
    ap.add_argument("--tac", type=float, default=300)
    ap.add_argument("--minppi", type=float, default=None, help="Default 300, ab DIN A2 150")
    ap.add_argument("--pages", type=int, default=None, help="erwartete Seitenzahl")
    ap.add_argument("--folds", default="", help="Falzpositionen mm ab linker Schnittkante (Seite 1), z. B. 99,198")


def make_spec(a):
    b = [float(x) for x in str(a.bleed).split(",")]
    if len(b) == 1:
        b = b * 4
    if len(b) != 4:
        sys.exit("--bleed: 1 oder 4 Werte (L,R,T,B)")
    tw, th = a.trim
    minppi = a.minppi or (150 if tw * th >= 420 * 594 * 0.98 else 300)
    folds = [float(x) for x in a.folds.split(",") if x.strip()] if getattr(a, "folds", "") else []
    return dict(tw=tw, th=th, bl=b[0], br=b[1], bt=b[2], bb=b[3], dw=tw + b[0] + b[1], dh=th + b[2] + b[3],
                safe=a.safe, tac=a.tac, minppi=minppi, pages=a.pages, folds=folds)


def approx(a, b, tol=TOL):
    return abs(a - b) <= tol


def aspect_match(w, h, spec):
    """-> 'daten' | 'end' | 'rot' | None (naechstliegendes Seitenverhaeltnis, Toleranz 1 %)"""
    ar = w / h
    c = {"daten": spec["dw"] / spec["dh"], "end": spec["tw"] / spec["th"]}
    c["rot_d"], c["rot_e"] = 1 / c["daten"], 1 / c["end"]
    best = min(c, key=lambda k: abs(ar - c[k]) / c[k])
    if abs(ar - c[best]) / c[best] > 0.01:
        return None
    return "rot" if best.startswith("rot") else best


class Report:
    def __init__(self):
        self.items = []

    def add(self, level, page, code, msg):
        self.items.append(dict(level=level, page=page, code=code, msg=msg))

    def has_errors(self):
        return any(i["level"] == "FEHLER" for i in self.items)

    def text(self):
        if not self.items:
            return "Keine Befunde."
        order = {"FEHLER": 0, "WARNUNG": 1, "INFO": 2}
        out = []
        for i in sorted(self.items, key=lambda x: (order[x["level"]], x["page"] or 0)):
            pg = f"S.{i['page']}" if i["page"] else "Datei"
            out.append(f"[{i['level']}] {pg} {i['code']}: {i['msg']}")
        return "\n".join(out)


# ------------------------------------------------------- Rohdaten-Zugriff
def raw_box(rpage, name):
    pg = pikepdf.Page(rpage) if not isinstance(rpage, pikepdf.Page) else rpage
    return [float(v) for v in getattr(pg, name.lower())]


def vis_rect(fpage, rpage, boxname):
    """PDF-Box (unten links) -> sichtbare PyMuPDF-Koordinaten (oben links, inkl. Rotation)."""
    cx0, cy0, cx1, cy1 = raw_box(rpage, "CropBox")
    x0, y0, x1, y1 = raw_box(rpage, boxname)
    return fitz.Rect(x0 - cx0, cy1 - y1, x1 - cx0, cy1 - y0) * fpage.rotation_matrix


def has_box(rpage, name):
    obj = rpage.obj if isinstance(rpage, pikepdf.Page) else rpage
    while obj is not None:
        if f"/{name}" in obj:
            return True
        obj = obj.get("/Parent")
    return False


def detect_geometry(fpage, rpage, spec, fit=None):
    """Bestimmt, wo das Endformat in der Quellseite liegt."""
    W, H = fpage.rect.width / MM, fpage.rect.height / MM
    tw, th, dw, dh = spec["tw"], spec["th"], spec["dw"], spec["dh"]
    g = dict(w_mm=round(W, 2), h_mm=round(H, 2), mode=None, trim=None, note="")
    if has_box(rpage, "BleedBox"):
        g["bleedrect"] = vis_rect(fpage, rpage, "BleedBox") & fpage.rect
    if has_box(rpage, "TrimBox"):
        t = vis_rect(fpage, rpage, "TrimBox") & fpage.rect
        if t.width < fpage.rect.width - 0.3 * MM or t.height < fpage.rect.height - 0.3 * MM:
            tW, tH = t.width / MM, t.height / MM
            if approx(tW, tw) and approx(tH, th):
                g.update(mode="trimbox", trim=t)
            elif approx(tW, th) and approx(tH, tw):
                g.update(mode="rotated", note=f"TrimBox {tW:.1f}x{tH:.1f} mm ist gedreht zum Endformat")
            elif abs(tW / tH - tw / th) < 0.01 * tw / th:
                g.update(mode="scaled", trim=t, note=f"TrimBox {tW:.1f}x{tH:.1f} mm, proportional skaliert")
            else:
                g.update(mode="mismatch", trim=t, note=f"TrimBox {tW:.1f}x{tH:.1f} mm passt nicht zu {tw}x{th} mm")
            return finish_geometry(g, fpage, spec, fit)
    r = fpage.rect
    if approx(W, dw) and approx(H, dh):
        g.update(mode="datenformat", trim=fitz.Rect(r.x0 + spec["bl"] * MM, r.y0 + spec["bt"] * MM,
                                                     r.x1 - spec["br"] * MM, r.y1 - spec["bb"] * MM))
    elif approx(W, tw) and approx(H, th):
        g.update(mode="endformat", trim=fitz.Rect(r))
    elif (approx(W, dh) and approx(H, dw)) or (approx(W, th) and approx(H, tw)):
        g.update(mode="rotated", note=f"Seite {W:.1f}x{H:.1f} mm ist hoch/quer vertauscht")
    elif aspect_match(W, H, spec) == "end":
        g.update(mode="scaled", trim=fitz.Rect(r), note=f"Seite {W:.1f}x{H:.1f} mm = Endformat-Proportion, wird skaliert")
    elif aspect_match(W, H, spec) == "daten":
        s = r.width / (dw * MM)
        g.update(mode="scaled", trim=fitz.Rect(r.x0 + spec["bl"] * MM * s, r.y0 + spec["bt"] * MM * s,
                                                 r.x1 - spec["br"] * MM * s, r.y1 - spec["bb"] * MM * s),
                 note=f"Seite {W:.1f}x{H:.1f} mm = Datenformat-Proportion, wird skaliert")
    elif W > dw and H > dh:
        c = fitz.Point((r.x0 + r.x1) / 2, (r.y0 + r.y1) / 2)
        g.update(mode="oversize", trim=fitz.Rect(c.x - tw * MM / 2, c.y - th * MM / 2, c.x + tw * MM / 2, c.y + th * MM / 2),
                 note=f"Seite {W:.1f}x{H:.1f} mm groesser als Datenformat (Schnittmarken? Rand?) - Endformat mittig angenommen")
    else:
        g.update(mode="mismatch", note=f"Seite {W:.1f}x{H:.1f} mm passt weder zu Endformat {tw}x{th} noch Datenformat {dw:.1f}x{dh:.1f}")
    return finish_geometry(g, fpage, spec, fit)


def finish_geometry(g, fpage, spec, fit):
    r = g.get("bleedrect") if g.get("mode") == "trimbox" and g.get("bleedrect") is not None else fpage.rect
    tw, th = spec["tw"] * MM, spec["th"] * MM
    if g["mode"] in ("mismatch", "rotated") and fit in ("cover", "contain"):
        src = fitz.Rect(r) if g["trim"] is None or g["mode"] == "rotated" else g["trim"]
        sx, sy = src.width / tw, src.height / th
        s = min(sx, sy) if fit == "cover" else max(sx, sy)
        c = fitz.Point((src.x0 + src.x1) / 2, (src.y0 + src.y1) / 2)
        g["trim"] = fitz.Rect(c.x - tw * s / 2, c.y - th * s / 2, c.x + tw * s / 2, c.y + th * s / 2)
        g["note"] += f" | fit={fit}"
        g["mode"] = "fit_" + fit
    if g["trim"] is not None:
        t = g["trim"]
        g["scale"] = tw / t.width
        g["avail_mm"] = [max(0, (t.x0 - r.x0)) * g["scale"] / MM, max(0, (r.x1 - t.x1)) * g["scale"] / MM,
                         max(0, (t.y0 - r.y0)) * g["scale"] / MM, max(0, (r.y1 - t.y1)) * g["scale"] / MM]
    return g


# ------------------------------------------------- Content-Stream-Analyse
def _cs_kind(cs, resources):
    """Farbraum -> ('rgb'|'cmyk'|'gray'|'lab'|'spot'|'pattern'|'indexed'|'?', [spotnamen], n)"""
    try:
        if isinstance(cs, pikepdf.Name):
            n = str(cs)
            if n in ("/DeviceRGB", "/RGB", "/CalRGB"):
                return "rgb", [], 3
            if n in ("/DeviceCMYK", "/CMYK"):
                return "cmyk", [], 4
            if n in ("/DeviceGray", "/G", "/CalGray"):
                return "gray", [], 1
            if n == "/Pattern":
                return "pattern", [], 0
            if resources is not None and "/ColorSpace" in resources and n in resources.ColorSpace:
                return _cs_kind(resources.ColorSpace[n], None)
            return "?", [], 0
        if isinstance(cs, pikepdf.Array) and len(cs):
            fam = str(cs[0])
            if fam == "/ICCBased":
                n = int(cs[1].get("/N", 3))
                return {1: "gray", 3: "rgb", 4: "cmyk"}.get(n, "?"), [], n
            if fam in ("/CalRGB",):
                return "rgb", [], 3
            if fam in ("/CalGray",):
                return "gray", [], 1
            if fam == "/Lab":
                return "lab", [], 3
            if fam == "/Separation":
                nm = str(cs[1])[1:]
                return ("spot" if nm not in PROCESS else _cs_kind(cs[2], None)[0]), ([nm] if nm not in PROCESS else []), 1
            if fam == "/DeviceN":
                names = [str(x)[1:] for x in cs[1]]
                spots = [x for x in names if x not in PROCESS]
                return ("spot" if spots else "cmyk"), spots, len(names)
            if fam in ("/Indexed", "/I"):
                k, s, _ = _cs_kind(cs[1], resources)
                return k, s, 1
            if fam == "/Pattern":
                return "pattern", [], 0
            return _cs_kind(cs[0], resources)
    except Exception:
        pass
    return "?", [], 0


class Scan:
    def __init__(self):
        self.ops = {"rgb": 0, "cmyk": 0, "gray": 0, "lab": 0, "spot": 0, "?": 0}
        self.spots, self.img_cs = set(), {}
        self.transparency, self.overprint = 0, 0
        self.text_black_pure = self.text_black_rich = self.text_noncmyk = 0
        self.vector_tac_max = 0.0
        self.inline_images = 0


def scan_stream(obj, resources, sc, depth=0, seen=None):
    seen = seen if seen is not None else set()
    try:
        ops = pikepdf.parse_content_stream(obj)
    except Exception:
        return
    fill = ("?", None)
    stack, in_text, tr = [], False, 0
    for operands, op in ops:
        o = str(op)
        if o == "q":
            stack.append(fill)
        elif o == "Q":
            fill = stack.pop() if stack else fill
        elif o in ("rg", "RG"):
            sc.ops["rgb"] += 1
            if o == "rg":
                fill = ("rgb", [float(x) for x in operands])
        elif o in ("g", "G"):
            sc.ops["gray"] += 1
            if o == "g":
                fill = ("gray", [float(x) for x in operands])
        elif o in ("k", "K"):
            sc.ops["cmyk"] += 1
            v = [float(x) for x in operands]
            sc.vector_tac_max = max(sc.vector_tac_max, sum(v) * 100)
            if o == "k":
                fill = ("cmyk", v)
        elif o in ("cs", "CS"):
            kind, spots, _ = _cs_kind(operands[0], resources)
            sc.ops[kind if kind in sc.ops else "?"] += 1
            sc.spots.update(spots)
            if o == "cs":
                fill = (kind, None)
        elif o in ("sc", "scn") and fill[0] == "cmyk" and len(operands) == 4:
            v = [float(x) for x in operands]
            sc.vector_tac_max = max(sc.vector_tac_max, sum(v) * 100)
            fill = ("cmyk", v)
        elif o == "Tr":
            tr = int(operands[0])
        elif o == "BT":
            in_text = True
        elif o == "ET":
            in_text = False
        elif o in ("Tj", "TJ", "'", '"') and tr != 3:
            kind, v = fill
            if kind == "cmyk" and v and v[3] >= 0.99:
                if sum(v[:3]) <= 0.02:
                    sc.text_black_pure += 1
                else:
                    sc.text_black_rich += 1
            elif kind == "gray":
                sc.text_black_pure += 1
            elif kind not in ("cmyk", "spot"):
                sc.text_noncmyk += 1
        elif o == "gs" and resources is not None and "/ExtGState" in resources:
            gsd = resources.ExtGState.get(str(operands[0]))
            if gsd is not None:
                if float(gsd.get("/ca", 1)) < 1 or float(gsd.get("/CA", 1)) < 1:
                    sc.transparency += 1
                sm = gsd.get("/SMask")
                if sm is not None and not (isinstance(sm, pikepdf.Name) and str(sm) == "/None"):
                    sc.transparency += 1
                bm = gsd.get("/BM")
                if bm is not None and str(bm if not isinstance(bm, pikepdf.Array) else bm[0]) not in ("/Normal", "/Compatible"):
                    sc.transparency += 1
                if bool(gsd.get("/op", False)) or bool(gsd.get("/OP", False)):
                    sc.overprint += 1
        elif o == "sh" and resources is not None and "/Shading" in resources:
            shd = resources.Shading.get(str(operands[0]))
            if shd is not None and "/ColorSpace" in shd:
                kind, spots, _ = _cs_kind(shd.ColorSpace, resources)
                sc.ops[kind if kind in sc.ops else "?"] += 1
                sc.spots.update(spots)
        elif o == "INLINE IMAGE":
            sc.inline_images += 1
        elif o == "Do" and resources is not None and "/XObject" in resources:
            xo = resources.XObject.get(str(operands[0]))
            if xo is None:
                continue
            key = xo.objgen
            st = str(xo.get("/Subtype"))
            if st == "/Image":
                kind, spots, _ = _cs_kind(xo.get("/ColorSpace", pikepdf.Name.DeviceGray), resources) \
                    if not xo.get("/ImageMask", False) else ("mask", [], 1)
                sc.img_cs[kind] = sc.img_cs.get(kind, 0) + 1
                sc.spots.update(spots)
                if "/SMask" in xo:
                    sc.transparency += 1
            elif st == "/Form" and key not in seen and depth < 12:
                seen.add(key)
                scan_stream(xo, xo.get("/Resources", resources), sc, depth + 1, seen)
    return sc


def scan_pdf(path):
    pdf = pikepdf.open(path)
    scans = []
    for p in pdf.pages:
        sc = Scan()
        scan_stream(p, p.obj.get("/Resources"), sc)
        scans.append(sc)
    return pdf, scans


def layer_states(pdf):
    """-> [(name, sichtbar)]"""
    ocp = pdf.Root.get("/OCProperties")
    if ocp is None:
        return []
    d = ocp.get("/D", pikepdf.Dictionary())
    base_on = str(d.get("/BaseState", "/ON")) != "/OFF"
    on = {o.objgen for o in d.get("/ON", [])}
    off = {o.objgen for o in d.get("/OFF", [])}
    out = []
    for o in ocp.get("/OCGs", []):
        vis = (o.objgen in on) or (base_on and o.objgen not in off)
        out.append((str(o.get("/Name", "?")), vis))
    return out


def drop_layers(path, names):
    """Ebenen per Name (Teilstring, ohne Gross/Klein) ausblenden -> Ghostscript laesst sie weg."""
    pdf = pikepdf.open(path, allow_overwriting_input=True)
    ocp = pdf.Root.get("/OCProperties")
    hit = []
    if ocp is not None:
        d = ocp.get("/D")
        if d is None:
            d = ocp.D = pikepdf.Dictionary()
        off = d.get("/OFF", pikepdf.Array())
        on = pikepdf.Array([o for o in d.get("/ON", [])])
        for o in ocp.get("/OCGs", []):
            nm = str(o.get("/Name", ""))
            if any(n.lower() in nm.lower() for n in names):
                off.append(o)
                on = pikepdf.Array([x for x in on if x.objgen != o.objgen])
                hit.append(nm)
        d.OFF, d.ON = off, on
        pdf.save(path)
    return hit


# --------------------------------------------------------------- inspect
def page_render(fpage, dpi, clip=None, cs=None):
    pix = fpage.get_pixmap(dpi=dpi, clip=clip, colorspace=cs or fitz.csRGB, alpha=False)
    return np.frombuffer(pix.samples, dtype=np.uint8).reshape(pix.h, pix.w, pix.n)


def bleed_content_check(fpage, g, spec, rep, pno):
    """Endet Motiv an der Schnittkante, waehrend der Beschnitt leer ist? -> Blitzer."""
    if g.get("trim") is None:
        return
    dpi = 150
    a = page_render(fpage, dpi).astype(np.int16)
    sc = dpi / 72
    t = g["trim"]
    H, W = a.shape[:2]
    X0, Y0, X1, Y1 = [int(round(v * sc)) for v in (t.x0, t.y0, t.x1, t.y1)]
    band = max(2, int(round(0.6 * MM * sc)))
    nonwhite = lambda arr: float((arr.min(axis=2) < 240).mean()) if arr.size else 0.0
    sides = {
        "links": (a[Y0:Y1, X0:X0 + band], a[Y0:Y1, max(0, X0 - band):X0], X0),
        "rechts": (a[Y0:Y1, X1 - band:X1], a[Y0:Y1, X1:X1 + band], W - X1),
        "oben": (a[Y0:Y0 + band, X0:X1], a[max(0, Y0 - band):Y0, X0:X1], Y0),
        "unten": (a[Y1 - band:Y1, X0:X1], a[Y1:Y1 + band, X0:X1], H - Y1),
    }
    avail = dict(zip(("links", "rechts", "oben", "unten"), g.get("avail_mm", [0, 0, 0, 0])))
    for side, (inner, outer, room) in sides.items():
        fi = nonwhite(inner)
        if fi < 0.03 or avail[side] < 0.3 or room < 2:
            continue  # kein Beschnitt vorhanden -> wird separat gemeldet
        if nonwhite(outer) < 0.5 * fi:
            rep.add("WARNUNG", pno, "BESCHNITT_LEER",
                    f"{side}: Motiv endet an der Schnittkante, Beschnitt ist leer/weiss -> Blitzergefahr, wird gespiegelt ergaenzt")


def inspect(paths, spec, quiet=False):
    rep = Report()
    pinfo = []
    total = 0
    for path in paths:
        path = Path(path)
        if path.suffix.lower() in RASTER:
            im = Image.open(path)
            im = ImageOps.exif_transpose(im)
            w, h = im.size
            ar, ar_t = w / h, spec["tw"] / spec["th"]
            am = aspect_match(w, h, spec)
            if am == "daten":
                ppi, base = w / (spec["dw"] / 25.4), "Datenformat"
            elif am == "end":
                ppi, base = w / (spec["tw"] / 25.4), "Endformat"
                rep.add("WARNUNG", total + 1, "BESCHNITT_FEHLT", "Rasterbild im Endformat ohne Beschnitt -> Beschnitt wird gespiegelt ergaenzt")
            elif am == "rot":
                ppi, base = None, "gedreht"
                rep.add("FEHLER", total + 1, "AUSRICHTUNG", f"Bild {w}x{h}px ist hoch/quer vertauscht zum Produkt")
            else:
                ppi, base = w / (spec["tw"] / 25.4), "?"
                rep.add("FEHLER", total + 1, "FORMAT", f"Bild {w}x{h}px (Seitenverhaeltnis {ar:.3f}) passt nicht zu {spec['tw']}x{spec['th']} mm ({ar_t:.3f}) -> --fit noetig")
            if ppi:
                lvl = "FEHLER" if ppi < 0.5 * spec["minppi"] else ("WARNUNG" if ppi < 0.83 * spec["minppi"] else None)
                if lvl:
                    rep.add(lvl, total + 1, "AUFLOESUNG", f"Bild hat effektiv {ppi:.0f} ppi (Soll {spec['minppi']:.0f}). Hochrechnen macht es nicht schaerfer.")
            rep.add("INFO", total + 1, "RASTER", f"{path.name}: {w}x{h}px, Modus {im.mode}, bezogen auf {base}, ICC={'ja' if im.info.get('icc_profile') else 'nein'}")
            if im.mode in ("RGB", "RGBA", "P", "LA", "L"):
                rep.add("INFO", total + 1, "FARBRAUM", f"Raster in {im.mode} -> wird nach CMYK konvertiert")
            total += 1
            pinfo.append(dict(file=path.name, page=total, raster=True, px=[w, h], ppi=ppi))
            continue
        try:
            pdf, scans = scan_pdf(path)
        except pikepdf.PasswordError:
            rep.add("FEHLER", None, "VERSCHLUESSELT", f"{path.name} ist passwortgeschuetzt")
            continue
        if pdf.is_encrypted:
            rep.add("WARNUNG", None, "VERSCHLUESSELT", f"{path.name} hat Rechte-Verschluesselung (wird entfernt)")
        if "/OCProperties" in pdf.Root:
            ls = layer_states(pdf)
            rep.add("WARNUNG", None, "EBENEN", "Ebenen: " + ", ".join(f"{n} ({'sichtbar' if v else 'ausgeblendet'})" for n, v in ls)
                    + " -> ausgeblendete fallen weg; sichtbare Hilfsebenen (Stanzkontur/Bemassung/Vorlage) mit --drop-layers entfernen")
        if "/AcroForm" in pdf.Root:
            rep.add("WARNUNG", None, "FORMULAR", "PDF enthaelt Formularfelder (werden entfernt)")
        pdfx = str(pdf.docinfo.get("/GTS_PDFXVersion", "")) if pdf.docinfo is not None else ""
        oi = "/OutputIntents" in pdf.Root
        rep.add("INFO", None, "PDF", f"{path.name}: PDF {pdf.pdf_version}, PDF/X={pdfx or 'nein'}, OutputIntent={'ja' if oi else 'nein'}")
        doc = fitz.open(path)
        fonts = {}
        for i, fp in enumerate(doc):
            pno = total + i + 1
            rp = pdf.pages[i]
            sc = scans[i]
            g = detect_geometry(fp, rp, spec)
            info = dict(file=path.name, page=pno, size_mm=[g["w_mm"], g["h_mm"]], mode=g["mode"],
                        rotation=fp.rotation, note=g["note"], avail_bleed_mm=[round(x, 2) for x in g.get("avail_mm", [])])
            pinfo.append(info)
            if g["mode"] == "endformat":
                rep.add("WARNUNG", pno, "BESCHNITT_FEHLT", f"Seite hat Endformat {g['w_mm']}x{g['h_mm']} mm ohne Beschnitt -> Beschnitt wird gespiegelt ergaenzt (Vorschau pruefen)")
            elif g["mode"] in ("rotated", "mismatch"):
                rep.add("FEHLER", pno, "FORMAT", g["note"])
            elif g["mode"] in ("scaled", "oversize"):
                rep.add("WARNUNG", pno, "FORMAT", g["note"])
            elif g["mode"] in ("trimbox", "datenformat"):
                need = [spec["bl"], spec["br"], spec["bt"], spec["bb"]]
                short = [f"{s}:{a:.1f}" for s, a, n in zip("LRTB", g["avail_mm"], need) if a + 0.05 < n]
                if short:
                    rep.add("WARNUNG", pno, "BESCHNITT_ZU_KLEIN", f"vorhandener Beschnitt (mm) {' '.join(short)} < Soll {spec['bl']}..")
            if fp.rotation:
                rep.add("WARNUNG", pno, "ROTATION", f"Seite ist per /Rotate {fp.rotation} gedreht (Flyeralarm: keine Drehungen) -> wird normalisiert")
            if g.get("trim") is not None:
                bleed_content_check(fp, g, spec, rep, pno)
            # Farben
            if sc.ops["rgb"] or sc.img_cs.get("rgb"):
                rep.add("WARNUNG", pno, "RGB", f"RGB-Inhalte: {sc.ops['rgb']} Vektor-Farbangaben, {sc.img_cs.get('rgb', 0)} Bilder -> Konvertierung nach CMYK")
            if sc.ops["lab"] or sc.img_cs.get("lab"):
                rep.add("INFO", pno, "LAB", "Lab-Farben -> Konvertierung nach CMYK")
            if sc.spots:
                rep.add("WARNUNG", pno, "SONDERFARBE", f"Sonderfarben: {', '.join(sorted(sc.spots))} - nur ok, wenn Datenblatt sie verlangt (sonst -> CMYK)")
            if sc.transparency:
                rep.add("INFO", pno, "TRANSPARENZ", f"{sc.transparency} Transparenz-Stellen (PDF/X-3: wird reduziert; PDF/X-4: bleibt)")
            if sc.overprint:
                rep.add("INFO", pno, "UEBERDRUCKEN", f"{sc.overprint}x Ueberdrucken gesetzt - weisse Objekte duerfen nicht ueberdrucken (visuell pruefen)")
            if sc.vector_tac_max > spec["tac"] + 0.5:
                rep.add("WARNUNG", pno, "FARBAUFTRAG", f"Vektorfarbe mit {sc.vector_tac_max:.0f}% Gesamtfarbauftrag (max {spec['tac']:.0f}%)")
            if sc.text_black_rich:
                rep.add("WARNUNG", pno, "TEXT_TIEFSCHWARZ", f"{sc.text_black_rich} Textstellen in 4-Farb-Schwarz statt reinem K100")
            # Bilder
            for im in fp.get_image_info(xrefs=True):
                tr = im.get("transform")
                if not tr:
                    continue
                dw_in = math.hypot(tr[0], tr[1]) / 72
                dh_in = math.hypot(tr[2], tr[3]) / 72
                bb = fitz.Rect(im["bbox"]) & fp.rect
                if dw_in < 0.1 or dh_in < 0.1 or bb.is_empty or bb.width < 3 * MM:
                    continue
                ppi = min(im["width"] / dw_in, im["height"] / dh_in) / (g.get("scale") or 1)
                lvl = "FEHLER" if ppi < 0.5 * spec["minppi"] else ("WARNUNG" if ppi < 0.83 * spec["minppi"] else None)
                if lvl:
                    rep.add(lvl, pno, "AUFLOESUNG", f"Bild {im['width']}x{im['height']}px bei {bb.width / MM:.0f}x{bb.height / MM:.0f} mm = {ppi:.0f} ppi (Soll {spec['minppi']:.0f})")
            # Schriften
            for f in fp.get_fonts(full=True):
                fonts[f[3]] = f[1] != "n/a" or f[2] == "Type3"
            # Text: Groesse, Sicherheitsabstand
            if g.get("trim") is not None:
                t, s = g["trim"], g["scale"]
                safe = fitz.Rect(t.x0 + spec["safe"] * MM / s, t.y0 + spec["safe"] * MM / s, t.x1 - spec["safe"] * MM / s, t.y1 - spec["safe"] * MM / s)
            else:
                safe, s = None, 1
            small, outside = [], []
            for b in fp.get_text("dict")["blocks"]:
                for ln in b.get("lines", []):
                    for sp in ln["spans"]:
                        txt = sp["text"].strip()
                        if not txt:
                            continue
                        size = sp["size"] * s
                        if size < 5.95:
                            small.append(f"'{txt[:30]}' {size:.1f}pt")
                        if safe is not None and not safe.contains(fitz.Rect(sp["bbox"]) + (0.3, 0.3, -0.3, -0.3)):
                            outside.append(f"'{txt[:30]}'")
            if small:
                rep.add("WARNUNG", pno, "SCHRIFT_KLEIN", f"{len(small)}x < 6 pt: {'; '.join(small[:6])}")
            if outside:
                rep.add("WARNUNG", pno, "SICHERHEITSABSTAND", f"{len(outside)} Textstellen ausserhalb Sicherheitsabstand {spec['safe']} mm: {'; '.join(outside[:6])}")
            # Linien
            thin, neg = [], []
            for d in fp.get_drawings():
                wdt = d.get("width")
                if wdt is None or "s" not in (d.get("type") or ""):
                    continue
                w = wdt * s
                col = d.get("color") or (0, 0, 0)
                lum = sum(col) / len(col) if col else 0
                if w < 0.249:
                    thin.append(w)
                elif w < 0.499 and lum > 0.7:
                    neg.append(w)
            if thin:
                rep.add("WARNUNG", pno, "HAARLINIE", f"{len(thin)} Linien < 0,25 pt (duennste {min(thin):.2f} pt; 0 = Haarlinie) - in der Quelle verstaerken")
            if neg:
                rep.add("WARNUNG", pno, "NEGATIVLINIE", f"{len(neg)} helle Linien < 0,5 pt (negativ auf dunkel?)")
            if fp.first_annot or fp.first_widget:
                rep.add("WARNUNG", pno, "ANMERKUNGEN", "Kommentare/Formularfelder vorhanden (werden entfernt)")
        for name, emb in fonts.items():
            if not emb:
                base = name.split("+")[-1].replace(",", "-").lower()
                std = any(base.startswith(x) for x in ("helvetica", "arial", "times", "courier", "symbol", "zapfdingbats"))
                if std:
                    rep.add("WARNUNG", None, "SCHRIFT_ERSATZ", f"{name} nicht eingebettet -> wird durch metrisch gleiche Ersatzschrift eingebettet (Optik minimal anders)")
                else:
                    rep.add("FEHLER", None, "SCHRIFT_NICHT_EINGEBETTET", f"{name} nicht eingebettet -> Font-Datei beilegen oder in Quelle einbetten/in Pfade wandeln, sonst falsche Ersatzschrift")
        total += len(doc)
    if spec.get("pages") and total != spec["pages"]:
        rep.add("FEHLER", None, "SEITENZAHL", f"{total} Seiten, erwartet {spec['pages']}")
    return rep, pinfo


# ---------------------------------------------------------- Konvertierung
def raster_to_pdf(path, spec, out, upscale=True, fit=None):
    im = ImageOps.exif_transpose(Image.open(path))
    icc = im.info.get("icc_profile")
    if im.mode in ("RGBA", "LA", "P", "PA"):
        im = im.convert("RGBA")
        bg = Image.new("RGB", im.size, (255, 255, 255))
        bg.paste(im, mask=im.split()[-1])
        im = bg
    elif im.mode in ("I", "I;16", "F", "1"):
        im = im.convert("L")
    if icc and im.mode == "RGB":
        try:
            im = ImageCms.profileToProfile(im, ImageCms.ImageCmsProfile(__import__("io").BytesIO(icc)),
                                           ImageCms.createProfile("sRGB"), renderingIntent=0, outputMode="RGB")
        except Exception as e:
            log("ICC-Umrechnung des Bildes fehlgeschlagen:", e)
    w, h = im.size
    am = aspect_match(w, h, spec)
    if am == "daten":
        pw, ph = spec["dw"], spec["dh"]
    elif am == "end":
        pw, ph = spec["tw"], spec["th"]
    else:
        pw, ph = w / 300 * 25.4, h / 300 * 25.4
    ppi = w / (pw / 25.4)
    note = ""
    if upscale and 0.33 * spec["minppi"] <= ppi < 0.83 * spec["minppi"] and im.mode in ("RGB", "L", "CMYK"):
        f = spec["minppi"] / ppi
        im = im.resize((round(w * f), round(h * f)), Image.LANCZOS).filter(ImageFilter.UnsharpMask(radius=1.2, percent=70, threshold=2))
        note = f"hochgerechnet {ppi:.0f} -> {spec['minppi']:.0f} ppi (Lanczos + leichtes Schaerfen; echte Details entstehen dadurch nicht)"
    doc = fitz.open()
    pg = doc.new_page(width=pw * MM, height=ph * MM)
    if im.mode == "CMYK":
        pix = fitz.Pixmap(fitz.csCMYK, im.width, im.height, im.tobytes(), 0)
        pg.insert_image(pg.rect, pixmap=pix, keep_proportion=False)
    else:
        import io
        buf = io.BytesIO()
        im.save(buf, "PNG")
        pg.insert_image(pg.rect, stream=buf.getvalue(), keep_proportion=False)
    doc.save(out, deflate=True)
    return note


def _is_black(kind, v):
    """-> 'k100' | 'gray:<v>' | None  fuer Textfarben"""
    if not v:
        return None
    if kind == "rgb" and len(v) == 3:
        if max(v) - min(v) <= 0.03:
            avg = sum(v) / 3
            if avg <= 0.15:
                return "k100"
            if avg < 0.97:
                return f"gray:{avg:.4f}"
    elif kind == "gray" and len(v) == 1 and v[0] <= 0.05 and v[0] > 0:
        return "k100"
    elif kind == "cmyk" and len(v) == 4:
        c, m, y, k = v
        if k >= 0.85 and c + m + y > 0.02 and max(c, m, y) - min(c, m, y) <= 0.25:
            return "k100"
    return None


def normalize_text_colors(path):
    """Neutraler/schwarzer Text -> reines K (Schwarz K100, Grau K-only). Bunte Texte bleiben unveraendert."""
    pdf = pikepdf.open(path, allow_overwriting_input=True)
    done, count = set(), 0
    INS = pikepdf.ContentStreamInstruction

    def walk(obj, res, is_page):
        nonlocal count
        key = obj.obj.objgen if is_page else obj.objgen
        if key in done:
            return
        done.add(key)
        try:
            ops = list(pikepdf.parse_content_stream(obj))
        except Exception:
            return
        fill = dict(kind="gray", v=[0.0], ops=[])  # Startzustand: DeviceGray 0
        stack, new, changed, tr = [], [], False, 0
        for operands, op in ops:
            o = str(op)
            if o == "q":
                stack.append(dict(fill))
            elif o == "Q":
                fill = stack.pop() if stack else fill
            elif o == "rg":
                fill = dict(kind="rgb", v=[float(x) for x in operands], ops=[INS(list(operands), op)])
            elif o == "g":
                fill = dict(kind="gray", v=[float(x) for x in operands], ops=[INS(list(operands), op)])
            elif o == "k":
                fill = dict(kind="cmyk", v=[float(x) for x in operands], ops=[INS(list(operands), op)])
            elif o == "cs":
                kind = _cs_kind(operands[0], res)[0]
                fill = dict(kind=kind, v=None, ops=[INS(list(operands), op)])
            elif o in ("sc", "scn"):
                nums = None if any(isinstance(x, pikepdf.Object) for x in operands) else [float(x) for x in operands]
                fill = dict(kind=fill["kind"], v=nums, ops=[x for x in fill["ops"] if str(x.operator) == "cs"] + [INS(list(operands), op)])
            elif o == "Tr":
                tr = int(operands[0])
            elif o == "Do" and res is not None and "/XObject" in res:
                xo = res.XObject.get(str(operands[0]))
                if xo is not None and str(xo.get("/Subtype")) == "/Form":
                    walk(xo, xo.get("/Resources", res), False)
            if o in ("Tj", "TJ", "'", '"') and tr in (0, 2) and fill["ops"]:
                want = _is_black(fill["kind"], fill["v"])
                if want:
                    if want == "k100":
                        new.append(INS([0, 0, 0, 1], pikepdf.Operator("k")))
                    else:
                        new.append(INS([round(float(want.split(":")[1]), 4)], pikepdf.Operator("g")))
                    new.append(INS(list(operands), op))
                    new.extend(fill["ops"])  # Originalfarbe wiederherstellen
                    changed = True
                    count += 1
                    continue
            new.append(INS(list(operands), op))
        if changed:
            data = pikepdf.unparse_content_stream(new)
            if is_page:
                obj.obj.Contents = pdf.make_stream(data)
            else:
                obj.write(data)

    for p in pdf.pages:
        walk(p, p.obj.get("/Resources"), True)
    pdf.save(path)
    return count


def gs_cmyk(src, dst, icc, keep_spots=False):
    spot = [] if keep_spots else ["-dPreserveSeparation=false", "-dPreserveDeviceN=false"]
    run(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-dSAFER", "-sDEVICE=pdfwrite", "-dPDFSETTINGS=/prepress",
         "-dCompatibilityLevel=1.6", "-sColorConversionStrategy=CMYK", "-sProcessColorModel=DeviceCMYK",
         f"-sOutputICCProfile={icc}", "-dImageIntent=0", "-dGraphicIntent=1", "-dTextIntent=1", "-dBlackPtComp=1",
         "-dPrinted", "-dShowAnnots=false", "-dShowAcroForm=false", "-dEmbedAllFonts=true",
         "-dSubsetFonts=true", "-dAutoRotatePages=/None", "-dDownsampleColorImages=false",
         "-dDownsampleGrayImages=false", "-dDownsampleMonoImages=false", "-dPreserveOverprintSettings=true",
         *spot, f"-sOutputFile={dst}", str(src)])


def clamp_tac(path, limit):
    """Reduziert CMY anteilig, wo C+M+Y+K > limit (Vektoren + CMYK-Bilder)."""
    lim = limit / 100.0
    pdf = pikepdf.open(path, allow_overwriting_input=True)
    nvec = nimg = 0
    done = set()

    def fix(v):
        c, m, y, k = v
        if c + m + y + k <= lim + 0.002:
            return None
        cmy = c + m + y
        f = max(0.0, (lim - k)) / cmy if cmy > 0 else 0
        return [round(c * f, 4), round(m * f, 4), round(y * f, 4), k]

    def walk(obj, res):
        nonlocal nvec, nimg
        if obj.objgen in done and obj.objgen != (0, 0):
            return
        done.add(obj.objgen)
        try:
            ops = pikepdf.parse_content_stream(obj)
        except Exception:
            return
        changed, new, fillcmyk, strokecmyk = False, [], False, False
        for operands, op in ops:
            o = str(op)
            if o in ("cs", "CS"):
                cmyk = _cs_kind(operands[0], res)[0] == "cmyk"
                if o == "cs":
                    fillcmyk = cmyk
                else:
                    strokecmyk = cmyk
            if (o in ("k", "K") or (o in ("sc", "scn") and fillcmyk) or (o in ("SC", "SCN") and strokecmyk)) \
                    and len(operands) == 4 and not any(isinstance(x, pikepdf.Object) for x in operands):
                try:
                    nv = fix([float(x) for x in operands])
                except Exception:
                    nv = None
                if nv:
                    operands = nv
                    changed = True
                    nvec += 1
            new.append(pikepdf.ContentStreamInstruction(list(operands), op))
            if o == "Do" and res is not None and "/XObject" in res:
                xo = res.XObject.get(str(operands[0]))
                if xo is not None and str(xo.get("/Subtype")) == "/Form":
                    walk(xo, xo.get("/Resources", res))
        if changed:
            data = pikepdf.unparse_content_stream(new)
            if isinstance(obj, pikepdf.Page):
                obj.obj.Contents = pdf.make_stream(data)
            else:
                obj.write(data)

    for p in pdf.pages:
        walk(p, p.obj.get("/Resources"))
    for obj in pdf.objects:
        if isinstance(obj, pikepdf.Stream) and str(obj.get("/Subtype")) == "/Image" and _cs_kind(obj.get("/ColorSpace", pikepdf.Name.DeviceGray), None)[0] == "cmyk" \
                and int(obj.get("/BitsPerComponent", 8)) == 8:
            try:
                pim = pikepdf.PdfImage(obj).as_pil_image()
            except Exception:
                continue
            if pim.mode != "CMYK":
                continue
            a = np.asarray(pim).astype(np.float32) / 255.0
            tot = a.sum(axis=2)
            if tot.max() <= lim + 0.01:
                continue
            cmy = a[..., :3].sum(axis=2)
            f = np.where(tot > lim, np.clip((lim - a[..., 3]) / np.maximum(cmy, 1e-6), 0, 1), 1.0)
            a[..., :3] *= f[..., None]
            out = (np.clip(a, 0, 1) * 255 + 0.5).astype(np.uint8)
            obj.write(zlib.compress(out.tobytes(), 6), filter=pikepdf.Name.FlateDecode)
            for k in ("/DecodeParms", "/Decode"):
                if k in obj:
                    del obj[k]
            obj.ColorSpace = pikepdf.Name.DeviceCMYK
            nimg += 1
    pdf.save(path)
    return nvec, nimg


def prepare_geometry(src, dst, spec, fit=None):
    fitz.TOOLS.set_icc(False)  # CMYK 1:1 rendern (Spiegel-Beschnitt)
    sdoc = fitz.open(src)
    rp = pikepdf.open(src)
    odoc = fitz.open()
    notes = []
    DW, DH = spec["dw"] * MM, spec["dh"] * MM
    T = fitz.Rect(spec["bl"] * MM, spec["bt"] * MM, spec["bl"] * MM + spec["tw"] * MM, spec["bt"] * MM + spec["th"] * MM)
    for i, fp in enumerate(sdoc):
        g = detect_geometry(fp, rp.pages[i], spec, fit)
        if g["trim"] is None or g["mode"] in ("rotated", "mismatch"):
            raise SystemExit(f"Seite {i + 1}: {g['note']} -> Abbruch. Optionen: --fit cover (beschneiden) / contain (einpassen) nach Ruecksprache.")
        if g["mode"] == "oversize" and fit != "center":
            raise SystemExit(f"Seite {i + 1}: {g['note']} -> mit Vorschau pruefen und dann --fit center verwenden.")
        if g["mode"] == "scaled" and abs(g["scale"] - 1) > 0.02 and fit != "scale":
            raise SystemExit(f"Seite {i + 1}: {g['note']} (Faktor {g['scale']:.3f}). Richtige Datei? Wenn ja: --fit scale "
                             f"(Schriften/Linien schrumpfen mit -> danach Mindestgroessen pruefen).")
        t, s = g["trim"], g["scale"]
        need = [spec["bl"], spec["br"], spec["bt"], spec["bb"]]
        av = g["avail_mm"]
        use = [min(a, n) for a, n in zip(av, need)]
        clip = fitz.Rect(t.x0 - use[0] * MM / s, t.y0 - use[2] * MM / s, t.x1 + use[1] * MM / s, t.y1 + use[3] * MM / s) & fp.rect
        dest = fitz.Rect(T.x0 - (t.x0 - clip.x0) * s, T.y0 - (t.y0 - clip.y0) * s, T.x1 + (clip.x1 - t.x1) * s, T.y1 + (clip.y1 - t.y1) * s)
        npg = odoc.new_page(width=DW, height=DH)
        if g["mode"] == "fit_contain":
            a = page_render(fp, 50, cs=fitz.csCMYK)
            edge = np.concatenate([a[0], a[-1], a[:, 0], a[:, -1]])
            med = np.median(edge, axis=0) / 255.0
            npg.draw_rect(npg.rect, color=None, fill=tuple(float(x) for x in med[:4]))
        npg.show_pdf_page(dest, sdoc, i, clip=clip, keep_proportion=False)
        gaps = dict(l=dest.x0, r=DW - dest.x1, t=dest.y0, b=DH - dest.y1)
        mirrored = []
        for side in ("l", "r", "t", "b"):  # erst links/rechts, dann oben/unten ueber volle Breite
            gap = gaps[side]
            if gap < 0.05 * MM:
                continue
            if side == "l":
                src_r, dst_r, flip = fitz.Rect(dest.x0, dest.y0, dest.x0 + gap, dest.y1), fitz.Rect(0, dest.y0, dest.x0, dest.y1), Image.FLIP_LEFT_RIGHT
            elif side == "r":
                src_r, dst_r, flip = fitz.Rect(dest.x1 - gap, dest.y0, dest.x1, dest.y1), fitz.Rect(dest.x1, dest.y0, DW, dest.y1), Image.FLIP_LEFT_RIGHT
            elif side == "t":
                src_r, dst_r, flip = fitz.Rect(0, dest.y0, DW, dest.y0 + gap), fitz.Rect(0, 0, DW, dest.y0), Image.FLIP_TOP_BOTTOM
            else:
                src_r, dst_r, flip = fitz.Rect(0, dest.y1 - gap, DW, dest.y1), fitz.Rect(0, dest.y1, DW, DH), Image.FLIP_TOP_BOTTOM
            pix = npg.get_pixmap(dpi=400, clip=src_r, colorspace=fitz.csCMYK, alpha=False)
            im = Image.frombytes("CMYK", (pix.w, pix.h), pix.samples).transpose(flip)
            npg.insert_image(dst_r, pixmap=fitz.Pixmap(fitz.csCMYK, im.width, im.height, im.tobytes(), 0), keep_proportion=False)
            mirrored.append(f"{ {'l': 'links', 'r': 'rechts', 't': 'oben', 'b': 'unten'}[side]} {gap / MM:.2f} mm")
        notes.append(f"S.{i + 1}: Modus {g['mode']}, Skalierung {s:.4f}" + (f", Beschnitt gespiegelt: {', '.join(mirrored)}" if mirrored else ", Beschnitt aus Original"))
    odoc.save(dst, garbage=3, deflate=True)
    # Boxen setzen
    pdf = pikepdf.open(dst, allow_overwriting_input=True)
    for p in pdf.pages:
        set_boxes(p, spec)
    pdf.save(dst)
    return notes


def set_boxes(p, spec):
    DW, DH = spec["dw"] * MM, spec["dh"] * MM
    p.obj.MediaBox = pikepdf.Array([0, 0, round(DW, 3), round(DH, 3)])
    p.obj.BleedBox = pikepdf.Array([0, 0, round(DW, 3), round(DH, 3)])
    p.obj.TrimBox = pikepdf.Array([round(spec["bl"] * MM, 3), round(spec["bb"] * MM, 3),
                                   round(DW - spec["br"] * MM, 3), round(DH - spec["bt"] * MM, 3)])
    for k in ("/CropBox", "/ArtBox", "/Rotate"):
        if k in p.obj:
            del p.obj[k]


def overprint_black_text(path):
    """Reinschwarzer Text (K100) -> ueberdruckend (Flyeralarm-Empfehlung, gegen Blitzer)."""
    pdf = pikepdf.open(path, allow_overwriting_input=True)
    count = 0
    done = set()
    OP = pdf.make_indirect(pikepdf.Dictionary(Type=pikepdf.Name.ExtGState, op=True, OP=True, OPM=1))
    KO = pdf.make_indirect(pikepdf.Dictionary(Type=pikepdf.Name.ExtGState, op=False, OP=False))

    def walk(obj, res, is_page):
        nonlocal count
        key = obj.obj.objgen if is_page else obj.objgen
        if key in done:
            return
        done.add(key)
        if res is None:
            return
        try:
            ops = list(pikepdf.parse_content_stream(obj))
        except Exception:
            return
        # Bloecke BT..ET finden, deren gesamte Textausgabe K100 ist
        fill, stack, opstate, opstack = None, [], False, []
        new, i, changed = [], 0, False
        while i < len(ops):
            operands, op = ops[i]
            o = str(op)
            if o == "BT":
                j, f, ok, has_text = i, fill, True, False
                while j < len(ops) and str(ops[j][1]) != "ET":
                    oo, opn = str(ops[j][1]), ops[j][0]
                    if oo == "k":
                        f = [float(x) for x in opn]
                    elif oo in ("rg", "g", "cs", "sc", "scn"):
                        f = None
                    elif oo == "Tr" and int(opn[0]) not in (0, 3):
                        ok = False
                    elif oo in ("Tj", "TJ", "'", '"'):
                        has_text = True
                        if not (f and f[3] >= 0.99 and sum(f[:3]) <= 0.02):
                            ok = False
                    j += 1
                block = ops[i:j + 1]
                if ok and has_text and not opstate:
                    new.append(pikepdf.ContentStreamInstruction([pikepdf.Name("/FAop")], pikepdf.Operator("gs")))
                    new.extend(pikepdf.ContentStreamInstruction(a, b) for a, b in block)
                    new.append(pikepdf.ContentStreamInstruction([pikepdf.Name("/FAko")], pikepdf.Operator("gs")))
                    changed = True
                    count += 1
                else:
                    new.extend(pikepdf.ContentStreamInstruction(a, b) for a, b in block)
                fill = f
                i = j + 1
                continue
            if o == "q":
                stack.append(fill)
                opstack.append(opstate)
            elif o == "Q":
                fill = stack.pop() if stack else fill
                opstate = opstack.pop() if opstack else opstate
            elif o == "k":
                fill = [float(x) for x in operands]
            elif o in ("rg", "g", "cs", "sc", "scn"):
                fill = None
            elif o == "gs" and "/ExtGState" in res:
                gd = res.ExtGState.get(str(operands[0]))
                if gd is not None and ("/op" in gd or "/OP" in gd):
                    opstate = bool(gd.get("/op", gd.get("/OP", False)))
            elif o == "Do" and "/XObject" in res:
                xo = res.XObject.get(str(operands[0]))
                if xo is not None and str(xo.get("/Subtype")) == "/Form":
                    walk(xo, xo.get("/Resources"), False)
            new.append(pikepdf.ContentStreamInstruction(operands, op))
            i += 1
        if changed:
            if "/ExtGState" not in res:
                res.ExtGState = pikepdf.Dictionary()
            res.ExtGState.FAop = OP
            res.ExtGState.FAko = KO
            data = pikepdf.unparse_content_stream(new)
            if is_page:
                obj.obj.Contents = pdf.make_stream(data)
            else:
                obj.write(data)

    for p in pdf.pages:
        walk(p, p.obj.get("/Resources"), True)
    pdf.save(path)
    return count


def pdfx_def(icc, key, title, path):
    cond, ident = (PROFILES[key][1], PROFILES[key][2]) if key in PROFILES else (Path(icc).stem, "Custom")
    esc = lambda s: s.replace("\\", "\\\\").replace("(", "\\(").replace(")", "\\)")
    Path(path).write_text(f"""%!
[ /GTS_PDFXVersion (PDF/X-3:2002) /Title ({esc(title)}) /Trapped /False /DOCINFO pdfmark
[/_objdef {{icc_PDFX}} /type /stream /OBJ pdfmark
[{{icc_PDFX}} << /N 4 >> /PUT pdfmark
[{{icc_PDFX}} ({esc(str(icc))}) (r) file /PUT pdfmark
[/_objdef {{OutputIntent_PDFX}} /type /dict /OBJ pdfmark
[{{OutputIntent_PDFX}} << /Type /OutputIntent /S /GTS_PDFX /OutputCondition ({esc(cond)})
  /Info ({esc(cond)}) /OutputConditionIdentifier ({esc(ident)}) /RegistryName (http://www.color.org)
  /DestOutputProfile {{icc_PDFX}} >> /PUT pdfmark
[{{Catalog}} <</OutputIntents [ {{OutputIntent_PDFX}} ]>> /PUT pdfmark
""")


def finalize_x3(src, dst, icc, key, title, spec):
    with tempfile.TemporaryDirectory() as td:
        d = Path(td) / "PDFX_def.ps"
        pdfx_def(icc, key, title, d)
        run(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-dSAFER", f"--permit-file-read={icc}", "-sDEVICE=pdfwrite", "-dPDFX", "-dPDFSETTINGS=/prepress",
             "-sColorConversionStrategy=CMYK", "-sProcessColorModel=DeviceCMYK", f"-sOutputICCProfile={icc}",
             "-dEmbedAllFonts=true", "-dSubsetFonts=true", "-dAutoRotatePages=/None", "-dDownsampleColorImages=false",
             "-dDownsampleGrayImages=false", "-dDownsampleMonoImages=false", "-dPreserveOverprintSettings=true",
             "-r600", f"-sOutputFile={dst}", str(d), str(src)])
    pdf = pikepdf.open(dst, allow_overwriting_input=True)
    for p in pdf.pages:
        set_boxes(p, spec)
    pdf.save(dst)


def finalize_x4(src, dst, icc, key, title, spec):
    import datetime, uuid
    cond, ident = (PROFILES[key][1], PROFILES[key][2]) if key in PROFILES else (Path(icc).stem, "Custom")
    pdf = pikepdf.open(src)
    prof = pdf.make_stream(Path(icc).read_bytes())
    prof.N = 4
    pdf.Root.OutputIntents = pikepdf.Array([pdf.make_indirect(pikepdf.Dictionary(
        Type=pikepdf.Name.OutputIntent, S=pikepdf.Name.GTS_PDFX, OutputCondition=cond, Info=cond,
        OutputConditionIdentifier=ident, RegistryName="http://www.color.org", DestOutputProfile=prof))])
    for p in pdf.pages:
        set_boxes(p, spec)
    now = datetime.datetime.now(datetime.timezone.utc).astimezone()
    stamp = now.strftime("D:%Y%m%d%H%M%S") + now.strftime("%z")[:3] + "'" + now.strftime("%z")[3:] + "'"
    pdf.docinfo.Title = title
    pdf.docinfo.GTS_PDFXVersion = "PDF/X-4"
    pdf.docinfo.Trapped = pikepdf.Name("/False")
    pdf.docinfo.CreationDate = pdf.docinfo.get("/CreationDate", stamp)
    pdf.docinfo.ModDate = stamp
    with pdf.open_metadata(set_pikepdf_as_editor=False) as m:
        m.register_xml_namespace("http://www.npes.org/pdfx/ns/id/", "pdfxid")
        m["pdfxid:GTS_PDFXVersion"] = "PDF/X-4"
        m["dc:title"] = title
        m["pdf:Trapped"] = "False"
        m["xmp:CreateDate"] = now.isoformat(timespec="seconds")
        m["xmp:ModifyDate"] = now.isoformat(timespec="seconds")
        m["xmp:MetadataDate"] = now.isoformat(timespec="seconds")
        m["xmpMM:DocumentID"] = f"uuid:{uuid.uuid4()}"
        m["xmpMM:InstanceID"] = f"uuid:{uuid.uuid4()}"
        m["xmpMM:RenditionClass"] = "default"
        m["xmpMM:VersionID"] = "1"
    pdf.save(dst, force_version="1.6", fix_metadata_version=False)


def build(inputs, out, spec, a):
    icc = icc_path(a.profile)
    log(f"Profil: {icc.name}")
    notes = []
    with tempfile.TemporaryDirectory() as td:
        td = Path(td)
        parts, ntext = [], 0
        for n, p in enumerate(inputs):
            p = Path(p)
            q = td / f"in{n}.pdf"
            if p.suffix.lower() in RASTER:
                nt = raster_to_pdf(p, spec, q, upscale=not a.no_upscale)
                if nt:
                    notes.append(f"{p.name}: {nt}")
            elif p.suffix.lower() == ".svg":
                try:
                    import cairosvg
                except ImportError:
                    run([sys.executable, "-m", "pip", "install", "-q", "--break-system-packages", "cairosvg"])
                    import cairosvg
                cairosvg.svg2pdf(url=str(p), write_to=str(q))
            else:
                shutil.copy(p, q)
                if a.drop_layers:
                    hit = drop_layers(q, [x.strip() for x in a.drop_layers.split(",") if x.strip()])
                    if hit:
                        notes.append(f"{p.name}: Ebenen entfernt: {', '.join(hit)}")
            ntext += normalize_text_colors(q)
            c = td / f"c{n}.pdf"
            gs_cmyk(q, c, icc, a.keep_spots)  # je Datei: Ebenen-Sichtbarkeit, Schriften, Farben
            parts.append(c)
        cmyk = td / "cmyk.pdf"
        m = fitz.open()
        for p in parts:
            m.insert_pdf(fitz.open(p))
        if a.select:
            m.select([int(x) - 1 for x in a.select.split(",")])
        m.save(cmyk, garbage=3, deflate=True)
        notes.append(("Sonderfarben behalten; " if a.keep_spots else "Sonderfarben -> CMYK; ") + f"Farben: nach CMYK {icc.name} (Bilder perzeptiv, Vektoren/Text relativ farbmetrisch + Tiefenkompensierung); "
                     f"{ntext} schwarze/graue Textstellen auf reines K gesetzt, bunte Texte unveraendert")
        nv, ni = clamp_tac(cmyk, spec["tac"])
        if nv or ni:
            notes.append(f"Gesamtfarbauftrag auf {spec['tac']:.0f}% begrenzt: {nv} Vektorfarben, {ni} Bilder")
        geo = td / "geo.pdf"
        notes += prepare_geometry(cmyk, geo, spec, a.fit)
        title = a.title or Path(out).stem
        if a.pdfx == "auto":
            _, sc2 = scan_pdf(geo)
            a.pdfx = "4" if any(x.transparency for x in sc2) else "3"
            notes.append(f"PDF/X-{a.pdfx} gewaehlt (" + ("Transparenzen vorhanden -> X-4 behaelt Vektoren/Text" if a.pdfx == "4" else "keine Transparenzen") + ")")
        elif a.pdfx == "3":
            _, sc2 = scan_pdf(geo)
            if any(x.transparency for x in sc2):
                notes.append("ACHTUNG: PDF/X-3 erzwungen bei Transparenzen -> betroffene Seiten werden komplett mit 600 dpi gerastert (Text wird Pixel)")
        if a.pdfx == "4":
            finalize_x4(geo, out, icc, a.profile, title, spec)
        else:
            finalize_x3(geo, out, icc, a.profile, title, spec)
        if not a.no_overprint:
            c = overprint_black_text(out)
            if c:
                notes.append(f"{c} schwarze Textbloecke auf Ueberdrucken gesetzt")
    return notes


# ----------------------------------------------------------------- verify
def gs_render_cmyk(path, dpi=72):
    with tempfile.TemporaryDirectory() as td:
        run(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-dSAFER", "-sDEVICE=tiff32nc", f"-r{dpi}",
             f"-sOutputFile={td}/p%03d.tif", str(path)])
        return [np.asarray(Image.open(f)).astype(np.float32) / 255.0 * 100 for f in sorted(Path(td).glob("p*.tif"))]


def verify(path, spec, pdfx):
    rep = Report()
    pdf, scans = scan_pdf(path)
    ver = str(pdf.docinfo.get("/GTS_PDFXVersion", "")) if pdf.docinfo is not None else ""
    want = {"4": ("PDF/X-4",), "3": ("PDF/X-3",)}.get(pdfx, ("PDF/X-3", "PDF/X-4"))
    is_x4 = ver.startswith("PDF/X-4")
    if not ver.startswith(want):
        rep.add("FEHLER", None, "PDFX", f"GTS_PDFXVersion='{ver}', erwartet {want}")
    ois = pdf.Root.get("/OutputIntents")
    if not ois or "/DestOutputProfile" not in ois[0]:
        rep.add("FEHLER", None, "OUTPUTINTENT", "Kein OutputIntent mit ICC-Profil")
    else:
        rep.add("INFO", None, "OUTPUTINTENT", f"{ois[0].get('/OutputCondition', '')} / {ois[0].get('/OutputConditionIdentifier', '')}")
    if pdf.is_encrypted:
        rep.add("FEHLER", None, "VERSCHLUESSELT", "Datei ist verschluesselt")
    if spec.get("pages") and len(pdf.pages) != spec["pages"]:
        rep.add("FEHLER", None, "SEITENZAHL", f"{len(pdf.pages)} Seiten, erwartet {spec['pages']}")
    doc = fitz.open(path)
    tac = gs_render_cmyk(path, 72)
    for i, (p, sc) in enumerate(zip(pdf.pages, scans)):
        pno = i + 1
        mb, tb, bb = raw_box(p, "MediaBox"), raw_box(p, "TrimBox"), raw_box(p, "BleedBox")
        W, H = (mb[2] - mb[0]) / MM, (mb[3] - mb[1]) / MM
        if not (approx(W, spec["dw"], 0.15) and approx(H, spec["dh"], 0.15)):
            rep.add("FEHLER", pno, "DATENFORMAT", f"{W:.2f}x{H:.2f} mm statt {spec['dw']:.1f}x{spec['dh']:.1f} mm")
        tW, tH = (tb[2] - tb[0]) / MM, (tb[3] - tb[1]) / MM
        if not (approx(tW, spec["tw"], 0.15) and approx(tH, spec["th"], 0.15)):
            rep.add("FEHLER", pno, "TRIMBOX", f"TrimBox {tW:.2f}x{tH:.2f} mm statt {spec['tw']}x{spec['th']} mm")
        if "/Rotate" in p.obj and int(p.obj.Rotate) % 360:
            rep.add("FEHLER", pno, "ROTATION", "Seite hat /Rotate")
        if sc.ops["rgb"] or sc.img_cs.get("rgb") or sc.ops["lab"] or sc.img_cs.get("lab"):
            rep.add("FEHLER", pno, "RGB", f"noch RGB/Lab: {sc.ops} Bilder {sc.img_cs}")
        if sc.spots:
            rep.add("WARNUNG", pno, "SONDERFARBE", f"Sonderfarben enthalten: {', '.join(sorted(sc.spots))} (nur ok laut Datenblatt)")
        if not is_x4 and sc.transparency:
            rep.add("FEHLER", pno, "TRANSPARENZ", f"{sc.transparency} Transparenzen in PDF/X-3")
        if sc.text_noncmyk:
            rep.add("FEHLER", pno, "TEXTFARBE", f"{sc.text_noncmyk} Textstellen nicht in CMYK")
        if sc.text_black_rich:
            rep.add("WARNUNG", pno, "TEXT_TIEFSCHWARZ", f"{sc.text_black_rich} Textstellen 4-farbig schwarz (bei kleinem Text -> K100)")
        if i < len(tac):
            t = tac[i].sum(axis=2)
            mx, over = float(np.percentile(t, 99.95)), float((t > spec["tac"] + 3).mean())
            lvl = "FEHLER" if over > 0.001 else "INFO"
            rep.add(lvl, pno, "FARBAUFTRAG", f"max {mx:.0f}% (Grenze {spec['tac']:.0f}%), Flaeche ueber Grenze {over:.2%}")
        fp = doc[i]
        for im in fp.get_image_info(xrefs=True):
            tr = im.get("transform")
            if not tr:
                continue
            dw_in, dh_in = math.hypot(tr[0], tr[1]) / 72, math.hypot(tr[2], tr[3]) / 72
            bbx = fitz.Rect(im["bbox"]) & fp.rect
            if dw_in < 0.1 or dh_in < 0.1 or bbx.is_empty or bbx.width < 3 * MM:
                continue
            ppi = min(im["width"] / dw_in, im["height"] / dh_in)
            if ppi < 0.83 * spec["minppi"]:
                rep.add("WARNUNG", pno, "AUFLOESUNG", f"Bild {bbx.width / MM:.0f}x{bbx.height / MM:.0f} mm mit {ppi:.0f} ppi")
        if fp.first_annot or fp.first_widget:
            rep.add("FEHLER", pno, "ANMERKUNGEN", "Kommentare/Formularfelder vorhanden")
    out = run(["pdffonts", str(path)]).splitlines()[2:]
    for ln in out:
        cols = ln.split()
        if len(cols) >= 5:
            # Spalten: name type [encoding] emb sub uni object ID  -> emb ist 5. von hinten
            emb = cols[-5]
            if emb == "no":
                rep.add("FEHLER", None, "SCHRIFT", f"nicht eingebettet: {cols[0]}")
    return rep


# ------------------------------------------------------------------ proof
def proof(paths, spec, outdir, dpi=110, tiles=False):
    outdir = Path(outdir)
    outdir.mkdir(parents=True, exist_ok=True)
    try:
        fitz.TOOLS.set_icc(True)
    except Exception:
        pass
    files, texts, n = [], [], 0
    with tempfile.TemporaryDirectory() as td:
        for path in paths:
            path = Path(path)
            src = path
            if path.suffix.lower() in RASTER:
                src = Path(td) / f"{path.stem}.pdf"
                raster_to_pdf(path, spec, src, upscale=False)
            doc = fitz.open(src)
            rp = pikepdf.open(src)
            for i, fp in enumerate(doc):
                n += 1
                g = detect_geometry(fp, rp.pages[i], spec, None)
                pix = fp.get_pixmap(dpi=dpi, alpha=False)
                im = Image.frombytes("RGB", (pix.w, pix.h), pix.samples).convert("RGBA")
                ov = Image.new("RGBA", im.size, (0, 0, 0, 0))
                d = ImageDraw.Draw(ov)
                k = dpi / 72
                if g["trim"] is not None:
                    t, s = g["trim"], g["scale"]
                    T = [v * k for v in (t.x0, t.y0, t.x1, t.y1)]
                    # Beschnittbereich rot schraffiert
                    for box in ((0, 0, im.width, T[1]), (0, T[3], im.width, im.height), (0, T[1], T[0], T[3]), (T[2], T[1], im.width, T[3])):
                        if box[2] > box[0] and box[3] > box[1]:
                            d.rectangle(box, fill=(255, 0, 0, 70))
                    d.rectangle(T, outline=(255, 0, 0, 255), width=2)
                    sm = spec["safe"] * MM / s * k
                    S = [T[0] + sm, T[1] + sm, T[2] - sm, T[3] - sm]
                    for x in range(int(S[0]), int(S[2]), 12):
                        d.line((x, S[1], x + 6, S[1]), fill=(0, 170, 0, 255), width=2)
                        d.line((x, S[3], x + 6, S[3]), fill=(0, 170, 0, 255), width=2)
                    for y in range(int(S[1]), int(S[3]), 12):
                        d.line((S[0], y, S[0], y + 6), fill=(0, 170, 0, 255), width=2)
                        d.line((S[2], y, S[2], y + 6), fill=(0, 170, 0, 255), width=2)
                    for fx in spec.get("folds", []):
                        xs = [T[0] + fx * MM / s * k] if n % 2 == 1 else [T[2] - fx * MM / s * k]
                        for x in xs:
                            for y in range(int(T[1]), int(T[3]), 14):
                                d.line((x, y, x, y + 7), fill=(0, 90, 255, 255), width=2)
                    trimmed = Image.alpha_composite(im, Image.new("RGBA", im.size, (0, 0, 0, 0))).crop([int(round(v)) for v in T]).convert("RGB")
                    trimmed.save(outdir / f"p{n:02d}_endformat.png")
                out = Image.alpha_composite(im, ov).convert("RGB")
                out.save(outdir / f"p{n:02d}_overlay.png")
                if tiles:  # 300-dpi-Kacheln zum Lesen von Kleingedrucktem / Schaerfe-Check (~ 250 % Zoom)
                    big = fp.get_pixmap(dpi=300, alpha=False)
                    bim = Image.frombytes("RGB", (big.w, big.h), big.samples)
                    cols, rows = (2, 3) if bim.height > bim.width else (3, 2)
                    tw_, th_ = math.ceil(bim.width / cols), math.ceil(bim.height / rows)
                    for r_ in range(rows):
                        for c_ in range(cols):
                            bim.crop((c_ * tw_, r_ * th_, min(bim.width, (c_ + 1) * tw_), min(bim.height, (r_ + 1) * th_))).save(
                                outdir / f"p{n:02d}_kachel_{r_ + 1}{c_ + 1}.png")
                files.append(str(outdir / f"p{n:02d}_overlay.png"))
                lines = []
                for b in fp.get_text("dict")["blocks"]:
                    for ln in b.get("lines", []):
                        tx = "".join(sp["text"] for sp in ln["spans"]).strip()
                        if tx:
                            sz = max(sp["size"] for sp in ln["spans"]) * (g.get("scale") or 1)
                            lines.append(f"[{sz:.1f}pt] {tx}")
                texts.append(f"=== Seite {n} ({path.name}) ===\n" + ("\n".join(lines) if lines else "(kein extrahierbarer Text - Bild visuell lesen)"))
    (outdir / "text.txt").write_text("\n\n".join(texts), encoding="utf-8")
    return files


def _span_color(pg, bbox, cmyk):
    """Exakte Textfarbe aus Render ohne Kantenglaettung (haeufigste Nicht-Hintergrund-Farbe)."""
    fitz.TOOLS.set_icc(False)
    fitz.TOOLS.set_aa_level(0)
    pix = pg.get_pixmap(dpi=600, clip=fitz.Rect(bbox), colorspace=fitz.csCMYK if cmyk else fitz.csRGB, alpha=False)
    fitz.TOOLS.set_aa_level(8)
    a = np.frombuffer(pix.samples, dtype=np.uint8).reshape(pix.h, pix.w, pix.n).astype(int)
    border = np.concatenate([a[0], a[-1], a[:, 0], a[:, -1]])
    v, c = np.unique(border, axis=0, return_counts=True)
    bg = v[c.argmax()]
    m = np.abs(a - bg).max(axis=2) > 10
    if not m.any():
        return None
    v, c = np.unique(a[m], axis=0, return_counts=True)
    return tuple(float(x) / 255 for x in v[c.argmax()])


def fixtext(src, dst, page, old, new):
    """Tippfehler im ORIGINAL-PDF korrigieren: Span schwaerzen und mit gleicher Schrift/Groesse/Farbe neu setzen."""
    doc = fitz.open(src)
    pg = doc[page - 1]
    spans = [sp for b in pg.get_text("dict")["blocks"] for ln in b.get("lines", []) for sp in ln["spans"] if old in sp["text"]]
    if not spans:
        sys.exit(f"'{old}' auf Seite {page} nicht gefunden (Text evtl. in Pfaden/Bild -> in der Quelle korrigieren)")
    msgs = []
    fonts = {f[3].split("+")[-1]: f[0] for f in pg.get_fonts(full=True)}
    _, scans = scan_pdf(src)
    cmyk = scans[page - 1].ops["rgb"] == 0 and scans[page - 1].ops["cmyk"] > 0
    for sp in spans:
        text = sp["text"].replace(old, new)
        font = fitz.Font("helv")
        xref = fonts.get(sp["font"].split("+")[-1])
        buf = doc.extract_font(xref)[3] if xref else b""
        if buf:
            try:
                f = fitz.Font(fontbuffer=buf)
                missing = [ch for ch in set(text) if not ch.isspace() and not f.has_glyph(ord(ch))]
                if missing:
                    msgs.append(f"Schrift {sp['font']} (Teilmenge) ohne Glyphen fuer '{''.join(missing)}' -> Helvetica-Ersatz, besser in Quelle korrigieren")
                else:
                    font = f
            except Exception as e:
                msgs.append(f"Schrift {sp['font']} nicht nutzbar ({e}) -> Helvetica-Ersatz")
        else:
            msgs.append(f"Schrift {sp['font']} nicht eingebettet -> Helvetica")
        c = sp["color"]
        col = _span_color(pg, sp["bbox"], cmyk) or (((c >> 16) & 255) / 255, ((c >> 8) & 255) / 255, (c & 255) / 255)
        pg.add_redact_annot(fitz.Rect(sp["bbox"]) + (0.2, 0.5, -0.2, -0.5), fill=False)
        pg.apply_redactions(images=fitz.PDF_REDACT_IMAGE_NONE, graphics=fitz.PDF_REDACT_LINE_ART_NONE)
        tw = fitz.TextWriter(pg.rect)
        tw.append(fitz.Point(sp["origin"]), text, font=font, fontsize=sp["size"])
        tw.write_text(pg, color=col)
        msgs.append(f"S.{page}: '{sp['text']}' -> '{text}' ({sp['font']}, {sp['size']:.1f} pt, Breite alt {sp['bbox'][2] - sp['bbox'][0]:.1f} / neu {font.text_length(text, sp['size']):.1f} pt)")
    doc.save(dst, garbage=3, deflate=True)
    return msgs


def to_tiff(path, outdir, icc):
    outdir = Path(outdir)
    outdir.mkdir(parents=True, exist_ok=True)
    run(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-dSAFER", "-sDEVICE=tiff32nc", "-r300", "-sCompression=lzw",
         "-dTextAlphaBits=4", "-dGraphicsAlphaBits=4", f"-sOutputFile={outdir}/{Path(path).stem}_S%02d.tif", str(path)])
    prof = Path(icc).read_bytes()
    for f in sorted(outdir.glob(f"{Path(path).stem}_S*.tif")):
        Image.open(f).save(f, compression="tiff_lzw", dpi=(300, 300), icc_profile=prof)
    return sorted(str(f) for f in outdir.glob(f"{Path(path).stem}_S*.tif"))


# ------------------------------------------------------------------- main
def check_env():
    ok = True
    for b in ("gs", "pdffonts"):
        if not shutil.which(b):
            ok = False
            print(f"fehlt: {b}")
    for k, v in PROFILES.items():
        print(f"{k:13s} {'ok ' if (ICC_DIR / v[0]).exists() else 'FEHLT'} {v[0]}")
    if not ok or not (ICC_DIR / PROFILES['isocoated300'][0]).exists():
        print("Setup: sudo apt-get update && sudo apt-get install -y ghostscript poppler-utils icc-profiles")
        print("Profile woanders? export FA_ICC_DIR=/pfad/zu/den/eci-profilen (Download: eci.org)")
        sys.exit(1)
    print("Umgebung ok")


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    sub = ap.add_subparsers(dest="cmd", required=True)
    sub.add_parser("check-env")
    p = sub.add_parser("inspect"); p.add_argument("inputs", nargs="+"); add_spec_args(p); p.add_argument("--json")
    p = sub.add_parser("proof"); p.add_argument("inputs", nargs="+"); add_spec_args(p); p.add_argument("--out", required=True); p.add_argument("--tiles", action="store_true")
    p = sub.add_parser("build"); p.add_argument("inputs", nargs="+"); p.add_argument("-o", "--out", required=True); add_spec_args(p)
    p.add_argument("--pdfx", choices=["auto", "3", "4"], default="auto"); p.add_argument("--profile", default="isocoated300")
    p.add_argument("--fit", choices=["center", "cover", "contain", "scale"]); p.add_argument("--no-upscale", action="store_true")
    p.add_argument("--no-overprint", action="store_true"); p.add_argument("--select", help="Seiten 1-basiert, z. B. 1,2")
    p.add_argument("--keep-spots", action="store_true", help="Sonderfarben behalten (nur wenn Datenblatt sie verlangt)")
    p.add_argument("--title"); p.add_argument("--drop-layers", help="sichtbare Hilfsebenen entfernen, z. B. 'Stanz,Bemass,Vorlage'")
    p = sub.add_parser("verify"); p.add_argument("pdf"); add_spec_args(p); p.add_argument("--pdfx", choices=["auto", "3", "4"], default="auto")
    p = sub.add_parser("fixtext"); p.add_argument("pdf"); p.add_argument("-o", "--out", required=True)
    p.add_argument("--page", type=int, required=True); p.add_argument("--old", required=True); p.add_argument("--new", required=True)
    p = sub.add_parser("tiff"); p.add_argument("pdf"); p.add_argument("--out", required=True); p.add_argument("--profile", default="isocoated300")
    a = ap.parse_args()
    if a.cmd == "check-env":
        return check_env()
    if a.cmd == "fixtext":
        print("\n".join(fixtext(a.pdf, a.out, a.page, a.old, a.new)))
        return
    if a.cmd == "tiff":
        print("\n".join(to_tiff(a.pdf, a.out, icc_path(a.profile))))
        return
    spec = make_spec(a)
    print(f"Spezifikation: Endformat {spec['tw']}x{spec['th']} mm | Datenformat {spec['dw']:.1f}x{spec['dh']:.1f} mm | "
          f"Beschnitt L{spec['bl']} R{spec['br']} O{spec['bt']} U{spec['bb']} | Sicherheit {spec['safe']} mm | TAC {spec['tac']:.0f}% | min {spec['minppi']:.0f} ppi")
    if a.cmd == "inspect":
        rep, pinfo = inspect(a.inputs, spec)
        for pi in pinfo:
            print("Seite", pi)
        print(rep.text())
        if a.json:
            Path(a.json).write_text(json.dumps(dict(pages=pinfo, issues=rep.items), ensure_ascii=False, indent=1, default=str))
    elif a.cmd == "proof":
        print("\n".join(proof(a.inputs, spec, a.out, tiles=a.tiles)))
        print(f"Text: {Path(a.out) / 'text.txt'}")
    elif a.cmd == "build":
        for n in build(a.inputs, a.out, spec, a):
            print("-", n)
        print("geschrieben:", a.out)
    elif a.cmd == "verify":
        rep = verify(a.pdf, spec, a.pdfx)
        print(rep.text())
        sys.exit(1 if rep.has_errors() else 0)


if __name__ == "__main__":
    main()
# <<< fa_tool.py
```