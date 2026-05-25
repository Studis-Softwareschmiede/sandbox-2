# Lessons — coder (sandbox-2)

## L001 — Footer-Landmark: nicht in `<main>` schachteln (2026-05-25)
`<footer>` innerhalb eines Sektionselements (z.B. `<main>`) wird von Browsern und Screen-Readern **nicht** als `contentinfo`-Landmark exponiert. `<footer>` immer als direktes Kind von `<body>` platzieren (Geschwister zu `<main>`), damit der Landmark korrekt erkannt wird.
