# sandbox-2

Eine statische Website (HTML + CSS), ausgeliefert über nginx im Docker-Image.

## Stack
- **Sprache:** HTML, CSS (kein Build-Schritt, keine Framework-Abhängigkeit)
- **Auslieferung:** Docker (`nginx:alpine`), Image → `ghcr.io/studis-softwareschmiede/sandbox-2`
- **Smoke-Test:** Seite lädt über HTTP (`200`)

## Arbeitsweise (Softwareschmiede)
- Board: GitHub Project #3 (Status: To Do / In Progress / Blocked / In Review / Done)
- Merge-Policy: PR (jede Änderung über Pull Request, `reviewer`-Gate)
- Solo-Betrieb: kein Pflicht-Human-Approval — `flow` mergt selbst nach Review + Test.

## Konventionen
- Semantisches HTML5, valide Markup-Struktur.
- CSS getrennt von Markup (eigene `.css`-Dateien, kein Inline-Style soweit möglich).
- Statische Assets liegen relativ zum Repo-Root (werden 1:1 nach nginx kopiert).
