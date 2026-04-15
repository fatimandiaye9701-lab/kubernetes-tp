# TP2 — Déploiement Multi-Tiers E-Commerce

> 🏢 **Contexte :** Vous travaillez pour **La Redoute Tech**. Vous déployez la nouvelle version du site vitrine et de son API produits, avec frontend web et base de données backend communicants.

**⏱️ Durée estimée :** 2h  
**🎯 Objectif :** Déployer une application multi-tiers et maîtriser les Deployments, Services et Rolling Updates.

---

## Checklist de fin de TP

- [ ] Redis déployé et fonctionnel
- [ ] 3 Pods Frontend en cours d'exécution
- [ ] Application web accessible via navigateur (compteur fonctionnel)
- [ ] Mise à jour `v2 → v1` observée en direct sans coupure de service
- [ ] Scaling manuel à 10 replicas effectué

---

## Partie 1 — Nettoyage de l'environnement

Avant de commencer, repartez sur une base propre.

```bash
kubectl delete pod netflix-frontend
kubectl delete pod payment-processor -n criteo-paiement
kubectl delete namespace criteo-paiement
```

---

## Partie 2 — Backend : Base de Données Redis

> 🐦 **Contexte :** **Redis** est utilisé par **Twitter** pour le cache des tweets et par **Le Monde** pour le comptage des articles les plus lus en temps réel.

### Étape 1 : Créer le Deployment Redis

Créez le fichier `redis-deployment.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-cache
  labels:
    app: laredoute
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: laredoute
      component: redis
  template:
    metadata:
      labels:
        app: laredoute
        component: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        resources:
          requests:
            cpu: "50m"
            memory: "64Mi"
          limits:
            cpu: "100m"
            memory: "128Mi"
```

```bash
kubectl apply -f redis-deployment.yaml
```

**Vérifications :**
```bash
kubectl get pods -l component=redis
kubectl get deployments
```

**Résultat attendu :** 1 Pod `redis-cache-xxxxx` en état `Running`.

---

### Étape 2 : Exposer Redis en interne (Service ClusterIP)

Créez le fichier `redis-service.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-service
spec:
  selector:
    app: laredoute
    component: redis
  ports:
    - protocol: TCP
      port: 6379        # Port du Service
      targetPort: 6379  # Port du conteneur Redis
  type: ClusterIP
```

```bash
kubectl apply -f redis-service.yaml
kubectl get services
```

**Résultat attendu :**
```
NAME            TYPE        CLUSTER-IP      PORT(S)    AGE
kubernetes      ClusterIP   10.96.0.1       443/TCP    1d
redis-service   ClusterIP   10.98.122.7     6379/TCP   5s
```

> 💡 **Concept clé :** Le nom DNS `redis-service` est automatiquement résolu par Kubernetes. N'importe quel Pod dans le cluster peut joindre Redis via ce nom — sans connaître l'IP.

---

## Partie 3 — Frontend : Application Web

> 🛍️ **Contexte :** Architecture similaire à celle utilisée par **Veepee (ex-Vente-Privée)** pour gérer les pics de trafic lors des ventes flash.

L'application affiche un **compteur de visites** stocké dans Redis — ce qui prouve la communication Frontend → Backend.

### Étape 1 : Créer le Deployment Frontend

Créez le fichier `frontend-deployment.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: laredoute
      component: frontend
  template:
    metadata:
      labels:
        app: laredoute
        component: frontend
    spec:
      containers:
      - name: flask-app
        image: docker.io/katacoda/docker-http-server:v2
        ports:
        - containerPort: 80
        env:
        - name: REDIS_HOST
          value: "redis-service"  # Nom du Service — pas l'IP !
        - name: REDIS_PORT
          value: "6379"
```

```bash
kubectl apply -f frontend-deployment.yaml
kubectl get pods -l component=frontend
```

**Résultat attendu :** **3 Pods** en état `Running`.

---

### Étape 2 : Exposer le Frontend (Service NodePort)

Créez le fichier `frontend-service.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: laredoute
    component: frontend
  ports:
    - port: 80            # Port du Service
      targetPort: 80      # Port du conteneur
      nodePort: 30080     # Port exposé sur le Node (30000–32767)
```

```bash
kubectl apply -f frontend-service.yaml
```

---

### Étape 3 : Accéder à l'application

**Sur Minikube :**
```bash
minikube service frontend-service
```

**Alternative (Port Forward) :**
```bash
kubectl port-forward service/frontend-service 8081:80
```
Puis ouvrez [http://localhost:8081](http://localhost:8081).

**Résultat attendu :** Page web avec un compteur qui s'incrémente à chaque rafraîchissement — preuve que le Frontend écrit dans Redis via le Service.

---

## Partie 4 — Rolling Update sans interruption

> 🎬 **Contexte :** **Netflix** déploie des centaines de fois par jour en production sans interrompre le streaming. Voici comment reproduire cela.

### Étape 1 : Ouvrir deux terminaux côte à côte

**Terminal 2 — Surveillance en temps réel :**
```bash
kubectl get pods -w
```

### Étape 2 : Modifier l'image dans le YAML

Éditez `frontend-deployment.yaml` et changez la version :
```yaml
# AVANT
image: docker.io/katacoda/docker-http-server:v2
# APRÈS
image: docker.io/katacoda/docker-http-server:v1
```

### Étape 3 : Appliquer et observer

**Terminal 1 :**
```bash
kubectl apply -f frontend-deployment.yaml
```

**Observation dans le Terminal 2 :** De nouveaux Pods se créent pendant que les anciens se terminent progressivement. Le service n'est jamais coupé.

### Étape 4 : Rollback instantané

Si la version `v1` est défectueuse :
```bash
kubectl rollout undo deployment/frontend-webapp
```

**Voir l'historique :**
```bash
kubectl rollout history deployment/frontend-webapp
```

---

## Partie 5 — Challenge : Scaling Black Friday

> 🛍️ C'est le **Black Friday** chez La Redoute. Le trafic explose. Combien de temps faut-il pour multiplier la capacité par 3 ?

```bash
# Montée en charge
kubectl scale deployment frontend-webapp --replicas=10
kubectl get pods -l component=frontend

# Retour à la normale
kubectl scale deployment frontend-webapp --replicas=3
```

**Résultat attendu :** 10 Pods opérationnels en quelques secondes.

---

## Partie 6 — Nettoyage

```bash
kubectl delete -f redis-deployment.yaml
kubectl delete -f redis-service.yaml
kubectl delete -f frontend-deployment.yaml
kubectl delete -f frontend-service.yaml
```

---

## 🔗 Navigation

⬅️ [TP1 — Premiers Pods](../tp1/README.md) | ➡️ [TP4 — Secrets et Stockage Persistant](../tp4/README.md)
