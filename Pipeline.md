# Pipeline CI/CD — MS6 DevSecOps

## Déclencheurs

Le bloc `on:` définit les conditions d'exécution du workflow. Ce n'est pas un job — c'est la configuration d'entrée qui détermine quand GitHub Actions lance le pipeline.

```yaml
on:
  push:
    branches: ["main", "develop"]
    paths:
      - "MS/**"
  pull_request:
    branches: ["main", "develop"]
    paths:
      - "MS/**"
```

Deux événements déclenchent le pipeline :

- **`push`** sur `main` ou `develop` — déclenche la chaîne complète : `test` → `quality` → `build` → `deploy-staging`
- **`pull_request`** vers `main` ou `develop` uniquement — déclenche `test` → `quality` → `build`, mais **pas** `deploy-staging`

Le filtre `paths: MS/**` est essentiel dans un monorepo UrbanHub contenant plusieurs microservices. Sans ce filtre, un commit sur les autres services déclencherait inutilement le pipeline MS6. Avec ce filtre, le workflow ne s'exécute que si au moins un fichier sous `MS/` est modifié dans le commit ou la PR.

Le job `deploy-staging` porte en plus une guard clause explicite :

```yaml
if: github.event_name == 'push' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')
```

Cette condition est nécessaire car GitHub Actions évalue les filtres `on.push` et `on.pull_request` de façon indépendante. Sans elle, le job `deploy-staging` s'exécuterait aussi sur les événements `pull_request`, ce qui déploierait en staging du code non encore mergé.

---

## Vue d'ensemble

```
push MS/**        pull_request → main
(main ou develop)                     MS/**
        │                                      │
        ▼                                      ▼
┌───────────────────┐            ┌───────────────────┐
│  JOB 1 : test     │            │  JOB 1 : test     │
│  Pytest + cov     │            │  Pytest + cov     │
└────────┬──────────┘            └────────┬──────────┘
         │ needs: test                    │ needs: test
         ▼                                ▼
┌───────────────────┐            ┌───────────────────┐
│  JOB 2 : quality  │            │  JOB 2 : quality  │
│  Flake8+Snyk+Sonar│            │  Flake8+Snyk+Sonar│
└────────┬──────────┘            └────────┬──────────┘
         │ needs: quality                 │ needs: quality
         ▼                                ▼
┌───────────────────┐            ┌───────────────────┐
│  JOB 3 : build    │            │  JOB 3 : build    │
│  docker → ghcr.io │            │  docker → ghcr.io │
└────────┬──────────┘            └───────────────────┘
         │ needs: build                  (s'arrête ici)
         │ if: push sur main/develop
         ▼
┌───────────────────┐
│  JOB 4 : deploy   │
│  compose up +     │
│  healthcheck +    │
│  smoke test       │
└───────────────────┘
```

La relation `needs` entre les jobs garantit l'ordre séquentiel et bloque la chaîne dès qu'un job échoue : une image Docker n'est jamais construite si les tests échouent, et un déploiement n'a jamais lieu si le build échoue.

---

## JOB 1 — Test (Pytest + couverture)

**Déclencheur :** tous les événements `push` et `pull_request` filtrés par `paths`.

**Objectif :** valider le comportement fonctionnel du code et mesurer la couverture de tests.

```yaml
- name: Run tests with coverage
  env:
    PYTHONPATH: src
  run: |
    pytest tests/ -v \
      --cov=src \
      --cov-report=xml:reports/coverage.xml \
      --cov-report=term \
      --junitxml=reports/rapport_tests.xml
```

`PYTHONPATH=src` est requis pour que les imports relatifs fonctionnent sans installation du package. Deux rapports sont produits :

- `coverage.xml` — transmis au job `quality` via `upload-artifact` / `download-artifact` pour être consommé par SonarCloud
- `rapport_tests.xml` — format JUnit, lisible dans l'onglet Tests de GitHub Actions

Le code de sortie `5` de pytest (aucun test collecté) est intercepté pour ne pas bloquer le pipeline dans les configurations temporairement vides.

Le step suivant corrige le chemin absolu dans `coverage.xml` :

```bash
sed -i "s|<source>src</source>|<source>/github/workspace/MS/src</source>|" reports/coverage.xml
```

Sans cette correction, SonarCloud résout les chemins en relatif depuis la racine du runner et affiche une couverture de 0%, rendant l'analyse de couverture inopérante.

**Résultats actuels :** 16 tests, 0 échec, couverture globale **97%**.

---

## JOB 2 — Quality (Flake8 + Snyk + SonarCloud)

**Déclencheur :** exécuté après `test` via `needs: test`.

**Objectif :** analyser la qualité statique du code, les vulnérabilités des dépendances et produire le rapport de qualité globale.

Ce job télécharge d'abord les rapports produits par le job `test` :

```yaml
- name: Download test reports
  uses: actions/download-artifact@v4
  with:
    name: test-reports
    path: MS/reports/
```

Ce transfert inter-jobs via les artefacts GitHub Actions est nécessaire car chaque job s'exécute dans un runner vierge et indépendant. Sans ce step, le `coverage.xml` produit en job 1 serait inaccessible à SonarCloud en job 2.

### Flake8

```bash
flake8 src --statistics | tee reports/flake8.txt || true
```

Mode audit non bloquant. Les violations PEP8 sont tracées dans `flake8.txt` sans faire échouer le pipeline.

### Snyk

```bash
snyk auth $SNYK_TOKEN
snyk test --file=requirements.txt > reports/snyk.txt || true
```

Analyse des 27 dépendances directes et transitives. Mode audit non bloquant. Secret requis : `SNYK_TOKEN` dans *Settings → Secrets and variables → Actions*.

### SonarCloud

```yaml
uses: SonarSource/sonarcloud-github-action@v3
with:
  projectBaseDir: MS
env:
  SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Consomme le `coverage.xml` téléchargé en début de job. Le `fetch-depth: 0` du checkout est requis pour que SonarCloud accède à l'historique Git complet et calcule les métriques de nouveaux issues par rapport à la baseline. Secret requis : `SONAR_TOKEN`.

---

## JOB 3 — Build (compilation et push image Docker)

**Déclencheur :** exécuté après `quality` via `needs: quality`. S'exécute sur `push` et `pull_request`.

**Objectif :** construire l'image Docker du service et la pousser vers GitHub Container Registry (`ghcr.io`).

La permission `packages: write` est déclarée au niveau du job pour respecter le principe de moindre privilège — elle n'est pas accordée aux jobs `test` et `quality` qui n'en ont pas besoin.

### Génération des tags

```yaml
tags: |
  type=ref,event=branch
  type=sha,prefix=sha-
```

Deux tags sont générés automatiquement :

- `ghcr.io/<org>/ms6-validator:main` — tag de branche, écrasé à chaque push
- `ghcr.io/<org>/ms6-validator:sha-<commit>` — tag immuable lié au commit exact, essentiel pour la traçabilité et les rollbacks

### Build et push

```yaml
uses: docker/build-push-action@v5
with:
  context: ./MS
  file: ./MS/dockerfile
  push: true
  tags: ${{ steps.meta.outputs.tags }}
```

---

## JOB 4 — Deploy-staging (déploiement Docker Compose)

**Déclencheur :** exécuté après `build` via `needs: build`, uniquement sur `push` vers `main` ou `develop`. Exclu des `pull_request`.

**Objectif :** déployer l'image fraîchement construite sur l'environnement de staging, vérifier la disponibilité du service et valider le comportement fonctionnel minimal.

### Pull et déploiement

```bash
docker pull ghcr.io/${{ github.repository }}/ms6-validator:${{ github.ref_name }}
docker compose up -d ms6-validator
```

Le pull explicite avant `compose up` garantit que Docker Compose utilise l'image du registry et non un cache local potentiellement obsolète.

### Healthcheck itératif

```bash
for i in $(seq 1 10); do
  if curl -sf http://localhost:8006/health; then
    exit 0
  fi
  sleep 5
done
exit 1
```

La boucle interroge `/health` toutes les 5 secondes pendant 50 secondes maximum. Ce délai couvre le `start_period` de 10 secondes défini dans le `docker-compose.yml`. Si le service ne répond pas dans ce délai, le job échoue et le déploiement est considéré comme invalide.

### Smoke test fonctionnel

```bash
curl -sf -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor": "co2", "value": 950.0}' | \
  python3 -c "import sys, json; r = json.load(sys.stdin); assert r['level'] == 'moderate', ..."
```

Le smoke test valide que l'endpoint `/validate` répond correctement sur un cas concret (CO2 à 950 ppm → niveau `moderate`). Il ne remplace pas les tests unitaires mais garantit que le service déployé est fonctionnellement opérationnel, pas seulement en cours d'exécution.