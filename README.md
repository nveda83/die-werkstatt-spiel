# Easy Build (früher „Die Werkstatt“)

Bauspiel im Browser: sägen, bauen, Kabel verlegen und verkaufen.

**Spielen (neueste Version):** https://nveda83.github.io/die-werkstatt-spiel/

**Alle Versionen:** im Startbildschirm über „🔀 Version wechseln“ (die Dateien liegen unter `v/x.y.z/`, die Python-Versionen unter `python/`)

- Läuft am PC, Tablet und Handy, ohne Anmeldung.
- Mitspielen: Welt im Startbildschirm über ⚙ für Mitspieler öffnen, Code weitergeben. Die anderen geben den Code unter „Bei jemandem mitspielen“ ein. Die Verbindung geht direkt von Browser zu Browser (WebRTC über PeerJS).
- Sprachchat im Spielmenü (Taste M oder „☰ Menü“).

Dieses Repo enthält nur das fertige Spiel. Entwickelt wird es in einem eigenen, privaten Repo; `index.html` wird von dort hierher kopiert.

`peerjs.min.js` ist PeerJS 1.5.4 (MIT-Lizenz, siehe `PEERJS-LICENSE`).
