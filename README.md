# ALPENRACE Edelweiß

3D-Leiterspiel im Browser, nachgebaut nach einem handgezeichneten Spielbrett.

- 2–4 Spieler (a Gelb, b Orange, c Blau, d Lila)
- Würfeln 1–6, Leitern führen hoch oder runter
- Wer zuerst Feld 100 erreicht, gewinnt

## Starten
Einfach `index.html` im Browser öffnen – keine Installation, kein Build.

## Veröffentlichen mit Vercel
Repository in Vercel importieren → Framework Preset „Other“ → Deploy. Fertig.

## Online mit Freunden
Im Startmenü „Online mit Freunden“ wählen → Raum erstellen → den 4-stelligen Code oder Einladungslink an Freunde schicken.
Läuft über Supabase Realtime (Broadcast + Presence), keine Datenbank-Tabellen nötig.
