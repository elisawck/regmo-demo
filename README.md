# RegMo Cockpit – Demonstrator Registermodernisierung

Installierbare PWA mit fiktiven Daten: Registerlandschaft (Anlage zu § 1 IDNrG), Identitätsdatenabruf (IDA),
Datenschutzcockpit mit simulierter BundID-Anmeldung und NOOTS-Ablauf. Keine Anbindung an echte Systeme.

## Auf GitHub Pages veröffentlichen
1. Neues Repository anlegen (z. B. `regmo-demo`) und alle Dateien dieses Ordners hochladen.
2. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ca. einer Minute unter `https://<konto>.github.io/regmo-demo/` öffnen.
4. Am Handy: Android/Chrome „App installieren“, iPhone/Safari Teilen → „Zum Home-Bildschirm“.

Nach dem ersten Aufruf läuft die App offline (Service Worker `sw.js`).
Bei Änderungen in `sw.js` die Konstante `CACHE` hochzählen, damit Geräte die neue Version laden.
