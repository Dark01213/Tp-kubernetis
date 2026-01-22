# Exemple de capture d'écran des images Docker

Pour illustrer la construction des images Docker du projet, vous pouvez ajouter une capture d'écran de la commande suivante exécutée dans un terminal :

```bash
docker images
```

Enregistrez la capture dans le dossier `images/` du projet, par exemple sous le nom `docker-images.png`.

Insérez ensuite l'image dans le README :

![Images Docker](./images/docker-images.png)

*Remplacez ce fichier par votre propre capture d'écran pour prouver la bonne construction des images Docker du projet.*
# Présentation et explication du projet

## Fonctionnement global de l'application

L'application est composée de deux services principaux :

- **API Flask** (dossier `api/`) :
    - Fournit des endpoints REST (ex : `/health`, `/hello`).
    - Conteneurisée via un `Dockerfile` dédié.
    - Exposée sur le port 8080 du conteneur.

- **Site statique** (dossier `site/`) :
    - Servi par Nginx, il propose une interface web minimale.
    - Conteneurisé via un `Dockerfile` dédié.
    - Exposé sur le port 80 du conteneur (redirigé sur 8081 côté hôte).

### Orchestration et interaction des services

Chaque service possède son propre fichier `Dockerfile` :
- Le dossier `api/` contient un `Dockerfile` qui définit comment construire l’image de l’API Flask (installation de Python, des dépendances, copie du code, etc.).
- Le dossier `site/` contient un `Dockerfile` qui définit comment construire l’image du site statique (installation de Nginx, copie des fichiers HTML, configuration, etc.).

Le fichier racine `docker-compose.yml` orchestre ces deux services :
- Il indique à Docker Compose de construire chaque image à partir du `Dockerfile` correspondant.
- Il définit les ports à exposer pour chaque service : l’API Flask est accessible sur le port 8080 de la machine hôte, le site statique sur le port 8081.
- Il place les deux conteneurs sur le même réseau interne, ce qui permet au site d’accéder à l’API via le nom du service (par exemple, `http://api:8080/hello`).

Quand vous lancez la commande :

```bash
docker-compose up --build
```

Docker Compose va :
1. Lire le `docker-compose.yml` pour savoir quels services lancer.
2. Construire chaque image à partir de son `Dockerfile` si elle n’existe pas déjà.
3. Créer un réseau interne pour que les conteneurs puissent communiquer facilement.
4. Démarrer les deux conteneurs, chacun avec son propre environnement isolé.
5. Gérer les logs, l’arrêt et le redémarrage des services de façon centralisée.

Ainsi, l’architecture permet de séparer clairement les responsabilités : chaque service est indépendant, mais ils peuvent communiquer grâce au réseau Docker. Cela facilite la maintenance, les tests, et le déploiement sur d’autres environnements (comme Kubernetes, pour lequel des fichiers de configuration sont aussi fournis dans le projet).

Ce dépôt répond au sujet suivant : réaliser une mini application composée de plusieurs services, en utilisant la conteneurisation (Docker) et un orchestrateur (Docker Compose et/ou Kubernetes). Le sujet est libre, et chaque service peut être développé dans le langage de programmation de notre choix. L'objectif principal est de démontrer la maîtrise des technologies de conteneurisation et d'orchestration, plus que la complexité fonctionnelle de l'application.

Dans ce projet, nous avons choisi de :
- Créer une API en Python (Flask) pour exposer des endpoints simples (vérification de santé, message Hello World, etc.)
- Déployer un site statique (Nginx) pour servir une interface utilisateur minimale
- Conteneuriser chaque service avec Docker
- Orchestrer le tout avec Docker Compose (et fournir des fichiers pour Kubernetes)
- Mettre en place des tests unitaires (Pytest) et des tests end-to-end (Jest)
- Automatiser le déploiement via GitHub Actions, avec publication sur Docker Hub et déploiement sur une VM Azure

Le README détaille les étapes pour installer, tester, conteneuriser et déployer l'application, conformément aux attentes du sujet. Des copies d'écran et des preuves de fonctionnement sont également fournies.

Ce projet a été réalisé en autonomie (bonus individuel), et le dépôt contient toutes les informations nécessaires pour la reproduction et l'évaluation.


# Commandes faites pour lancer l'appli 
## par *Cédric HU*

Voici les commandes faites pour installer et déployer l'application du début à la fin :

### Première étape :

- Cloner le projet :
    - git clone https://github.com/Dark01213/petitTp.git
- Se placer dans le dossier du projet :
    - cd petitTp/petittp

### Étape Deux :

- Lancer l'API Flask localement :
    - cd api
    - pip install -r requirements.txt
    - python app.py
- Tester l'API :
    - Aller sur http://localhost:8080/health (doit afficher {"status": "ok"})
    - Aller sur http://localhost:8080/hello (doit afficher Hello World)
- Lancer le site statique :
    - cd ../site
    - Ouvrir index.html dans un navigateur

### Étape Trois : Dockerisation

- Construire l'image Docker de l'API :
    - cd api
    - docker build -t monuserimage/petittp-api:latest .
- Lancer le conteneur :
    - docker run -p 8080:8080 monuserimage/petittp-api:latest
- Construire l'image Docker du site :
    - cd ../site
    - docker build -t monuserimage/petittp-site:latest .
- Lancer le conteneur du site :
    - docker run -p 8081:80 monuserimage/petittp-site:latest
- Lancer les deux avec docker-compose :
    - cd ..
    - docker-compose up --build

### Étape Quatre : Tests

- Lancer les tests unitaires Flask :
    - cd api
    - pip install -r requirements-test.txt
    - pytest
- Lancer les tests E2E avec Jest :
    - cd ../e2e
    - npm ci
    - API_URL=http://localhost:8080 npm test

### Étape Cinq : CI/CD (GitHub Actions)

- À chaque push sur main, la pipeline effectue automatiquement :
    1. Les tests unitaires (pytest)
    2. Les tests E2E (Jest)
    3. Le build et le push de l'image Docker sur Docker Hub
    4. Le déploiement automatique sur la VM Azure via SSH
    5. Un healthcheck sur l'API

- Les identifiants sensibles (Docker Hub, SSH, IP VM) sont stockés dans les secrets GitHub, tous finissant par `image`.

### Étape Six : Déploiement Azure

- Le workflow se connecte à la VM Azure, récupère la dernière image Docker, arrête et supprime l'ancien conteneur, puis lance le nouveau (nom du conteneur : myapp).
- L'application est accessible sur l'IP publique de la VM, port 8080.
- Le déploiement est idempotent : relancer le workflow ne crée pas de doublon.

### Dernière étape :

- Pour vérifier le déploiement, accéder à :
    - http://<IP_VM_AZURE>:8080/health
    - http://<IP_VM_AZURE>:8080/hello

---

## Choix techniques
- Python Flask pour l'API
- Nginx pour le site statique
- Docker & docker-compose pour l'industrialisation
- Pytest pour les tests unitaires, Jest pour les E2E
- GitHub Actions pour la CI/CD
- Secrets GitHub pour la sécurité

---

## Déclenchement du déploiement
- Un simple `git push` sur la branche main déclenche tout le pipeline automatiquement, sans action manuelle.

---

## Preuve de fonctionnement de la VM Azure

Voici une capture d'écran de la VM Azure en cours d'exécution, montrant l'adresse IP publique, la région, la taille et l'état :

![Capture VM Azure](./image.png)

- IP publique : 51.105.240.206
- Système : Linux (ubuntu 24.04)
- Taille : Standard B2ts v2
- Statut : En cours d'exécution
- Création : 15/01/2026

---
