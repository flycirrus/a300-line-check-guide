# A300 Line Check Guide

Lernhilfe zur Vorbereitung auf das Line Training / LIFUS (A300-600F).
Beantwortet die Punkte der LIFUS Training Item List (Form 23A, S. 5–20) aus
OM-A, OM-B, OM-D und FCOM – jeweils mit Quellenangabe.

> Nur zur Vorbereitung. Im Flugbetrieb gelten ausschließlich die aktuellen Handbücher.

## Nutzung

Einzelne Datei, kein Build. Lokal einfach `index.html` im Browser öffnen.
Online per Vercel (siehe unten).

## Funktionen

- **12 Kapitel** von Flugvorbereitung bis Emergency Procedures, jedes in eigener
  Farbe, aufklappbar.
- **Interaktive Fuel-/Wing-Bending-Karte** (Kapitel „Fuel and Wing Bending"):
  Schieberegler für Zero Fuel Weight und Tankmengen, mitzeichnende Flugzeug-Grafik,
  zeigt live, wann Center-Tank-Sprit gegen die MZFW zählt. Funktioniert auch auf
  dem Handy (Touch). Auch einzeln unter `/fuel-wing-bending.html`.
- **Suche** mit Treffer-Hervorhebung.
- **Lern-Marker pro Abschnitt** – auf das Symbol rechts im Abschnittstitel klicken,
  dann wählen:
  - ★ **Favorit** (gold)
  - ‼ **Wichtig / unsicher** (rot)
  - ◐ **Nochmal anschauen** (gelb)
  - ✓ **Sitzt** (grün)

  Markierte Abschnitte bekommen einen farbigen Rand. Über die Filterleiste
  (Alle / Favoriten / Wichtig / Nochmal / Sitzt) nur die gewünschten anzeigen.
- **Gespeichert im Browser** (localStorage) – bleibt auf dem Gerät erhalten.
- **Sichern / Laden** (⤓ / ⤒): Markierungen als `.json` exportieren und auf
  einem anderen Gerät wieder einlesen.
- **Hell/Dunkel** automatisch nach Systemeinstellung.
- **Drucken / PDF**: beim Drucken klappt alles auf. Fertiges PDF liegt bei
  (`A300 Line Check Guide.pdf`).

## Offline nutzen (PWA)

Die Seite ist eine Progressive Web App und funktioniert nach dem ersten Online-Aufruf
komplett offline (Service-Worker `sw.js` cached Seiten, PDF, Icons; die Schrift der
Fuel-Seite wird nach dem ersten Laden mitgecacht).

- **iPhone (Safari):** Teilen-Symbol → „Zum Home-Bildschirm". Danach startet es wie
  eine App und läuft ohne Netz.
- **Android (Chrome):** Menü → „App installieren" / „Zum Startbildschirm hinzufügen".
- Updates ziehen automatisch beim nächsten Online-Start.

## Bei Vercel verbinden

1. Auf [vercel.com](https://vercel.com) mit GitHub anmelden.
2. **Add New… → Project** und dieses Repo importieren.
3. Framework Preset: **Other** (statische Seite, kein Build nötig),
   Output = Root. Deploy.

Danach liefert Vercel `index.html` direkt aus; jeder Push auf `main` deployt neu.
