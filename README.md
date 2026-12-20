# Desa Kayu

Klickbarer Prototyp der Verwaltungs-App für die 4 Desa-Kayu-Bungalows in Canggu, Bali.
Installierbar auf dem iPhone als Web-App (PWA). Häuser, Probleme und Lernfälle stammen aus der Airbnb-Auswertung 2026, Gästenamen sind geändert. Finanzzahlen und Wartungskosten sind Beispiele, außer euren eigenen Einträgen und Belegen.

## Auf dem iPhone installieren
1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Unten auf **Teilen** tippen.
3. **„Zum Home-Bildschirm“** wählen.

## Dateien
- `index.html` – die komplette App (Übersicht, Freigaben, Kalender, Postfach, Plan für morgen, Wartung, Anreise-Paket, Belege, Team, Wissen, Finanzen, Agents)
- `vendor/anthropic-sdk.js` – offizielles Anthropic-SDK, als eine Datei gebündelt (für den Finanz-Agent)
- `vendor/jspdf.js` – jsPDF, als eine Datei gebündelt (für das Anreise-PDF)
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

## Betrieb (Rückmeldung eines Investors, Dezember 2026)
- **Meldekette (Team):** Wer bei Störungen sofort Bescheid bekommt, mit WhatsApp-Nummer, E-Mail und Sprache. Die Kontaktdaten bleiben auf dem Gerät.
- **Wartung & Störungen:** Liste oder Board mit Foto, Haus, Priorität, Kostenvoranschlag und tatsächlichen Kosten. Eine Rechnung aus „Belege“ lässt sich einem Eintrag zuordnen und ergibt die tatsächlichen Kosten.
- **Anreise-Paket:** Google-Maps-Pin, Wegbeschreibung in Schritten mit Fotos und eine Nachricht an die Gäste. Daraus entsteht ein PDF („How to find …“) pro Haus.
- **Plan für morgen:** Wer reist ab, wer kommt an, was muss geprüft werden. Die Erinnerung am Vorabend geht an alle, die im Team „Plan für morgen“ aktiviert haben.
- Im Prototyp verschickt die App nichts selbst: Die Knöpfe öffnen WhatsApp oder E-Mail mit fertigem Text. Automatisches Senden braucht die WhatsApp Business API und einen kleinen Server (nächste Ausbaustufe).
