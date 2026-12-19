# Desa Kayu

Klickbarer Prototyp der Verwaltungs-App für die 4 Desa-Kayu-Bungalows in Canggu, Bali.
Installierbar auf dem iPhone als Web-App (PWA). **Alle Daten sind erfundene Beispieldaten.**

## Auf dem iPhone installieren
1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Unten auf **Teilen** tippen.
3. **„Zum Home-Bildschirm“** wählen.

## Dateien
- `index.html` – die komplette App (Übersicht, Freigaben, Kalender, Postfach, Tickets, Finanzen, Belege, Agents)
- `vendor/anthropic-sdk.js` – offizielles Anthropic-SDK, als eine Datei gebündelt (für den Finanz-Agent)
- `manifest.webmanifest` – App-Name, Farben, Icons
- `sw.js` – Offline-Cache (bei Änderungen `VERSION` erhöhen)
- `icons/` – App-Icons

## Veröffentlichen
Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

## Belege (Finanz-Agent + Google Drive)
- Rechnung fotografieren oder als Foto/PDF hochladen → der Finanz-Agent (Claude) liest Datum, Lieferant, Betrag, Steuer, Kategorie und Haus aus → kurz prüfen → speichern.
- Gespeicherte Belege fließen in **Finanzen** ein (Kategorien mit Belegen zeigen echte statt Beispielzahlen).
- Ablage in Google Drive: `Desa Kayu – Belege / Jahr / MM Monat / Datum_Haus_Kategorie_Lieferant_Betrag.jpg`, dazu `Belegliste JAHR.csv` für den Steuerberater.
- Einrichtung in der App unter **Belege → Einrichtung**. Claude-Schlüssel, Google-Client-ID und Ordner werden nur auf dem jeweiligen Gerät gespeichert, nicht im Repository.
- Google Cloud: Drive API aktivieren, OAuth-Zustimmungsbildschirm (Testmodus, Investoren als Testnutzer), OAuth-Client „Webanwendung“ mit
  - autorisiertem JavaScript-Ursprung `https://bingus-ai.github.io`
  - autorisierter Weiterleitungs-URI `https://bingus-ai.github.io/Desa-Kayu/`
