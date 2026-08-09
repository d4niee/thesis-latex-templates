# Generisches LaTeX-Thesis-Template

Dieses Template basiert auf der technischen Struktur einer realen Masterarbeit, enthält aber ausschließlich neutrale Beispielinhalte. Es bringt Titelseite, Kurzfassung und Abstract, Inhalts- und Verzeichnisse, Beispielkapitel, Abbildungs- und Tabellenplatzhalter, Quellcode, Literaturverzeichnis, Abkürzungsverzeichnis, Anhang und Eigenständigkeitserklärung mit.

## Template anpassen

1. Tragen Sie in `vars.tex` Hochschule, Titel, Name und Prüfungsdaten ein.
2. Ersetzen Sie die Texte in `chapters/` und ergänzen oder entfernen Sie Kapitel in `main.tex`.
3. Legen Sie Abbildungen in `images/` ab und binden Sie diese mit `\\includegraphics` ein. Der vorhandene `\\placeholderfigure` funktioniert ohne Bilddatei.
4. Pflegen Sie Literatur in `references.bib` und zitieren Sie mit `\\textcite`, `\\parencite` oder `\\cite`.
5. Ergänzen Sie Abkürzungen in `appendix/acronyms.tex` und verwenden Sie diese mit `\\gls{...}`.
6. Stimmen Sie Titelseite und Eigenständigkeitserklärung mit den Vorgaben Ihrer Hochschule ab.

## Bauen mit Docker (empfohlen)

Voraussetzung ist eine laufende Docker-Engine. Führen Sie die Befehle im Repository-Hauptverzeichnis aus.

### Vorhandenes Builder-Image verwenden

PowerShell:

```powershell
docker pull dani251/tex-pdf-builder:latest
docker run --rm `
  -v "${PWD}:/work" `
  dani251/tex-pdf-builder:latest `
  -w /work -s main.tex -o thesis-template.pdf -r latexmk-xelatex -C
```

Linux/macOS:

```bash
docker run --rm \
  -v "$PWD:/work" \
  dani251/tex-pdf-builder:latest \
  -w /work -s main.tex -o thesis-template.pdf -r latexmk-xelatex -C
```

Die fertige PDF liegt danach als `thesis-template.pdf` im Hauptverzeichnis.

### Builder-Image selbst erstellen

```powershell
docker build -t thesis-latex:local .
docker run --rm `
  -v "${PWD}:/work" `
  thesis-latex:local `
  -w /work -s main.tex -o thesis-template.pdf -r latexmk-xelatex -C
```

Das lokale Image enthält ein vollständiges TeX Live und ist entsprechend groß. Das Projekt benötigt XeLaTeX oder LuaLaTeX, weil lokale OpenType-/TrueType-Schriften verwendet werden.

## Lokal ohne Docker

Mit installiertem TeX Live, XeLaTeX, Biber und `latexmk`:

```bash
latexmk -xelatex main.tex
```

Aufräumen:

```bash
latexmk -C
```

## Projektstruktur

```text
main.tex                 Dokumentstruktur
vars.tex                 Metadaten
preamble/header.tex      Pakete und Layout
chapters/                Hauptkapitel
appendix/                Abkürzungen und Anhang
images/                  Eigene Abbildungen
references.bib           Literaturdatenbank
Dockerfile               Reproduzierbare Build-Umgebung
build-latex.sh            Build-Skript im Container
```
