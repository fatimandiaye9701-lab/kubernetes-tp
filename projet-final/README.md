# 🎬 Projet Final — Stack Microservices "Netflix Clone"

> 🏢 **Contexte :** Vous êtes ingénieur Cloud chez **Netflix France**. Vous préparez l'environnement de staging pour la nouvelle fonctionnalité *"Top 10 des films en France"*.

**⏱️ Durée :** 2h30 (fin de la 2ème journée)  
**📋 Modalité :** Projet **noté** — fournissez les fichiers YAML + captures d'écran

---

## Architecture cible

```
[ Navigateur Étudiant ]
         |
         ▼
[ Service: frontend-service (NodePort: 30080) ]
         |
         ▼
[ Deployment: netflix-frontend  (Nginx + React) ]
         |
         | /api/movies
         ▼
[ Service: backend-api-service  (ClusterIP) ]
         |
         ▼
[ Deployment: netflix-backend  (Node.js API) ]
         |
         | mongodb://...
         ▼
[ Service: mongo-service  (ClusterIP Headless) ]
         |
         ▼
[ StatefulSet: mongodb  (Mongo 6.0) ]
         |
         ▼
[ PersistentVolumeClaim: mongo-data (1Gi) ]
```

**Les 3 composants à déployer :**

| # | Composant | Image | Type |
|:-:|:----------|:------|:-----|
| 1 | Base de données | `mongo:6.0` | StatefulSet |
| 2 | API Backend | `shekeriev/k8s-api:v1` | Deployment |
| 3 | Frontend | `nginx:alpine` | Deployment |

---

## Grille de notation

| Critère | Points |
|:--------|:------:|
| Namespace créé et utilisé | 1 |
| Secrets créés et injectés | 2 |
| StatefulSet MongoDB fonctionnel | 3 |
| PVC lié et données persistantes | 3 |
| Backend communique avec MongoDB | 3 |
| Frontend accessible via NodePort | 2 |
| Rolling Update sans coupure | 2 |
| Nettoyage final de l'environnement | 1 |
| **Bonus** : Fichiers YAML commentés | 1 |
| **TOTAL** | **/20** |

---

## Partie 1 — Préparation (5 min)

Créez un namespace dédié pour ne pas mélanger avec les TPs précédents.

```bash
kubectl create namespace netflix-project
kubectl config set-context --current --namespace=netflix-project
```

> Toutes les commandes suivantes s'exécutent dans ce namespace automatiquement.

---

## Partie 2 — Base de Données MongoDB (StatefulSet)

> 💡 On utilise un **StatefulSet** (pas un Deployment) pour les bases de données, car il garantit un nom de réseau stable et un ordre de démarrage prévisible.

### Étape 1 : Créer les Secrets

```bash
kubectl create secret generic netflix-secrets \
  --from-literal=mongo-user=admin \
  --from-literal=mongo-password=Netflix2024!
```

### Étape 2 : Créer le fichier `mongo-statefulset.yaml`

```yaml
# Service Headless — nécessaire pour le StatefulSet
apiVersion: v1
kind: Service
metadata:
  name: mongo-service
  labels:
    app: netflix-db
spec:
  ports:
  - port: 27017
    targetPort: 27017
  clusterIP: None   # Headless : pas d'IP unique, on contacte les Pods directement
  selector:
    app: netflix
    component: mongodb
---
# StatefulSet MongoDB
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
spec:
  serviceName: "mongo-service"
  replicas: 1
  selector:
    matchLabels:
      app: netflix
      component: mongodb
  template:
    metadata:
      labels:
        app: netflix
        component: mongodb
    spec:
      containers:
      - name: mongo
        image: mongo:6.0
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: netflix-secrets
              key: mongo-user
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: netflix-secrets
              key: mongo-password
        - name: MONGO_INITDB_DATABASE
          value: "netflix"
        volumeMounts:
        - name: mongo-data
          mountPath: /data/db
  # Les StatefulSets gèrent leur propre PVC par replica
  volumeClaimTemplates:
  - metadata:
      name: mongo-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

```bash
kubectl apply -f mongo-statefulset.yaml
kubectl get pods -w   # Attendez que mongodb-0 soit Running
```

---

## Partie 3 — Backend API Node.js

### Créez le fichier `backend-deployment.yaml`

```yaml
# ConfigMap — configuration non sensible du backend
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
data:
  MONGO_HOST: "mongodb-0.mongo-service"  # Nom DNS du StatefulSet (Pod 0)
  MONGO_PORT: "27017"
  MONGO_DB: "netflix"
  NODE_ENV: "production"
---
# Deployment de l'API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netflix-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: netflix
      component: backend
  template:
    metadata:
      labels:
        app: netflix
        component: backend
    spec:
      containers:
      - name: api
        image: docker.io/shekeriev/k8s-api:v1
        ports:
        - containerPort: 5000
        env:
        - name: MONGO_USERNAME
          valueFrom:
            secretKeyRef:
              name: netflix-secrets
              key: mongo-user
        - name: MONGO_PASSWORD
          valueFrom:
            secretKeyRef:
              name: netflix-secrets
              key: mongo-password
        - name: MONGO_HOST
          valueFrom:
            configMapKeyRef:
              name: backend-config
              key: MONGO_HOST
        - name: MONGO_PORT
          valueFrom:
            configMapKeyRef:
              name: backend-config
              key: MONGO_PORT
        readinessProbe:
          httpGet:
            path: /api/health
            port: 5000
          initialDelaySeconds: 10
        livenessProbe:
          httpGet:
            path: /api/health
            port: 5000
          initialDelaySeconds: 30
---
# Service interne pour le backend
apiVersion: v1
kind: Service
metadata:
  name: backend-api-service
spec:
  selector:
    app: netflix
    component: backend
  ports:
    - port: 5000
      targetPort: 5000
  type: ClusterIP
```

```bash
kubectl apply -f backend-deployment.yaml
kubectl get pods -l component=backend
kubectl logs deployment/netflix-backend
```

**Résultat attendu dans les logs :** `Connected to MongoDB successfully`

---

## Partie 4 — Frontend Nginx

### Créez le fichier `frontend-deployment.yaml`

```yaml
# ConfigMap — configuration Nginx avec reverse proxy vers le backend
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
data:
  default.conf: |
    server {
        listen 80;
        # Fichiers statiques React
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
        }
        # Proxy des requêtes API vers le backend
        location /api/ {
            proxy_pass http://backend-api-service:5000;
            proxy_set_header Host $host;
        }
    }
---
# Deployment du frontend
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netflix-frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: netflix
      component: frontend
  template:
    metadata:
      labels:
        app: netflix
        component: frontend
    spec:
      # Init Container : génère l'application HTML avant le démarrage de Nginx
      initContainers:
      - name: fetch-html
        image: busybox
        command:
          - sh
          - -c
          - |
            echo '<h1>Netflix Top 10</h1>
            <div id="movies"></div>
            <script>
              fetch("/api/movies")
                .then(r => r.json())
                .then(d => {
                  document.getElementById("movies").innerHTML =
                    d.map(m => `<li>${m.title}</li>`).join("")
                })
            </script>' > /work-dir/index.html
        volumeMounts:
        - name: html-volume
          mountPath: /work-dir
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/conf.d
        - name: html-volume
          mountPath: /usr/share/nginx/html
      volumes:
      - name: config-volume
        configMap:
          name: frontend-config
      - name: html-volume
        emptyDir: {}
---
# Service NodePort — accès depuis le navigateur
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: netflix
    component: frontend
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f frontend-deployment.yaml
```

---

## Partie 5 — Validation et Tests ✅

### Test 1 : Accès à l'application

```bash
minikube service frontend-service -n netflix-project
```

**Résultat attendu :** Page web avec le titre *"Netflix Top 10"* et une liste de films chargée dynamiquement depuis l'API.

📸 **→ Prenez une capture d'écran du navigateur.**

---

### Test 2 : Rolling Update (mise en production simulée)

```bash
# Mise à jour vers la version v2
kubectl set image deployment/netflix-backend \
  api=docker.io/shekeriev/k8s-api:v2

# Surveiller le déroulement
kubectl rollout status deployment/netflix-backend
```

**Résultat attendu :** La mise à jour se fait **sans interruption de service** — vérifiez en rafraîchissant la page pendant la mise à jour.

---

### Test 3 : Persistance des données

```bash
# Supprimer le Pod MongoDB (simulation de crash)
kubectl delete pod mongodb-0

# Surveiller le redémarrage automatique
kubectl get pods -w
```

Attendez que `mongodb-0` soit de nouveau `Running`, puis rafraîchissez la page.

**Résultat attendu :** Les données sont **toujours présentes** (grâce au PVC).

---

### Test 4 : Scaling Frontend

Simulez la sortie de *"Squid Game Saison 2"* — pic d'audience immédiat.

```bash
kubectl scale deployment netflix-frontend --replicas=5
kubectl get pods -l component=frontend
```

**Résultat attendu :** 5 Pods opérationnels.

---

## Livrables à remettre 📦

- [ ] Capture d'écran : `kubectl get all,pvc,secrets -n netflix-project`
- [ ] Capture d'écran : navigateur affichant la liste des films
- [ ] Dossier `.zip` contenant vos fichiers YAML sources

---

## Nettoyage final

```bash
kubectl delete namespace netflix-project
```

---

**🎉 Félicitations !**

Vous avez déployé une architecture de type Netflix, similaire à ce que font les équipes de **Canal+**, **Molotov** ou **Salto** pour le streaming vidéo en production.

---

## 🔗 Navigation

⬅️ [TP4 — Secrets et Stockage](../tp4/README.md) | 🏠 [Accueil](../README.md)
