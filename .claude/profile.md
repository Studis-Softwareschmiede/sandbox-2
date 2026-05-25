# Projekt-Profil (sandbox-2) — Stack: html
language: html
domains: [css]
build: "true"          # statisch, kein Build
test: "true"           # Smoke = Seite lädt
lint: "true"
smoke: "curl -fsS -o /dev/null -w '%{http_code}' http://localhost:8080/"
merge_policy: pr
board: 3
deploy: docker
image: ghcr.io/studis-softwareschmiede/sandbox-2
registry: ghcr
