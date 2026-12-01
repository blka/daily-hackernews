# Pages Artifact Rerun Fix Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rerun failed jobs jobu `deploy` nie duplikuje artefaktu `github-pages` i deploy przechodzi.

**Architecture:** Per-attempt nazwy artefaktów: upload-pages-artifact dostaje `name: github-pages-${{ github.run_attempt }}`, deploy-pages `artifact_name` z tą samą wartością. Rerun tworzy nowy artefakt o unikalnej nazwie, deploy widzi dokładnie jeden.

**Tech Stack:** GitHub Actions YAML (dry).

**Spec:** `docs/superpowers/specs/2026-12-01-pages-artifact-rerun-design.md`

## Global Constraints

- Baza brancha: `origin/master` (lokalny HEAD jest za masterem — wersje actions to tam v7/v6/v5).
- Zmiany wyłącznie w `.github/workflows/daily.yml` — job `deploy`.
- Konwencja commitów: conventional commits, `fix: ...`.
- Bez zmian uprawnień (`permissions` zostaje bez `actions: write`).

## Review Focus

- Zgodność dwóch nazw: `name` w upload-pages-artifact musi być identyczny z `artifact_name` w deploy-pages, inaczej deploy failuje na "No artifacts found". Test: wizualna asercja w Task 1 krok weryfikacji grep-em.
- Brak zmian w jobie `get_top_stories` i reszcie workflow.
- Dispatch workflow to akcja zewnętrzna — wymaga potwierdzenia użytkownika w sesji.

---

### Task 1: Per-attempt artifact names w jobie deploy

**Files:**
- Modify: `.github/workflows/daily.yml` (job `deploy`, sekcja upload/deploy ~linia 50-56 na origin/master)
- Test: brak testów jednostkowych dla workflow YAML — weryfikacja składowa + grep + dispatch na master

**Interfaces:**
- Consumes: nic.
- Produces: artefakt pages o nazwie `github-pages-<run_attempt>` uploadowany i konsumowany przez deploy-pages.

- [ ] **Step 1: Branch z origin/master**

```bash
git checkout -b fix/pages-artifact-rerun origin/master
```

- [ ] **Step 2: Edytuj step upload-pages-artifact**

W `.github/workflows/daily.yml`, job `deploy`, step:

```yaml
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
          name: github-pages-${{ github.run_attempt }}
```

- [ ] **Step 3: Edytuj step deploy-pages**

```yaml
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
        with:
          artifact_name: github-pages-${{ github.run_attempt }}
```

- [ ] **Step 4: Weryfikacja składni i zgodności nazw**

```bash
python -c "import yaml; yaml.safe_load(open('.github/workflows/daily.yml'))"
grep -n "github-pages-" .github/workflows/daily.yml
```

Expected: YAML parsuje się; `grep` zwraca dokładnie 2 linie z identycznym stringiem `github-pages-${{ github.run_attempt }}`; diff zawiera tylko 1 plik, 2 zmiany.

- [ ] **Step 5: Commit i push, PR na master**

```bash
git add .github/workflows/daily.yml docs/superpowers/specs/2026-12-01-pages-artifact-rerun-design.md docs/superpowers/plans/2026-12-01-pages-artifact-rerun.md
git commit -m "fix: per-attempt pages artifact names to keep deploy re-runs working"
git push -u origin fix/pages-artifact-rerun
gh pr create --base master --title "fix: per-attempt pages artifact names" --body "..."
```

- [ ] **Step 6: Weryfikacja CI na PR** — CI (testy + workflow lint jeśli jest) przechodzi.

- [ ] **Step 7: Po merge — dispatch `daily.yml` na master** (WYMAGA potwierdzenia użytkownika w sesji; commit i PR — standardowe, dispatch to call zewnętrzny). Oczekiwane: deploy success, `digests/2026-11-30.html` HTTP 200, manifest.json zawiera date `2026-11-30`.
