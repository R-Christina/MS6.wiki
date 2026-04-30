# MS6 — Microservice de validation de mesures capteurs

## Rôle et positionnement

MS6 occupe la position de **validateur** dans la chaîne de traitement IoT d'UrbanHub :

```
Collecte IoT → [MS6 : validation] → Traitement d'événements
```

Son rôle est de recevoir une mesure brute issue d'un capteur, de la classifier par rapport à des seuils configurables, d'horodater le résultat et de retourner un événement structuré et catégorisé. MS6 ne stocke aucun état : Chaque appel n’a aucun effet sur le reste du système, ce qui en fait un composant stateless sans dépendance à une base de données, déployable de façon autonome dans tout environnement conteneurisé.

---

## Conformité aux exigences

### EX-ENV-02 — Seuil de pollution configurable

Le fichier `src/config/thresholds.py` constitue le **point de configuration unique** du service. Il expose un registre `SENSOR_THRESHOLDS` de type `dict[str, SensorThreshold]`, où chaque entrée définit un seuil modéré, un seuil critique et l'unité de mesure associée. Le modèle `SensorThreshold` est un objet Pydantic immutable (`frozen=True`) avec un validateur de cohérence qui garantit à l'instanciation que le seuil critique est strictement supérieur au seuil modéré. Modifier un seuil ou ajouter un capteur ne nécessite d'intervenir qu'à un seul endroit, sans toucher au code métier.

### EX-ENV-03 — Gestion des événements classifiés

Chaque mesure reçue est classifiée en trois niveaux : `normal`, `moderate` ou `critical`. La classification est produite par `src/domain/classifier.py` à partir des seuils du registre. Le résultat est encapsulé dans un objet `SensorEvent` typé, qui inclut le niveau de classification, l'unité, le seuil critique de référence et un indicateur de validité booléen (`valid`). Les niveaux `normal` et `moderate` sont considérés valides ; le niveau `critical` et le niveau `unknown` (capteur non répertorié) sont considérés invalides.

### EX-INC-02 — Horodatage et catégorisation systématique des incidents

Chaque `SensorEvent` retourné contient un champ `timestamp` de type `datetime` généré systématiquement en UTC via `datetime.now(timezone.utc)`. Ce comportement est garanti par la fonction `_current_utc_timestamp()` appelée dans tous les chemins de construction de l'événement, y compris pour les capteurs non répertoriés dans le registre. L'horodatage ne peut pas être absent d'une réponse du service.

---

## Technologies utilisées

| Composant | Technologie | Version |
|---|---|---|
| Langage | Python | 3.11 |
| Framework API | FastAPI | ≥ 0.115.0 |
| Serveur ASGI | Uvicorn | 0.30.6 |
| Validation des données | Pydantic | 2.9.2 |
| Client HTTP (tests) | httpx | 0.27.2 |
| Tests | Pytest | 8.3.3 |
| Couverture | pytest-cov | 5.0.0 |
| Lint statique | Flake8 | 7.1.1 |
| CI/CD | GitHub Actions | — |
| Conteneurisation | Docker | — |

---

## Structure du projet

```
MS6
├── .github/
│   └── workflows/
│       └── ms6.yml              # Pipeline CI (tests, build, etc.)
├── MS/
│   ├── src/
│   │   ├── main.py              # Point d'entrée FastAPI, montage du router
│   │   ├── schemas.py           # Modèles Pydantic (SensorReading, SensorEvent)
│   │   ├── api/
│   │   │   └── route.py         # Endpoint POST /validate
│   │   ├── config/
│   │   │   └── thresholds.py    # Registre SENSOR_THRESHOLDS
│   │   └── domain/
│   │       ├── classifier.py    # Classification normal/moderate/critical
│   │       └── validator.py     # Orchestrateur
│   ├── tests/
│   │   └── test_validator.py    # 16 tests unitaires
│   ├── dockerfile
│   ├── docker-compose.yml
│   └── requirements.txt

```

---

## Prérequis et lancement local

### Prérequis système

```bash
git --version    # >= 2.40
docker --version # >= 24.0
python --version # 3.11.x
```

### Lancement via Docker (recommandé)

```bash
git clone <url-du-depot>
cd MS

docker build -t ms6-validator:latest -f dockerfile .
docker run -p 8006:8000 ms6-validator:latest
```

Le service écoute sur `http://localhost:8006`. La documentation Swagger est disponible sur `http://localhost:8006/docs`.

### Lancement via Docker Compose

```bash
docker compose up ms6-validator
```

Pour exécuter les tests dans le conteneur :

```bash
docker compose run ms6-validator-test
```

### Lancement en mode développement sans Docker

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

PYTHONPATH=src uvicorn src.main:app --reload --port 8006
```

### Vérification

```bash
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor": "co2", "value": 950.0}'
```

Réponse attendue :

```json
{
  "sensor": "co2",
  "value": 950.0,
  "level": "moderate",
  "valid": true,
  "timestamp": "2025-01-01T12:00:00+00:00",
  "unit": "ppm",
  "threshold": 1000.0
}
```
