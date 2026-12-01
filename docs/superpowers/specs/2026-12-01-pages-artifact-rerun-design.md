# Pages artifact rerun fix — design (2026-12-01)

## Intent

Rerun failed jobs na jobie `deploy` w `.github/workflows/daily.yml` musi działać.
30/11/2026 run #588 pokazał dwa błędy po kolei:

1. Attempt 1: `deploy-pages@v5` dostał 0 artefaktów po udanym uploadzie
   (transient GitHub API race) — rerun jest jedynym remediation.
2. Attempt 2 (rerun): upload utworzył drugi artefakt `github-pages`, stary
   z attemptu 1 nie został sprzątnięty → `deploy-pages` failuje na
   `Multiple artifacts named "github-pages" (count 2)` trwale.

## Goal

Rerun failed jobs deploy-jobu samoczynnie się nie duplikuje.

## Non-goals

- Naprawa transient race'u z attemptu 1 (GitHub-side, nie kontrolujemy).
- Sprzątanie starych artefaktów przez API (opcja B — odrzucona: wymaga
  `actions: write` i dodatkowego ruchu dla tego samego efektu).
- Manualne usuwanie artefaktów przy rerunie (opcja C — toil).

## Approach (wybrany: A)

Nazwy artefaktów per-attempt w jobie `deploy`:

- `actions/upload-pages-artifact@v5`: dodać `name: github-pages-${{ github.run_attempt }}`
- `actions/deploy-pages@v5`: dodać `artifact_name: github-pages-${{ github.run_attempt }}`

Rerun uploaduje artefakt o innej nazwie (attempt 1 ≠ attempt 2), deploy
szuka tylko nazwy własnego attemptu — duplikat niemożliwy bez dodatkowych
uprawnień i calli API. Artefakty starych attemptów wygasają po retention
(1 dzień dla pages-artifact). Jedyny trade-off: sufix w nazwie artefaktu
w UI Actions.

## Weryfikacja

- Lint workflow (yamllint lub `actionlint` jeśli dostępny).
- Dispatch `daily.yml` na master: deploy przechodzi, site obejmuje
  brakujący digest 30/11 (issue #649), manifest rośnie o 2026-11-30.
