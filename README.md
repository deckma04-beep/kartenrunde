# Kartenrunde

Bayerische Kartenspiele im Browser: **Schnauz** (2 bis 9 Spieler) und **Grasobern** (4 Spieler).
Man spielt allein gegen Computer-Gegner oder online mit Freunden.

## Online spielen

1. Seite öffnen, Namen eingeben und „Schnauz-Tisch eröffnen“ oder „Grasobern-Tisch eröffnen“ tippen.
2. Den angezeigten Link an die Freunde schicken. Sie brauchen keine Anmeldung.
3. Wenn alle sitzen, „Spiel starten“ tippen. Freie Plätze übernimmt der Computer.

Das Gerät des Gastgebers ist der Tisch: Es mischt, teilt aus und prüft die Regeln. Jeder Mitspieler
bekommt nur seine eigenen Karten zu sehen. Die Geräte verbinden sich direkt (WebRTC über
[PeerJS](https://peerjs.com/)). Der Gastgeber muss die Seite geöffnet lassen, solange gespielt wird.
Verliert ein Mitspieler die Verbindung, spielt der Computer für ihn weiter. Öffnet er den Link erneut
und gibt denselben Namen ein, sitzt er wieder auf seinem Platz.

## Dateien

- `index.html` – die ganze App (Spiellogik, Darstellung, Online-Teil)
- `karten/` – die 36 Kartenbilder (`c<Farbe*9+Wert>.webp`; Farbe 0 Eichel, 1 Gras, 2 Herz, 3 Schellen; Wert 0 = 6er bis 8 = Ass)
- `vendor/peerjs.min.js` – PeerJS 1.5.5 (MIT-Lizenz, siehe `vendor/PEERJS-LICENSE`)

## Lokal testen

```bash
python3 -m http.server 8080
```

Dann `http://localhost:8080` öffnen.
