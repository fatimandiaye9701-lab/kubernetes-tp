# TP4 — Configuration, Secrets et Stockage Persistant

> 🎵 **Contexte :** Vous êtes SRE (Site Reliability Engineer) chez **Deezer**. Vous déployez un blog technique interne (WordPress) dont les données doivent survivre aux redémarrages, et dont les mots de passe ne doivent **jamais** apparaître en clair dans les fichiers YAML.

**⏱️ Durée estimée :** 2h30  
**🎯 Objectif :** Maîtriser Secrets, ConfigMaps, Persistent Volumes et Horizontal Pod Autoscaler.

---

## Checklist de fin de TP

- [ ] Secrets créés et injectés dans MySQL et WordPress
- [ ] ConfigMap appliquée
- [ ] PVC en état `Bound`
- [ ] Blog WordPress accessible et fonctionnel
- [ ] Test de suppression du Pod MySQL réussi (article conservé ✅)
- [ ] HPA configuré

---

## Partie 1 — Secrets : Gérer les données sensibles

> ✈️ **Contexte :** Chez **Air France-KLM**, les Secrets sont stockés dans un coffre-fort (Vault) et synchronisés avec Kubernetes. Nous allons faire plus simple, mais sécurisé.

### Étape 1 : Créer les Secrets MySQL

```bash
kubectl create secret generic deezer-db-secret \
  --from-literal=mysql-root-password='Sup3rS3cur3R00t!' \
  --from-literal=mysql-user=deezer_blog \
  --from-literal=mysql-password='BlogP@ssw0rd2024'
```

**Résultat attendu :**
```
secret/deezer-db-secret created
```

### Étape 2 : Inspecter le Secret (encodage Base64)

```bash
kubectl get secret deezer-db-secret -o yaml
```

**Observation :**
```yaml
data:
  mysql-password: QmxvZ1BAc3N3MHJkMjAyNA==
  mysql-root-password: U3VwM3JTM2N1cjNSMDB0IQ==
  mysql-user: ZGVlemVyX2Jsb2c=
```

Les valeurs sont en **Base64** — pas du chiffrement fort, mais elles n'apparaissent pas en clair dans les logs ou les fichiers versionnés.

### Étape 3 : Décoder une valeur

```bash
echo "QmxvZ1BAc3N3MHJkMjAyNA==" | base64 --decode
```

**Résultat :** `BlogP@ssw0rd2024`

> 🔐 **En production** (ex: **BNP Paribas**), on utilise **Sealed Secrets** ou **External Secrets Operator** pour chiffrer avec AES-256 et stocker dans Azure Key Vault ou AWS KMS.

---

## Partie 2 — ConfigMap : Configuration dynamique

Les ConfigMaps stockent la configuration **non sensible** — séparée du code et modifiable sans rebuilder l'image.

Créez le fichier `wordpress-config.yaml` :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: wordpress-config
data:
  # Variables d'environnement non sensibles
  WORDPRESS_DB_HOST: "mysql-service"   # Nom du futur Service MySQL
  WORDPRESS_DB_NAME: "deezer_blog"
  WORDPRESS_TABLE_PREFIX: "wp_"
  WORDPRESS_DEBUG: "1"
  WORDPRESS_CONFIG_EXTRA: |
    define('WP_MEMORY_LIMIT', '256M');
    define('WP_REDIS_HOST', 'redis-service');
```

```bash
kubectl apply -f wordpress-config.yaml
kubectl get configmap wordpress-config -o yaml
```

---

## Partie 3 — Persistent Volume Claim (PVC)

> **Problème :** Si le Pod MySQL est supprimé, toutes les données du blog disparaissent. Inacceptable pour **Deezer** qui publie des interviews d'artistes.

Un **PVC** permet de réclamer du stockage qui survit indépendamment des Pods.

Créez le fichier `mysql-pvc.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-data-pvc
  labels:
    app: deezer
spec:
  accessModes:
    - ReadWriteOnce  # Un seul Pod peut écrire à la fois
  resources:
    requests:
      storage: 1Gi   # 1 Go d'espace disque
```

```bash
kubectl apply -f mysql-pvc.yaml
kubectl get pvc
```

**Résultat attendu :**
```
NAME             STATUS   VOLUME                       CAPACITY   ACCESS MODES
mysql-data-pvc   Bound    pvc-xxxxx-xxxx-xxxx          1Gi        RWO
```

> ✅ Le statut `Bound` signifie que le volume est prêt et attaché.

---

## Partie 4 — Déploiement MySQL (avec Secrets + PVC)

Créez le fichier `mysql-deployment.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-db
  labels:
    app: deezer
    tier: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: deezer
      component: mysql
  template:
    metadata:
      labels:
        app: deezer
        component: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        env:
        # Injection des Secrets dans les variables d'environnement
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: deezer-db-secret
              key: mysql-root-password
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef:
              name: deezer-db-secret
              key: mysql-user
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: deezer-db-secret
              key: mysql-password
        - name: MYSQL_DATABASE
          valueFrom:
            configMapKeyRef:
              name: wordpress-config
              key: WORDPRESS_DB_NAME
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql  # Répertoire des données MySQL
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-data-pvc
```

```bash
kubectl apply -f mysql-deployment.yaml

# Exposer MySQL (accès interne uniquement)
kubectl expose deployment mysql-db \
  --name=mysql-service \
  --port=3306 \
  --target-port=3306
```

---

## Partie 5 — Déploiement WordPress (Frontend)

Créez le fichier `wordpress-deployment.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress-blog
  labels:
    app: deezer
    tier: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: deezer
      component: wordpress
  template:
    metadata:
      labels:
        app: deezer
        component: wordpress
    spec:
      containers:
      - name: wordpress
        image: wordpress:6.4-php8.2-apache
        ports:
        - containerPort: 80
        env:
        # Secrets pour la connexion DB
        - name: WORDPRESS_DB_USER
          valueFrom:
            secretKeyRef:
              name: deezer-db-secret
              key: mysql-user
        - name: WORDPRESS_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: deezer-db-secret
              key: mysql-password
        # ConfigMap pour la configuration non sensible
        - name: WORDPRESS_DB_HOST
          valueFrom:
            configMapKeyRef:
              name: wordpress-config
              key: WORDPRESS_DB_HOST
        - name: WORDPRESS_DB_NAME
          valueFrom:
            configMapKeyRef:
              name: wordpress-config
              key: WORDPRESS_DB_NAME
        - name: WORDPRESS_DEBUG
          valueFrom:
            configMapKeyRef:
              name: wordpress-config
              key: WORDPRESS_DEBUG
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        # Health Checks automatiques
        livenessProbe:
          httpGet:
            path: /wp-login.php
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /wp-login.php
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

```bash
kubectl apply -f wordpress-deployment.yaml

# Exposer WordPress (accès depuis le navigateur)
kubectl expose deployment wordpress-blog \
  --name=wordpress-service \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

---

## Partie 6 — Accès et Test de Persistance ⭐

### Étape 1 : Accéder à WordPress

```bash
minikube service wordpress-service
```

Suivez l'assistant d'installation (choisissez la langue, créez un compte admin).

### Étape 2 : Test de Persistance (critique)

1. **Publiez un article** : Titre *"Test Deezer Kubernetes"*, contenu *"Ceci est un test de persistance"*.

2. **Simulez un crash du Pod MySQL :**
   ```bash
   kubectl delete pod -l component=mysql
   ```
   Kubernetes recrée automatiquement un nouveau Pod.

3. **Attendez le redémarrage :**
   ```bash
   kubectl get pods -w
   ```
   *(Ctrl+C quand le nouveau Pod est `Running`)*

4. **Rafraîchissez votre blog.**

**✅ Résultat attendu :** Votre article est **toujours présent** — les données ont survécu grâce au Persistent Volume !

---

## Partie 7 — Autoscaling (HPA)

> 🛒 **Contexte :** Chez **Back Market**, le trafic varie énormément selon les campagnes. L'HPA ajuste automatiquement le nombre de Pods en fonction de la charge CPU.

### Étape 1 : Activer le Metrics Server

```bash
minikube addons enable metrics-server
```

### Étape 2 : Créer l'Autoscaler

```bash
kubectl autoscale deployment wordpress-blog \
  --cpu-percent=50 \
  --min=2 \
  --max=5
```

### Étape 3 : Vérifier

```bash
kubectl get hpa
```

**Résultat attendu :**
```
NAME              REFERENCE                    TARGETS         MINPODS   MAXPODS   REPLICAS
wordpress-blog    Deployment/wordpress-blog    <unknown>/50%   2         5         2
```

> Quand la charge CPU dépasse 50%, Kubernetes ajoute automatiquement des Pods (jusqu'à 5). Quand la charge baisse, il en retire.

---

## 🔗 Navigation

⬅️ [TP2 — Déploiement Multi-Tiers](../tp2/README.md) | ➡️ [Projet Final — Netflix Clone](../projet-final/README.md)
