# Al Altın

Aktuelle Goldpreise als installierbare Web-App (PWA): 24, 22, 21, 18 und 14 Karat sowie Cumhuriyet- und Reşat-Münzen mit Ankauf und Verkauf, in EUR, TRY und USD, auf Deutsch und Türkisch.

- `index.html` – die App
- `manifest.webmanifest`, `icons/` – App-Name und Symbole
- `sw.js` – Offline-Start

Kurse: mehrere freie Quellen mit automatischem Wechsel (gold-api.com, Swissquote, Coinbase PAXG, currency-api). Wechselkurse: EZB über frankfurter.dev.

---

# Goldbach Areal (`goldbach/`)

Eine App für alle Geschäfte am Goldbach Areal: Köz Steak & More, Köz Restaurant & Café, Eis Café am Goldbach, Goldbach Supermarkt, Rubin Gold Diamond, Köz Döner & Tantuni.

- `goldbach/index.html`: App für Gäste. Startseite mit Angeboten und Neuigkeiten aller Geschäfte, jedes Geschäft hat ein eigenes Feld (Speisekarte bzw. Preise, Angebote, Info, Reservieren). Deutsch und Türkisch.
- `goldbach/personal.html`: Seite fürs Personal. Bestellungen live annehmen, Inhalte (Angebote, Neuigkeiten, Speisekarte, Preise) pflegen, QR-Codes für die Tische drucken.
- `goldbach/data.json`: alle Inhalte. Wird über personal.html gespeichert (GitHub-Schlüssel nötig). **Die Speisekarten und Preise sind Beispieldaten**, bis die Geschäfte sie ersetzen.

## Bestellen am Tisch
- Jeder Tisch bekommt einen QR-Code (personal.html → QR-Codes). Er ist mit einem Geheimschlüssel des Geschäfts unterschrieben.
- Nur wer den QR-Code scannt, kann bestellen, und nur beim Geschäft dieses Tisches. Die Freigabe gilt 3 Stunden (`bestellung.tischMinuten`). Ohne Scan lassen sich Speisekarten und Preise nur ansehen.
- Bestellungen gehen über [ntfy.sh](https://ntfy.sh) (kostenloser Push-Dienst, ohne Konto) an personal.html. Das Personal nimmt an, meldet „fertig“ oder lehnt ab, und der Gast sieht den Status live.
- personal.html prüft die Unterschrift: Bestellungen mit gefälschter Tischnummer werden als „Ungültiger QR-Code“ markiert. Jedes Gerät, das Bestellungen annimmt, braucht dafür den Schlüssel (Zugang → Kopieren / Eingeben).

## Angebote-Benachrichtigungen
Gäste folgen Geschäften (Glocke). Neue Angebote werden gemeldet, sobald die App geöffnet wird und live, solange sie offen ist. Wird die App installiert (Chrome/Android), prüft sie zusätzlich im Hintergrund. Echte Push-Nachrichten bei geschlossener App auf allen Handys (auch iPhone) brauchen später einen eigenen Push-Server.

## Später
Reservierung mit E-Mail-Bestätigung (das Feld „Reservieren“ ist schon da und zeigt „kommt bald“).
