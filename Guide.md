# Guide de prise en main — MS6

> Ce guide permet à un développeur rejoignant le projet de disposer d'un environnement fonctionnel et de comprendre l'architecture du service sans assistance externe.

---

## Prérequis

```bash
git --version    # >= 2.40
docker --version # >= 24.0
python --version # 3.11.x
```

---

## 1. Cloner le dépôt et se positionner sur la bonne branche

```bash
git clone <url-du-depot>
cd MS
git checkout develop
```

---

## 2. Installer les dépendances

```bash
python -m venv venv
source venv/bin/activate          # Windows : venv\Scripts\activate
pip install -r requirements.txt
```

---

## 3. Lancer le microservice en local

### Via Docker Compose (recommandé)

```bash
docker compose build
docker compose up ms6-validator
```

Résultat attendu dans le terminal :

```
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

Le service est disponible sur `http://localhost:8006`.

### Via Docker seul

```bash
docker build -t ms6-validator:latest -f dockerfile .
docker run -p 8006:8000 ms6-validator:latest
```

### En mode développement (sans Docker)

```bash
PYTHONPATH=src uvicorn src.main:app --reload --port 8006
```

URL de test : `http://localhost:8006`  
Documentation Swagger interactive : `http://localhost:8006/docs`

---

## 4. Vérification du service

Contrôle de santé :

```bash
curl http://localhost:8006/health
```

Test fonctionnel — mesure CO2 en zone modérée :

**Via Swagger :**

1. Accéder à `http://localhost:8006/docs`
2. Ouvrir l'endpoint `POST /validate`
3. Cliquer sur **"Try it out"**
4. Saisir le body suivant :

```json
{
  "sensor": "co2",
  "value": 950.0
}
```

**Via curl :**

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

Test avec capteur inconnu :

```bash
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor": "ozone", "value": 80.0}'
```

Réponse attendue :

```json
{
  "sensor": "ozone",
  "value": null,
  "level": "unknown",
  "valid": false,
  "timestamp": "2025-01-01T12:00:00+00:00"
}
```

---

## 5. Exécution des tests

### Dans le conteneur Docker

```bash
docker compose run ms6-validator-test
```

### En local

```bash
PYTHONPATH=src pytest tests/ -v --cov=src --cov-report=term
```

Résultats attendus : **16 tests passants, couverture ≥ 97%**.

---

## 6. GitHub Secrets — Configuration requise

Le pipeline CI/CD requiert deux secrets à configurer dans **Settings → Secrets and variables → Actions** du dépôt GitHub.

| Secret | Rôle |
|---|---|
| `SONAR_TOKEN` | Authentifie le runner GitHub Actions auprès de SonarCloud pour transmettre les rapports de couverture et déclencher l'analyse qualité. Sans ce token, le job `quality` échoue à l'étape SonarCloud. |
| `SNYK_TOKEN` | Authentifie le runner GitHub Actions auprès de Snyk pour analyser les vulnérabilités CVE dans les dépendances directes et transitives. Sans ce token, le job `quality` échoue à l'étape Snyk. |

> Les valeurs de ces tokens ne doivent jamais apparaître en clair dans le code, les logs ou les fichiers de configuration. Elles sont injectées exclusivement via le mécanisme de secrets GitHub Actions.

---

## 7. Ajouter un nouveau capteur

Le seul fichier à modifier est `src/config/thresholds.py`. Aucune modification du code métier n'est nécessaire.

**Étape 1 — Ajouter l'entrée dans le registre**

```python
SENSOR_THRESHOLDS: dict[str, SensorThreshold] = {
    "co2":         SensorThreshold(moderate=800.0,  critical=1000.0, unit="ppm"),
    "temperature": SensorThreshold(moderate=35.0,   critical=40.0,   unit="°C"),
    "noise":       SensorThreshold(moderate=70.0,   critical=85.0,   unit="dB"),
    "pm25":        SensorThreshold(moderate=25.0,   critical=50.0,   unit="µg/m³"),
    "humidity":    SensorThreshold(moderate=70.0,   critical=90.0,   unit="%"),
    # Nouveau capteur :
    "ozone":       SensorThreshold(moderate=100.0,  critical=180.0,  unit="µg/m³"),
}
```

**Étape 2 — Vérifier la cohérence**

Le validateur Pydantic `critical_must_exceed_moderate` s'exécute à l'instanciation. Si `critical <= moderate`, une `ValueError` est levée au démarrage du service, avant toute requête.

**Étape 3 — Ajouter les tests correspondants**

Dans `tests/test_validator.py` :

```python
def test_normal_ozone_below_moderate_threshold():
    result = validate_sensor_reading("ozone", 50.0)
    assert result.level == "normal"
    assert result.valid is True
    assert result.unit == "µg/m³"

def test_critical_ozone_above_critical_threshold():
    result = validate_sensor_reading("ozone", 200.0)
    assert result.level == "critical"
    assert result.valid is False
```

**Étape 4 — Rebuilder l'image Docker**

```bash
docker build -t ms6-validator:latest -f dockerfile .
docker compose up ms6-validator
```