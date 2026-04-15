# 🚢 Formation Kubernetes — Travaux Pratiques

Bienvenue dans le dépôt officiel des TPs de la formation **Kubernetes** (2 jours).

---

## 📚 Structure du cours

| TP | Titre | Durée | Concepts clés |
|:--:|:------|:-----:|:-------------|
| [TP1](./tp1/README.md) | Installation et Premiers Pods | 2h30 | `kubectl`, Pods, Namespaces, YAML |
| [TP2](./tp2/README.md) | Déploiement Multi-Tiers E-Commerce | 2h | Deployments, Services, Rolling Update |
| [TP4](./tp4/README.md) | Configuration, Secrets et Stockage Persistant | 2h30 | Secrets, ConfigMaps, PVC, HPA |
| [Projet Final](./projet-final/README.md) | Stack Applicative Complète "Netflix Clone" | 2h30 | Architecture microservices complète |

---

## 🛠️ Prérequis globaux

Avant de commencer, assurez-vous d'avoir installé :

- **Docker Desktop** (v24+) — [docker.com](https://www.docker.com/products/docker-desktop/)
- **kubectl** (v1.29+) — [Installation officielle](https://kubernetes.io/docs/tasks/tools/)
- **Minikube** (v1.32+) — [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/start/)
- Un éditeur de texte (VS Code recommandé)

---

## 🏁 Démarrage rapide

```bash
# 1. Cloner ce dépôt
git clone https://github.com/VOTRE_USERNAME/kubernetes-tp-etudiants.git
cd kubernetes-tp-etudiants

# 2. Démarrer Minikube
minikube start --driver=docker --memory=4096 --cpus=2

# 3. Vérifier l'environnement
kubectl get nodes
```

---

## 🏢 Contexte pédagogique

Chaque TP est contextualisé avec des entreprises réelles utilisant Kubernetes en production :

- 🎵 **Spotify / Deezer** — Microservices et recommandations
- 🎬 **Netflix** — Déploiements sans interruption (Rolling Updates)
- 🛍️ **La Redoute / Veepee** — Gestion des pics de trafic
- ✈️ **Air France-KLM** — Sécurisation des secrets

---

## 📝 Consignes générales

1. Lisez chaque étape **avant** de l'exécuter
2. Observez les **résultats attendus** — si votre output diffère, debuggez avant de continuer
3. Ne sautez pas les étapes de **nettoyage** (`kubectl delete`)
4. Le **Projet Final** est évalué — conservez vos fichiers YAML

---

## 🆘 Aide & Commandes utiles

```bash
# Voir tous les objets dans le namespace courant
kubectl get all

# Déboguer un Pod en erreur
kubectl describe pod <nom-du-pod>
kubectl logs <nom-du-pod>

# Accéder au shell d'un conteneur
kubectl exec -it <nom-du-pod> -- sh

# Réinitialiser complètement Minikube
minikube delete && minikube start --driver=docker --memory=4096 --cpus=2
```

---

*Formation dispensée par — Tous droits réservés*
