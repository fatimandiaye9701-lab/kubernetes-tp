# TP1 — Installation et Premiers Pods

> 🏢 **Contexte :** Vous êtes ingénieur DevOps junior chez **Spotify**. Votre première mission est de préparer votre environnement de développement local, réplique exacte du cluster de production utilisé pour le moteur de recommandations musicales.

**⏱️ Durée estimée :** 2h30  
**🎯 Objectif :** Installer un cluster Kubernetes local et créer vos premiers Pods.

---

## Checklist de fin de TP

- [ ] Docker fonctionne
- [ ] `kubectl` fonctionne
- [ ] `minikube start` exécuté avec succès
- [ ] Pod `nginx-airbnb` créé et supprimé
- [ ] Pod `netflix-frontend` créé via YAML
- [ ] Commande `kubectl exec` testée
- [ ] Namespace `criteo-paiement` créé

---

## Partie 1 — Installation de l'environnement (30 min)

### Étape 1 : Vérification des prérequis

Ouvrez un terminal (PowerShell sous Windows, Terminal sous Mac/Linux).

```bash
docker --version
```

**Résultat attendu :**
```
Docker version 24.x.x (ou supérieure)
```

> ℹ️ Si Docker n'est pas installé : téléchargez [Docker Desktop](https://www.docker.com/products/docker-desktop/) (gratuit).

---

### Étape 2 : Installation de kubectl

**Sous Windows (PowerShell en Administrateur) :**
```powershell
curl.exe -LO "https://dl.k8s.io/release/v1.29.0/bin/windows/amd64/kubectl.exe"
mkdir -p $HOME\bin
move kubectl.exe $HOME\bin\
# Ajoutez $HOME\bin à votre PATH système
```

**Sous Mac :**
```bash
brew install kubectl
```

**Sous Linux (Ubuntu/Debian) :**
```bash
curl -LO "https://dl.k8s.io/release/v1.29.0/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

**Vérification :**
```bash
kubectl version --client
```

**Résultat attendu :**
```
Client Version: v1.29.0
```

---

### Étape 3 : Installation de Minikube (Cluster local)

Téléchargez l'installateur depuis : https://minikube.sigs.k8s.io/docs/start/

**Ou via ligne de commande (Linux/Mac) :**
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

**Démarrage du cluster :**
```bash
minikube start --driver=docker --memory=4096 --cpus=2
```

**Résultat attendu :**
```
😄  minikube v1.32.0 sur Ubuntu 22.04
✨  Utilisation du driver docker basé sur la configuration utilisateur
✅  Démarrage du noeud de plan de contrôle minikube dans le cluster minikube
🏄  Terminé ! kubectl est maintenant configuré pour utiliser "minikube".
```

**Vérification finale :**
```bash
kubectl get nodes
```

**Résultat attendu :**
```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.29.0
```

---

## Partie 2 — Création d'un premier Pod (Impératif)

> 🏢 **Contexte :** Déploiement d'un serveur web statique pour la page d'accueil d'**Airbnb**.

### Étape 1 : Créer rapidement un Pod Nginx

```bash
kubectl run nginx-airbnb --image=nginx:alpine --port=80
```

**Résultat attendu :**
```
pod/nginx-airbnb created
```

### Étape 2 : Vérifier le statut

```bash
kubectl get pods
```

**Résultat attendu :**
```
NAME            READY   STATUS    RESTARTS   AGE
nginx-airbnb   1/1     Running   0          10s
```

### Étape 3 : Inspecter le Pod en détail

```bash
kubectl describe pod nginx-airbnb
```

> 👀 Observez la section `Events` en bas pour voir le cycle de vie complet : `Scheduled → Pulled → Created → Started`.

### Étape 4 : Accéder à l'application (Port Forward)

Dans un **terminal séparé**, lancez :
```bash
kubectl port-forward pod/nginx-airbnb 8080:80
```

Ouvrez votre navigateur sur [http://localhost:8080](http://localhost:8080).

**Résultat attendu :** Page *"Welcome to nginx!"*

### Étape 5 : Nettoyage

```bash
kubectl delete pod nginx-airbnb
```

---

## Partie 3 — Création via Manifeste YAML (Déclaratif)

> 🎬 **Contexte :** C'est la méthode utilisée par **Netflix** pour versionner toute son infrastructure *as code*.

### Étape 1 : Créer le fichier `netflix-frontend.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: netflix-frontend
  labels:
    app: netflix
    component: frontend
    environment: dev
spec:
  containers:
  - name: nginx-container
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
```

### Étape 2 : Appliquer le fichier

```bash
kubectl apply -f netflix-frontend.yaml
```

**Résultat attendu :**
```
pod/netflix-frontend created
```

### Étape 3 : Filtrer par Labels

```bash
kubectl get pods -l app=netflix
```

**Résultat attendu :**
```
NAME               READY   STATUS    RESTARTS   AGE
netflix-frontend   1/1     Running   0          20s
```

### Étape 4 : Déboguer (Logs et Exec)

**Voir les logs du conteneur :**
```bash
kubectl logs netflix-frontend
```

**Se connecter au conteneur (équivalent SSH) :**
```bash
kubectl exec -it netflix-frontend -- sh
```

À l'intérieur du conteneur, explorez :
```sh
df -h       # Voir l'espace disque
hostname    # Nom du Pod
exit
```

---

## Partie 4 — Namespaces et Isolation

> 🏢 **Contexte :** Chez **Criteo**, chaque équipe (Recherche, Paiement, Analytics) dispose de son propre Namespace pour isoler les ressources.

### Étape 1 : Créer un Namespace

```bash
kubectl create namespace criteo-paiement
```

### Étape 2 : Créer un Pod dans ce Namespace

```bash
kubectl run payment-processor --image=nginx:alpine --namespace=criteo-paiement
```

### Étape 3 : Lister les Pods par Namespace

**Namespace par défaut (doit être vide) :**
```bash
kubectl get pods
```

**Namespace `criteo-paiement` :**
```bash
kubectl get pods --namespace=criteo-paiement
```

**Résultat attendu :** Le Pod `payment-processor` apparaît uniquement dans son namespace.

---

## 🔗 Suite

➡️ [TP2 — Déploiement Multi-Tiers E-Commerce](../tp2/README.md)
