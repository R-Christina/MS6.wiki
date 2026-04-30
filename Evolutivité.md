# Évolutivité et intégration UrbanHub — MS6

## Ajout d'un nouveau capteur

MS6 est conçu pour que l'ajout d'un capteur ne nécessite aucune modification du code métier. Le seul fichier à éditer est `src/config/thresholds.py`.

### Procédure

**Étape 1 — Ajouter l'entrée dans le registre**

Ouvrir `src/config/thresholds.py` et ajouter une entrée dans `SENSOR_THRESHOLDS` :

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

Le validateur Pydantic `critical_must_exceed_moderate` est appelé à l'instanciation. Si `critical <= moderate`, une `ValueError` est levée au démarrage du service, avant toute requête. Il est impossible de déployer une configuration incohérente.

**Étape 3 — Ajouter les tests correspondants**

Dans `tests/test_validator.py`, ajouter les cas couvrant les trois niveaux et les métadonnées retournées :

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

Aucune autre modification n'est requise. Le classifier, le validator et la route HTTP fonctionnent de façon générique sur le registre.

---

## Gestion des seuils

Le registre `SENSOR_THRESHOLDS` dans `src/config/thresholds.py` est le **seul point de modification** pour tout changement de seuil. Le modèle `SensorThreshold` est immutable (`frozen=True`) : les seuils ne peuvent pas être modifiés à l'exécution, ce qui garantit la cohérence entre les instances si le service est répliqué.

Pour modifier le seuil critique du CO2 de 1000 à 1200 ppm :

```python
# Avant
"co2": SensorThreshold(moderate=800.0, critical=1000.0, unit="ppm"),

# Après
"co2": SensorThreshold(moderate=800.0, critical=1200.0, unit="ppm"),
```

Le changement est propagé automatiquement dans `classifier.py`, `validator.py` et la réponse de l'API sans aucune autre modification.

---

## Intégration Docker Compose

### Analyse du `docker-compose.yml`

```yaml
services:
  ms6-validator:
    image: ms6-validator:latest
    build:
      context: .
      dockerfile: dockerfile
    ports:
      - "8006:8000"
    environment:
      - PYTHONPATH=/app/src
    command: uvicorn src.main:app --host 0.0.0.0 --port 8000
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  ms6-validator-test:
    image: ms6-validator:latest
    build:
      context: .
      dockerfile: dockerfile
    environment:
      - PYTHONPATH=/app/src
    command: pytest tests/ -v --tb=short
```

Le port `8006` est la convention de numérotation UrbanHub pour MS6 (port externe). Le port interne `8000` est le port d'écoute d'Uvicorn dans le conteneur. Le healthcheck interroge `/health` toutes les 30 secondes avec 3 tentatives avant de marquer le service comme `unhealthy`, ce qui permet aux orchestrateurs de redémarrer le conteneur automatiquement. Le service `ms6-validator-test` partage la même image mais surcharge la commande par `pytest`, évitant de maintenir deux Dockerfiles distincts.

### Intégration dans le réseau UrbanHub multi-services

Pour connecter MS6 aux autres microservices UrbanHub dans un Compose multi-services :

```yaml
services:
  ms6-validator:
    image: ms6-validator:latest
    ports:
      - "8006:8000"
    networks:
      - urbanhub-network
    environment:
      - PYTHONPATH=/app/src
    command: uvicorn src.main:app --host 0.0.0.0 --port 8000
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

networks:
  urbanhub-network:
    driver: bridge
```

Les autres services du réseau `urbanhub-network` appellent MS6 via `http://ms6-validator:8000/validate` sans passer par le port exposé sur l'hôte. La résolution DNS est gérée par Docker.

---

## Lien avec BC04 — Déploiement Kubernetes

### Qu'est-ce que Kubernetes et pourquoi UrbanHub en a besoin

Docker Compose est adapté à un environnement de développement local ou de staging simple : il orchestre plusieurs conteneurs sur **une seule machine**. Dans un contexte de production comme UrbanHub, cette approche atteint rapidement ses limites. Si la machine tombe, tous les services tombent avec elle. Si la charge augmente, il n'existe pas de mécanisme natif pour distribuer le trafic sur plusieurs instances.

Kubernetes (K8s) est un orchestrateur de conteneurs conçu pour répondre à ces problèmes. Il gère un **cluster** de machines (appelées nœuds) et se charge automatiquement de :

- **distribuer les conteneurs** sur les nœuds disponibles selon les ressources déclarées
- **redémarrer automatiquement** un conteneur qui tombe (self-healing)
- **scaler horizontalement** le nombre d'instances d'un service selon la charge (HPA — Horizontal Pod Autoscaler)
- **déployer sans coupure de service** via des rolling updates : les nouvelles instances remplacent progressivement les anciennes
- **router le trafic** vers les instances saines via ses mécanismes de Service et d'Ingress

Pour UrbanHub, qui agrège des données IoT en temps réel depuis plusieurs microservices, Kubernetes est le socle qui garantit la disponibilité continue du système même en cas de panne partielle ou de pic de charge.

### Rôle de MS6 dans le cluster

MS6 est un service **stateless** : chaque requête est indépendante, aucun état n'est conservé entre les appels. Cette propriété le rend naturellement adapté au scaling horizontal dans Kubernetes — on peut démarrer 5 instances de MS6 sans aucune coordination entre elles, et Kubernetes répartit le trafic de façon transparente.

Dans le cluster UrbanHub, MS6 est positionné entre la couche de collecte IoT et les services de traitement d'événements. Les requêtes de validation arrivent via l'Ingress de l'API Gateway, traversent un Service Kubernetes qui fait office de load balancer interne, et atterrissent sur l'un des Pods MS6 disponibles.

```
Capteurs IoT
     │
     ▼
[ Ingress / API Gateway ]
     │
     ▼
[ Service K8s : ms6-validator ] ← load balancing
     │           │
     ▼           ▼
[ Pod MS6 ]  [ Pod MS6 ]   ← 2 réplicas minimum
     │
     ▼
[ Services de traitement d'événements UrbanHub ]
```

### Manifest Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms6-validator
  namespace: urbanhub
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ms6-validator
  template:
    metadata:
      labels:
        app: ms6-validator
    spec:
      containers:
        - name: ms6-validator
          image: ghcr.io/<organisation>/ms6-validator:main
          ports:
            - containerPort: 8000
          env:
            - name: PYTHONPATH
              value: /app/src
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
```

**Deux sondes distinctes sont déclarées :**

- `livenessProbe` : Kubernetes redémarre le Pod si `/health` ne répond plus. Elle détecte les situations de blocage (deadlock, mémoire épuisée).
- `readinessProbe` : Kubernetes retire le Pod du load balancer si `/health` échoue pendant un rolling update. Cela garantit qu'aucune requête n'est routée vers un Pod en cours de démarrage ou de dégradation.

Les `resources.requests` garantissent que le scheduler Kubernetes réserve suffisamment de capacité sur le nœud avant de placer le Pod. Les `resources.limits` protègent les autres microservices du cluster contre une consommation excessive de MS6.

### Manifest Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ms6-validator
  namespace: urbanhub
spec:
  selector:
    app: ms6-validator
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
  type: ClusterIP
```

Le type `ClusterIP` expose MS6 uniquement à l'intérieur du cluster. Les autres microservices UrbanHub l'appellent via `http://ms6-validator.urbanhub.svc.cluster.local:8000/validate`. L'accès depuis l'extérieur du cluster passe exclusivement par l'Ingress de l'API Gateway, qui applique les règles d'authentification et de routage.

### Intégration dans le pipeline CI/CD (BC04)

Le job `deploy-staging` du pipeline utilise Docker Compose pour l'environnement de staging. En production, ce job serait remplacé ou complété par une étape de déploiement Kubernetes :

```yaml
- name: Deploy to Kubernetes
  run: |
    kubectl set image deployment/ms6-validator \
      ms6-validator=ghcr.io/${{ github.repository }}/ms6-validator:sha-${{ github.sha }} \
      -n urbanhub
    kubectl rollout status deployment/ms6-validator -n urbanhub
```

`kubectl rollout status` bloque le pipeline jusqu'à ce que le rolling update soit terminé et que tous les Pods soient en état `Ready`. Si le déploiement échoue (Pod en `CrashLoopBackOff`, readinessProbe en échec), la commande retourne un code d'erreur non nul et le pipeline échoue, ce qui empêche de valider un déploiement cassé.

---

## Pistes d'amélioration

**Configuration dynamique des seuils** — Le registre `SENSOR_THRESHOLDS` est statique et nécessite un redéploiement pour toute modification. Une évolution vers la lecture depuis un ConfigMap Kubernetes ou un service de configuration centralisé permettrait de modifier les seuils sans reconstruire l'image.

**Authentification de l'endpoint** — L'endpoint `/validate` est accessible sans authentification. L'intégration d'un middleware de vérification de token JWT, délégant la validation au service d'authentification UrbanHub, est le prérequis de sécurité avant exposition hors réseau interne.

**Publication d'événements asynchrones** — MS6 répond de façon synchrone. Pour alimenter les services consommateurs sans couplage direct, MS6 devrait publier les événements `critical` sur un topic Kafka. Le design stateless actuel facilite cette évolution sans modifier le domaine métier.

**Séparation des dépendances de production et de test** — Le `requirements.txt` actuel inclut `pytest` et `flake8`. Un `requirements-dev.txt` séparé réduirait la taille de l'image Docker de production et sa surface d'attaque.

**Rate limiting** — Aucun throttling n'est appliqué sur l'endpoint. Pour un service exposé à des capteurs IoT en volume, l'ajout d'un middleware de limitation de débit (via l'API Gateway ou `slowapi` dans FastAPI) est recommandé pour prévenir les surcharges accidentelles.