# 📦 Sysbox sur Kubernetes — Documentation Complète

## 🧾 Table des matières

- [Prérequis pour les nœuds Kubernetes](#prérequis-pour-les-nœuds-kubernetes)
- [Installation de Sysbox](#installation-de-sysbox)
- [Déploiement d'un Pod avec Sysbox](#déploiement-dun-pod-avec-sysbox)
- [Déploiement d'un Deployment avec Sysbox](#déploiement-dun-deployment-avec-sysbox)
- [Test de docker-in-docker](#test-de-docker-in-docker)
- [Désinstallation de Sysbox](#désinstallation-de-sysbox)
- [Références](#références)

---

## ✅ Prérequis pour les nœuds Kubernetes

Avant d'installer Sysbox, assure-toi que chaque nœud **worker** Kubernetes respecte les conditions suivantes :

- **Système d'exploitation** :
  - Ubuntu **Noble**, **Jammy**, **Focal** ou **Bionic**
  - Avec un **noyau Linux ≥ 5.4**

- **Architecture de la plateforme** :
  - Elle doit correspondre à l'une des architectures supportées par Sysbox.

- **Ressources recommandées** :
  - **4 CPU** (par exemple, 2 cœurs avec 2 hyperthreads)
  - **4 Go de RAM** minimum
  - → Les configurations plus petites fonctionneront, mais peuvent dégrader les performances de Sysbox.

---

## ⚙️ Installation de Sysbox

1. Ajouter un label au nœud concerné :

```bash
kubectl label nodes <node-name> sysbox-install=yes
```

2. Appliquer le manifeste d'installation de Sysbox :

```bash
kubectl apply -f https://raw.githubusercontent.com/nestybox/sysbox/master/sysbox-k8s-manifests/sysbox-install.yaml
```

---

## 🚀 Déploiement d'un Pod avec Sysbox

Voici un exemple de Pod utilisant Sysbox comme `runtimeClassName` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ubu-bio-systemd-docker
  annotations:
    io.kubernetes.cri-o.userns-mode: "auto:size=65536"
spec:
  runtimeClassName: sysbox-runc
  containers:
    - name: ubu-bio-systemd-docker
      image: registry.nestybox.com/nestybox/ubuntu-bionic-systemd-docker
      command: ["/sbin/init"]
  restartPolicy: Never
```

---

## 📦 Déploiement d'un Deployment avec Sysbox

Voici une variante utilisant un `Deployment` Kubernetes :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: syscont-deployment
  labels:
    app: syscont
spec:
  replicas: 1
  selector:
    matchLabels:
      app: syscont
  template:
    metadata:
      labels:
        app: syscont
      annotations:
        io.kubernetes.cri-o.userns-mode: "auto:size=65536"
    spec:
      runtimeClassName: sysbox-runc
      containers:
        - name: ubu-bio-systemd-docker
          image: registry.nestybox.com/nestybox/ubuntu-bionic-systemd-docker
          command: ["/sbin/init"]
```

---

## 🐳 Test de docker-in-docker

Une fois votre pod ou deployment déployé avec Sysbox, vous pouvez tester la fonctionnalité Docker-in-Docker :

### 1. Connexion au conteneur

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

### 2. Vérification de Docker

```bash
# Vérifier que Docker est disponible
docker --version

# Vérifier le statut du service Docker (si systemd est utilisé)
systemctl status docker
```

### 3. Test basique Docker-in-Docker

```bash
# Lancer un conteneur simple
docker run hello-world

# Lister les conteneurs
docker ps -a

# Tester avec un conteneur interactif
docker run -it ubuntu:20.04 /bin/bash
```

Pour plus d'informations détaillées : [Documentation officielle Docker-in-Docker](https://github.com/nestybox/sysbox/blob/master/docs/quickstart/dind.md#deploy-a-system-container-with-docker-inside)

---

## ❌ Désinstallation de Sysbox

Pour supprimer Sysbox proprement :

```bash
kubectl delete -f https://raw.githubusercontent.com/nestybox/sysbox/master/sysbox-k8s-manifests/sysbox-install.yaml
sleep 30
kubectl apply -f https://raw.githubusercontent.com/nestybox/sysbox/master/sysbox-k8s-manifests/sysbox-uninstall.yaml
sleep 60
kubectl delete -f https://raw.githubusercontent.com/nestybox/sysbox/master/sysbox-k8s-manifests/sysbox-uninstall.yaml
```

---

## 📚 Références

- [Nestybox Sysbox sur GitHub](https://github.com/nestybox/sysbox)
- [Documentation officielle](https://docs.nestybox.com)
- [Guide Docker-in-Docker](https://github.com/nestybox/sysbox/blob/master/docs/quickstart/dind.md)