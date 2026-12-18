# Desa Kayu

Klickbarer Prototyp der Verwaltungs-App für die 4 Desa-Kayu-Bungalows in Canggu, Bali.
Installierbar auf dem iPhone als Web-App (PWA). **Alle Daten sind erfundene Beispieldaten.**

## Auf dem iPhone installieren
1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Unten auf **Teilen** tippen.
3. **„Zum Home-Bildschirm“** wählen.

## Dateien
- `index.html` – die komplette App (Übersicht, Freigaben, Kalender, Postfach, Tickets, Finanzen, Agents)
- `manifest.webmanifest` – App-Name, Farben, Icons
- `sw.js` – Offline-Cache (bei Änderungen `VERSION` erhöhen)
- `icons/` – App-Icons

## Veröffentlichen
Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
