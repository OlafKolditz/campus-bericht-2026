# Jahresbericht 2026 – Campus „Wissenschaftspark Leipzig“

LaTeX-Projekt für den Fortschrittsbericht 2026 zur Planung der oberflächennahen
Geothermieanlage und zum Digitalen Zwilling des Campus.

## Kompilieren

- **Overleaf:** Compiler *pdfLaTeX*, Hauptdokument `main.tex` (Standard). Biber läuft automatisch.
- **Lokal:** `latexmk -pdf main.tex` (TeX Live oder MiKTeX; Einstellungen in `latexmkrc`).

Benötigte Pakete (in TeX Live/Overleaf enthalten): KOMA-Script, libertinus,
sourcesanspro, sourcecodepro, fontawesome5, tcolorbox, pgfgantt, siunitx, biblatex/biber.

## Struktur

| Datei / Ordner | Inhalt | Verantwortlich |
|---|---|---|
| `main.tex` | Hauptdokument, Metadaten (Titel, Stand) | – |
| `style/campusbericht.sty` | Layout: Schriften, Farben, Kästen, Kopfzeilen | – |
| `style/titelseite.tex` | Titelseite (TikZ-Grafik) | – |
| `kapitel/00-vorspann.tex` | Zusammenfassung, Projektteam | alle |
| `kapitel/01-roadmap.tex` | Roadmap | OK, RT (HW beratend) |
| `kapitel/02-gis.tex` | GIS-Projekt zum Campus | DA |
| `kapitel/03-digitaler-zwilling.tex` | Digitaler Zwilling | AC (KR beratend) |
| `kapitel/04-standortmodell.tex` | Standortmodell und Planungsmodell Geothermie | MD, MJ |
| `kapitel/05-geophysik.tex` | Planung der geophysikalischen Erkundung | NH, UW |
| `kapitel/06-forschungsprogramm.tex` | Forschungsprogramm | alle |
| `kapitel/07-infrastruktur-kosten.tex` | Infrastruktur- und Kostenplanung | AR, RT, OK |
| `kapitel/08-ausblick.tex` | Ausblick 2027 | alle |
| `kapitel/anhang.tex` | Anlage A: Abkürzungen | – |
| `kapitel/anlage-b-datenbasis.tex` | Anlage B: Geologische und hydrogeologische Datenbasis | – |
| `abbildungen/` | Grafiken (PDF/PNG), Einbinden mit `\includegraphics{name}` | – |
| `literatur.bib` | Literatur (BibLaTeX), zitieren mit `\parencite{key}` | – |

Jede Person arbeitet möglichst nur in „ihrer“ Kapiteldatei – so gibt es bei der
Synchronisation über GitHub kaum Konflikte.

## Befehle und Kästen

| Befehl | Wirkung |
|---|---|
| `\kapitelteam{\kz{OK}, \kz{RT}}{\kz{HW}}` | Zeile „Verantwortlich / Beratend“ unter dem Kapiteltitel |
| `\kz{OK}` | Personenkürzel einheitlich setzen |
| `\todo{…}` | orange Platzhalter für fehlenden Text (vor Abgabe entfernen) |
| `\erledigt`, `\laufend`, `\geplant` | Statussymbole für Tabellen |
| `\tabkopf \tk{Spalte} & …` | farbiger Tabellenkopf |
| `kernaussagen` | blauer Kasten mit Kernaussagen am Kapitelanfang |
| `meilenstein` | grüner Kasten für erreichte Meilensteine |
| `forschungsidee{Titel}` | oranger Kasten für Forschungsideen |
| `offenepunkte` | Kasten für offene Punkte / Entscheidungsbedarf |

Beispiel:

```latex
\begin{forschungsidee}{Mikrobielle Aktivität im Sondenumfeld}
\textbf{Fragestellung:} …
\end{forschungsidee}
```

## Arbeitsablauf GitHub ↔ Overleaf

1. Lokale Änderungen committen und nach GitHub pushen.
2. In Overleaf: *Menü → GitHub → Pull GitHub changes into Overleaf*.
3. Korrekturen in Overleaf: *Menü → GitHub → Push Overleaf changes to GitHub*, danach lokal `git pull`.
