# CLAUDE.md – DepotDuell

Rechner: Altersvorsorgedepot, Riester oder freier ETF-Sparplan im Vergleich (vereinfachtes Modell, keine Steuerberatung). Unter `/DepotDuell/` auf GitHub Pages.
Kein Build, kein npm, kein Login: reines HTML/CSS/JS; PDF-Export mit lokal eingebundenem jsPDF.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (Konstante `CACHE = 'depotduell-vN'`, neue Datei in `ASSETS`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Keine Schlüssel oder privaten Daten im Repo.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: CSS (`<style>`), Markup (Annahmen-Formular + Ergebnis), Rechenmodell, Diagramme, Export |
| `shared/jspdf.umd.min.js` | jsPDF (lokal, für den PDF-Export) |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `sw.js` | Service Worker (Offline) |
| `manifest.json`, `icon.svg`, `icon-maskable.svg`, `icons/` | PWA |

## Hinweise
- Handy (< 768 px, JS `mobile`): Dock mit Kurzwerten und Reitern Eingaben · Ergebnis · Ausland (`body[data-tab]`).
- Ab 768 px zwei Spalten, Annahmen und Ergebnis scrollen getrennt, die Seite füllt genau das Fenster.
- Geteilter Link `#w&<feld-id>=<wert>` (`shareUrl`, `fromLink`): Feld-IDs im Formular daher nicht umbenennen; gespeichert wird erst bei einer eigenen Änderung.
- „Wunschbetrag“ (`renderGoal`, `localStorage['depotduell-wunsch']`) und „Was am meisten bewirkt“ (`renderLevers`) rechnen nur über `simulate()`, keine eigenen Formeln.
- Touch: Regler nur am Knopf greifbar (Spur lässt Scrollen durch), dazu Minus/Plus `.step`.

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Annahmen-Spalte 340 px (iPad hoch, Kopfzeile kompakt) · 360 px · 420 px ab 1600 px (Seite 1440 px); Blöcke am Ende des `<style>`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
