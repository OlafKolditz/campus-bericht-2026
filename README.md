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
| `\listoftodos` | automatische To-do-Liste aller `\todo{…}` (am Berichtsende) |
| `\todosaus` / `\todosein` | in `main.tex`: alle `\todo{…}` und die To-do-Liste aus- bzw. einblenden |
| `\erledigt`, `\laufend`, `\geplant` | Statussymbole für Tabellen |
| `\tabkopf \tk{Spalte} & …` | farbiger Tabellenkopf |
| `\begin{itemize}[tight]` oder `\begin{itemize}\tightlist` | kompakte Liste ohne Zusatzabstände (auch für `enumerate`) |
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

## To-do-Liste: Vor der Endfassung

Stand: 17.12.2026. Erledigte Punkte bitte abhaken (`[x]`).

**Inhalt**
- [ ] Alle `\todo{…}`-Platzhalter füllen oder entfernen (Stand: 92 Stück; Suche nach `\todo{`)
- [ ] Fehlende Querverweise in Kapitel 2 ergänzen: `\ref{abb:GIS_Layer}`, `\ref{}`, `\ref{...}` (erscheinen als „??“)
- [ ] Kapitel 6, Abschnitt „Mikrobiologie“: Text ergänzen (Platzhalter nach Klammerfehler)
- [ ] Projektteam (Vorspann): Namen zu den Kürzeln eintragen
- [ ] Kapitel 1: Zieljahr „204x“ prüfen; Zeiträume für Phase 2 und 3 ergänzen
- [ ] Kapitel 1: Zeitplan (Gantt) und Meilensteine 2026 mit echten Daten füllen
- [ ] Feldauslegung abstimmen: 83 Sonden à 75 m (Kap. 4) vs. 30–40 Sonden bis 100 m (Kap. 1)
- [ ] Anhang A: Langformen von KONATES und BGR-I ergänzen

**Literatur (`literatur.bib`)**
- [x] Weiß et al. 2027 (KONATES-Buch, Springer Spektrum) vervollständigt
- [ ] Dörnbrack et al. 2025 und 2026: Titel und Erscheinungsort ergänzen
- [ ] Hastreiter et al. 2026: Band und Seiten; Jäschke et al. 2026: Autoren und Status
- [ ] LfULG-Webquellen: Abrufdaten ergänzen (sonst „o. D.[a–d]“)
- [ ] Ggf. Geoenergiekonzept EasyQuart aufnehmen
- [ ] Studie der Tilia GmbH (Kap. 7.2): Titel, Jahr und Auftraggeber in `literatur.bib` ergänzen

**Abbildungen und Rechte**
- [ ] Nutzungsrechte prüfen: Google-Luftbild (Abb. 4.2), OpenStreetMap-Hinweis (Abb. 4.3), Screenshots Kapitel 3
- [ ] Abbildungen komprimieren, vor allem `Kap3-*.png` → JPEG (PDF derzeit ca. 35 MB)

**Layout und Technik**
- [x] Ziffern auf einheitliche Höhe gesetzt (Option `lining` statt `osf` in `style/campusbericht.sty`, 18.12.2026)
- [ ] Label ohne Umlaut: `abb:erdwärmesonden-ansicht` → `abb:erdwaermesonden-ansicht` (Kap. 3)
- [ ] Fußzeile „Entwurf – nur für den internen Gebrauch“ in `main.tex` (`\berichtfusszeile`) anpassen
- [ ] Arbeitsstand auf der Titelseite (`\berichtstand`) auf festes Datum setzen
- [ ] Abschließend kompilieren: keine Fehler, keine „??“, keine Overfull-Warnungen
