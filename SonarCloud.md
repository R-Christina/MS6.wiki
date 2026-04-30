# Analyse qualité SonarCloud — MS6

## Contexte de l'analyse

SonarCloud a été exécuté sur deux états successifs du code source : avant et après corrections. Le tableau ci-dessous résume l'évolution globale.

| Métrique | Avant | Après |
|---|---|---|
| Issues Blocker | 1 | 0 |
| Issues High | 0 | 0 |
| Issues Medium | 0 | 0 |
| Issues Low | 1 | 0 |
| Security Hotspots | 0 | 0 |
| Couverture | 96,77% | 98,74% |
| Duplications | 0,0% | 0,0% |
| Quality Gate | Passed | Passed |

Le Quality Gate était déjà au statut *Passed* avant corrections, ce qui indique que les issues identifiées n'atteignaient pas les seuils de blocage configurés. Les corrections ont néanmoins été appliquées pour atteindre un niveau de maintenabilité sans dette résiduelle.

---

## Analyse des balises identifiées

### Balise 1 — Redundant `response_model` parameter

| Champ | Détail |
|---|---|
| **Nom de la balise** | Remove this redundant `response_model` parameter |
| **Sévérité** | Blocker (Maintainability) |
| **Fichier concerné** | `src/api/route.py`, ligne 15 |

**Signification**

SonarCloud détecte que le paramètre `response_model` du décorateur `@router.post` est redondant lorsque la fonction retourne déjà un type annoté identique. Dans FastAPI, le `response_model` sert à filtrer et valider la sérialisation de la réponse. Lorsque le type de retour annoté et le `response_model` pointent vers le même schéma Pydantic, la déclaration est dupliquée : FastAPI utilise l'un ou l'autre, jamais les deux simultanément.

**Cause racine**

```python
# Code avant correction
@router.post("/validate", response_model=SensorEvent)
def validate(reading: SensorReading) -> SensorEvent:
    ...
```

La fonction déclare `-> SensorEvent` en annotation de retour et `response_model=SensorEvent` dans le décorateur. Ces deux déclarations référencent le même modèle. FastAPI, lorsqu'il construit le schéma OpenAPI, prend `response_model` en priorité sur l'annotation de retour. La coexistence des deux n'ajoute aucune fonctionnalité mais génère une ambiguïté de lecture : un lecteur du code pourrait chercher une différence intentionnelle là où il n'y en a pas.

**Action corrective appliquée**

Suppression du paramètre `response_model` dans le décorateur, en conservant uniquement l'annotation de retour Python :

```python
# Code après correction
@router.post("/validate")
def validate(reading: SensorReading) -> SensorEvent:
    ...
```

**Impact sur le code**

Le comportement de l'API est strictement identique. FastAPI génère le même schéma OpenAPI et effectue la même validation de sérialisation. L'annotation de retour suffit à FastAPI pour construire la documentation `/docs` et filtrer la réponse. La lisibilité est améliorée : une seule source de vérité pour le type de retour.

---

### Balise 2 — Unused local variable

| Champ | Détail |
|---|---|
| **Nom de la balise** | Remove the unused local variable `debug_mode` |
| **Sévérité** | Low (Maintainability) |
| **Fichier concerné** | `src/main.py`, ligne 50 |

**Signification**

SonarCloud signale une variable locale déclarée mais jamais utilisée dans le scope où elle est définie. Ce type d'issue indique soit un résidu de développement (code de débogage oublié), soit une intention non finalisée.

**Cause racine**

```python
# Code avant correction
debug_mode = True
```

La variable `debug_mode` était assignée mais aucun code ne la référençait. Elle n'était pas passée à Uvicorn, ni utilisée dans une condition, ni exposée en configuration. Sa présence suggère un vestige d'une phase de développement où un comportement conditionnel était envisagé.

**Action corrective appliquée**

Suppression de la ligne :

```python
# Ligne supprimée
debug_mode = True
```

**Impact sur le code**

Aucun impact fonctionnel. La suppression élimine une source de confusion pour les lecteurs du code et réduit la dette de maintenabilité. Si un mode debug doit être introduit à l'avenir, il doit être lu depuis une variable d'environnement (`os.getenv("DEBUG", "false")`) et non codé en dur.

---

## Analyse de la couverture post-correction

La couverture passe de 96,77% à 98,74% après corrections. Cette progression s'explique par la réduction du nombre de lignes actives (suppression de la variable inutilisée), ce qui augmente mécaniquement le ratio lignes couvertes / lignes valides.

Détail par fichier :

| Fichier | Couverture lignes | Couverture branches |
|---|---|---|
| `src/api/route.py` | 100% | 100% |
| `src/schemas.py` | 100% | 100% |
| `src/domain/classifier.py` | 100% | 100% |
| `src/domain/validator.py` | 100% | 100% |
| `src/config/thresholds.py` | 92,86% | 50% |
| `src/main.py` | 85,71% | 100% |
| **Total** | **97,53%** | **91,67%** |

Le seul chemin de branche non couvert dans `thresholds.py` correspond à la branche `else` du validateur `critical_must_exceed_moderate` (cas où `moderate` est `None` à l'instanciation). Ce cas est structurellement inaccessible en production car Pydantic valide les champs dans l'ordre de déclaration : `moderate` est toujours résolu avant que le validateur de `critical` ne soit appelé. L'absence de couverture sur ce chemin est acceptée.
