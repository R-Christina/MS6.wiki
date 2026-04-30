# Analyse cybersécurité Snyk — MS6

## Contexte

Snyk analyse les vulnérabilités connues (CVE) dans les dépendances déclarées et leurs dépendances transitives. L'analyse porte sur `requirements.txt` et couvre la totalité du graphe de dépendances résolu au moment de l'exécution du pipeline.

---

## Analyse comparative avant / après corrections

### État avant correction

```
Tested 25 dependencies for known issues, found 3 issues, 3 vulnerable paths.
```

Trois vulnérabilités identifiées, toutes situées dans `starlette@0.38.6`, dépendance transitive introduite par `fastapi==0.115.0`.

### État après correction

```
Tested 27 dependencies for known issues, no vulnerable paths found.
```

Zéro vulnérabilité. Le passage de `fastapi==0.115.0` à `fastapi>=0.115.0` a permis à pip de résoudre une version de FastAPI embarquant `starlette@0.49.1`, qui corrige les trois CVE.

---

## Tableau récapitulatif des vulnérabilités CVE

| CVE / Référence Snyk | Sévérité | Dépendance directe concernée | Dépendance transitive vulnérable | Statut |
|---|---|---|---|---|
| SNYK-PYTHON-STARLETTE-13733964 | **High** | `fastapi==0.115.0` | `starlette@0.38.6` | Corrigé |
| SNYK-PYTHON-STARLETTE-8186175 | **High** | `fastapi==0.115.0` | `starlette@0.38.6` | Corrigé |
| SNYK-PYTHON-STARLETTE-10874054 | Medium | `fastapi==0.115.0` | `starlette@0.38.6` | Corrigé |

---

## Analyse détaillée des vulnérabilités

### SNYK-PYTHON-STARLETTE-13733964 — ReDoS (High)

**Type :** Regular Expression Denial of Service

**Mécanisme :** Une expression régulière utilisée par Starlette pour le parsing des routes ou des headers HTTP ne bornait pas sa complexité d'évaluation. Une requête contenant une chaîne spécifiquement construite pouvait provoquer une évaluation exponentielle, monopolisant le thread de traitement et rendant le service indisponible pour les requêtes légitimes.

**Contexte d'exploitabilité :** L'attaque est déclenchable sans authentification depuis n'importe quel client HTTP ayant accès à l'endpoint `/validate`. Dans un contexte IoT exposé sur un réseau non isolé, ce vecteur est concret.

**Correction :** `starlette@0.38.6` → `starlette@0.49.1` via la montée de version de FastAPI.

---

### SNYK-PYTHON-STARLETTE-8186175 — Resource Allocation sans limite (High)

**Type :** Allocation of Resources Without Limits or Throttling

**Mécanisme :** Starlette ne limitait pas la taille ou le nombre d'en-têtes HTTP acceptés dans certaines configurations. Un attaquant pouvait envoyer des requêtes avec des headers volumineux ou en grand nombre, provoquant une consommation mémoire excessive et potentiellement un déni de service.

**Contexte d'exploitabilité :** Exploitable sans authentification sur tout endpoint exposé. Le service MS6, dont l'endpoint `/validate` est accessible sans token, est directement concerné.

**Correction :** identique — résolution via `starlette@0.49.1`.

---

### SNYK-PYTHON-STARLETTE-10874054 — Resource Allocation sans limite (Medium)

**Type :** Allocation of Resources Without Limits or Throttling

**Mécanisme :** Variante de la vulnérabilité précédente, portant sur une autre surface de gestion des ressources dans Starlette. Sévérité Medium en raison d'une exploitabilité plus conditionnelle.

**Correction :** identique — résolution via `starlette@0.49.1`.

---

## Justification technique de la correction

La correction choisie — remplacer `fastapi==0.115.0` par `fastapi>=0.115.0` dans `requirements.txt` — est la stratégie minimalement invasive. Elle permet à pip de résoudre la version de FastAPI la plus récente compatible avec les autres contraintes du fichier, embarquant une version de Starlette sans les CVE identifiées.

L'alternative aurait été d'épingler explicitement `starlette>=0.49.1` comme dépendance directe dans `requirements.txt`. Cette approche, bien que fonctionnelle, introduit une gestion manuelle d'une dépendance transitive qui devrait rester sous la responsabilité de FastAPI. Elle augmente le risque de conflit lors de futures montées de version de FastAPI.

Le choix de `>=0.115.0` plutôt qu'une version exacte est délibéré : il permet aux environnements CI de bénéficier automatiquement des correctifs de sécurité de FastAPI sans modification manuelle du fichier. La contrepartie est une légère non-déterminisme entre les environnements ; ce risque est acceptable pour un service sans dépendance à des fonctionnalités de version précise.

---

## Vulnérabilités non corrigées

Aucune vulnérabilité n'est laissée ouverte après correction. Le rapport post-correction confirme zéro chemin vulnérable sur 27 dépendances analysées.

---

## Impact global — Statut de mise en production

Du point de vue de la sécurité des dépendances, **MS6 est prêt pour une mise en production**. Les conditions suivantes sont réunies :

- Zéro CVE High ou Critical sur les 27 dépendances analysées
- Aucune dépendance épinglée sur une version connue comme vulnérable
- Secrets gérés exclusivement via les secrets GitHub Actions (aucun credential en dur dans le code source)
- Image Docker basée sur `python:3.11-slim`, surface d'attaque réduite au strict nécessaire

Les réserves suivantes subsistent hors périmètre Snyk : l'endpoint `/validate` est actuellement accessible sans authentification. L'intégration dans l'API Gateway d'UrbanHub avec vérification de token JWT est un prérequis avant exposition sur un réseau non maîtrisé.
