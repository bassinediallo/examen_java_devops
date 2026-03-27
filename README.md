# 🏫 École Microservices — Projet Java & DevOps

> **Auteur :** Bassine Diallo | **GitHub :** [@bassinediallo](https://github.com/bassinediallo) | **DockerHub :** [bassine20](https://hub.docker.com/u/bassine20)  
> **Professeur :** Ngor SECK | 

---

## 📌 Présentation

Ce projet est une architecture **microservices** développée dans le cadre d'un examen combinant Java et DevOps. Il simule un système complet de gestion d'inscriptions à des cours dans une école, avec **3 microservices indépendants** qui communiquent entre eux de manière synchrone (OpenFeign) et asynchrone (Kafka).

---

## 🏗️ Architecture globale

```
┌──────────────────────────────────────────────────────────────────────┐
│                       ARCHITECTURE MICROSERVICES                     │
├───────────────────┬───────────────────┬──────────────────────────────┤
│  produit-service  │  commande-service │      paiement-service        │
│    Port 8082      │    Port 8083      │        Port 8084             │
│                   │                   │                              │
│  Gestion cours    │  Inscriptions     │  Paiements automatiques      │
│  MySQL + Redis    │  MySQL + Redis    │  MySQL + Redis               │
│                   │  Kafka Producer   │  Kafka Consumer              │
└───────────────────┴─────────┬─────────┴──────────────────────────────┘
                              │
                 ┌────────────┴────────────┐
                 │ 🔵 SYNC (OpenFeign)     │ 🟠 ASYNC (Kafka)
                 │ commande → produit      │ commande → paiement
                 │ vérif + diminution      │ création paiement auto
                 │ stock                   │
                 └─────────────────────────┘
```

---

## 🔄 CI/CD — GitHub Actions

### Configuration des secrets DockerHub

Pour chaque repository GitHub, nous avons configuré deux secrets permettant au pipeline de publier automatiquement les images Docker sur DockerHub.

**produit-service — Secret DOCKERHUB_USERNAME :**

![Configuration secret DOCKERHUB_USERNAME pour produit-service](captures/Capture.PNG)

**produit-service — Secret DOCKERHUB_TOKEN :**

![Configuration secret DOCKERHUB_TOKEN pour produit-service](captures/Capture1.PNG)

**Secrets configurés avec succès :**

![Secrets GitHub configurés](captures/Capture2.PNG)

### Pipeline CI/CD en action

À chaque `git push`, GitHub Actions déclenche automatiquement le pipeline `ci-cd.yml` qui compile le code Java avec Maven, construit l'image Docker et la publie sur DockerHub.

**Pipeline produit-service — ✅ Success (1m 40s) :**

![Pipeline CI/CD produit-service Success](captures/Capture3.PNG)

**commande-service — Secret DOCKERHUB_USERNAME :**

![Configuration secret commande-service](captures/Capture4.PNG)

**commande-service — Secret DOCKERHUB_TOKEN :**

![Configuration token commande-service](captures/Capture5.PNG)

**Pipeline commande-service — ✅ Success (1m 15s) :**

![Pipeline CI/CD commande-service Success](captures/Capture6.PNG)

**paiement-service — Secrets configurés :**

![Secrets paiement-service configurés](captures/Capture7.PNG)

**Pipeline paiement-service — ✅ Success (1m 24s) :**

![Pipeline CI/CD paiement-service Success](captures/Capture8.PNG)

### Images publiées sur DockerHub

Les 3 images sont disponibles publiquement sur DockerHub sous le namespace `bassine20` :

![Images sur DockerHub - bassine20](captures/Capture9.PNG)

```
bassine20/produit-service:latest
bassine20/commande-service:latest
bassine20/paiement-service:latest
```

---

## 🚀 Déploiement — Docker Compose

### Déploiement via GitHub Codespaces (paiement-service)

Le projet peut être déployé directement depuis GitHub Codespaces. Ici on voit le `docker-compose up --build` en cours d'exécution pour le paiement-service dans un environnement cloud.

![Déploiement paiement-service dans GitHub Codespaces](captures/Capture10.PNG)

### Déploiement produit-service dans Codespaces

Le produit-service démarre avec succès sur le port 8082 dans GitHub Codespaces :

![produit-service démarré dans Codespaces](captures/Capture11.PNG)

### Déploiement local — Docker Compose en ligne de commande

Construction et téléchargement des images Docker pour le produit-service en local (Windows) :

![docker-compose up --build produit-service local](captures/Capture12.PNG)

### Démarrage de Spring Boot

Le service Spring Boot démarre, initialise les repositories JPA et Redis, et est prêt à accepter les connexions :

![Démarrage Spring Boot produit-service](captures/Capture13.PNG)

---

## 🔐 Sécurité — JWT (JSON Web Token)

Chaque microservice implémente sa propre sécurité JWT avec Spring Security. Toutes les routes (sauf `/api/auth/**` et `/swagger-ui/**`) nécessitent un token Bearer valide.

### Étape 1 — Register (créer un compte)

Création d'un compte administrateur sur le produit-service via Swagger UI :

![Register - création compte admin](captures/Capture14.PNG)

**Réponse 201 — Compte créé + token JWT retourné :**

![Register 201 - Token JWT retourné](captures/Capture15.PNG)

### Étape 2 — Login (se connecter)

Connexion avec les identifiants pour obtenir un nouveau token JWT :

![Login - connexion avec email et password](captures/Capture16.PNG)

**Réponse 200 — Token JWT valide retourné :**

![Login 200 - Token JWT valide](captures/Capture17.PNG)

### Étape 3 — Authorize dans Swagger

Après le login, copier le token et cliquer sur le bouton 🔒 **Authorize** dans Swagger pour authentifier toutes les requêtes suivantes :

![Authorize - coller le token Bearer dans Swagger](captures/Capture18.PNG)

---

## 📦 produit-service (Port 8082)

### Créer un cours

Création d'un cours "Algorithmique" avec 30 places disponibles, niveau M2, enseignant Prof. Diallo :

![Créer un produit - formulaire Swagger](captures/Capture19.PNG)

**Réponse 201 — Cours créé avec succès (id=1, stock=30) :**

![Créer produit 201 - Cours Algorithmique créé](captures/Capture20.PNG)

---

## 📦 commande-service (Port 8083)

### Architecture et démarrage

Le commande-service démarre avec Spring Boot 3.2.3, initialise les repositories JPA et Redis :

![Démarrage commande-service Spring Boot](captures/Capture21.PNG)

### Passer une commande (Inscription)

Via Swagger UI du commande-service, on passe une commande d'inscription au cours Algorithmique (produitId=1, quantité=2) :

![POST /api/commandes - passer une commande](captures/Capture22.PNG)

**Réponse 201 — Commande créée avec statut CONFIRMEE :**

À la création de la commande, deux choses se passent automatiquement :
- 🔵 **Sync (Feign)** : appel au produit-service pour diminuer le stock de 30 → 28
- 🟠 **Async (Kafka)** : envoi d'un message sur `commande-topic` → paiement-service crée le paiement

![Commande créée 201 - statut CONFIRMEE](captures/Capture23.PNG)

### Consulter une commande

Récupération de la commande par ID pour vérifier ses détails :

![GET /api/commandes/1 - détails commande](captures/Capture24.PNG)

---

## 📦 paiement-service (Port 8084)

### Kafka Consumer — Paiement automatique

Dans les logs du paiement-service, on voit clairement le message Kafka reçu et le paiement créé automatiquement en base de données sans aucune intervention manuelle :

```
📥 Message Kafka reçu — commandeId: 3, produit: Algorithmique, etudiantId: 1
✅ Paiement créé en attente pour commandeId: 3
```

![Logs Kafka Consumer - paiement créé automatiquement](captures/Capture25.PNG)

### Consulter les paiements d'un étudiant

Via Swagger UI, on consulte tous les paiements de l'étudiant (etudiantId=1). Le paiement a été créé automatiquement par Kafka avec le statut **EN_ATTENTE** :

![GET /api/paiements/etudiant/1 - paiements de l'étudiant](captures/Capture26.PNG)

**Liste complète des paiements — statut EN_ATTENTE :**

On peut voir 2 paiements créés automatiquement par le Kafka Consumer, avec les détails complets (commandeId, produitId, montant, datePaiement) :

![Liste paiements - EN_ATTENTE](captures/Capture27.PNG)

### Effectuer un paiement

En appelant `PUT /api/paiements/{id}/payer`, le statut passe automatiquement de **EN_ATTENTE** à **PAYE** :

![PUT /api/paiements/1/payer - statut PAYE](captures/Capture28.PNG)

---

## 🐳 Docker Desktop — Les 3 services en production

Les 3 microservices tournent simultanément dans Docker Desktop avec une utilisation CPU et mémoire stable (2.3GB / 3.62GB) :

![Docker Desktop - 3 services running](captures/Capture29.PNG)

---

## 🧪 Flux de test complet

Voici le scénario complet pour démontrer le fonctionnement de l'architecture :

```
1️⃣  produit-service  (8082) → Register → Login → Authorize
                              → POST /api/produits
                              → ✅ Cours "Algorithmique" créé (stock=30)

2️⃣  commande-service (8083) → Register → Login → Authorize
                              → POST /api/commandes (produitId=1, quantité=2)
                              → ✅ Commande CONFIRMEE
                              → 🔵 Feign → produit-service : stock 30 → 28
                              → 🟠 Kafka → paiement-service : paiement créé

3️⃣  paiement-service (8084) → Register → Login → Authorize
                              → GET /api/paiements/etudiant/1
                              → ✅ Paiement EN_ATTENTE créé automatiquement !
                              → PUT /api/paiements/{id}/payer
                              → ✅ Statut → PAYE
```

---

## ⚙️ Technologies utilisées

| Technologie | Version | Usage |
|-------------|---------|-------|
| Java | 17 | Langage principal |
| Spring Boot | 3.2.3 | Framework microservices |
| Spring Security + JWT | 0.11.5 | Authentification |
| Spring Data JPA | 6.4 | Persistance |
| Spring Data Redis | 3.2.3 | Cache |
| Spring Kafka | 3.2.3 | Messaging asynchrone |
| Spring Cloud OpenFeign | 2023.0.0 | Communication synchrone |
| MapStruct | 1.5.5 | Mapping DTO ↔ Entity |
| Lombok | 1.18.30 | Réduction boilerplate |
| Springdoc OpenAPI | 2.3.0 | Documentation Swagger |
| Spring AOP | 6.1.4 | Logs automatiques |
| MySQL | 8.0 | Base de données |
| Redis | 7.0 | Cache en mémoire |
| Apache Kafka | 7.4.0 | Message broker |
| Zookeeper | 7.4.0 | Coordination Kafka |
| Docker + Compose | Latest | Conteneurisation |
| GitHub Actions | — | CI/CD automatisé |
| DockerHub | — | Registry images |

---

## 📁 Structure du projet

```
{service}/
├── src/main/java/com/groupeisi/{service}/
│   ├── entities/                    # Entités JPA
│   ├── dto/                         # Data Transfer Objects
│   ├── mapper/                      # MapStruct (DTO ↔ Entity)
│   ├── repository/                  # Interfaces JPA Repository
│   ├── service/                     # Logique métier + AuthService
│   ├── controller/                  # REST Controllers + AuthController
│   ├── config/
│   │   ├── SecurityConfig.java      # Spring Security
│   │   ├── RedisConfig.java         # Cache Redis
│   │   ├── SwaggerConfig.java       # OpenAPI
│   │   ├── LoggingAspect.java       # Logs AOP
│   │   └── UserDetailsServiceImpl.java
│   ├── security/
│   │   ├── JwtService.java
│   │   └── JwtAuthFilter.java
│   ├── exception/
│   │   ├── ResourceNotFoundException.java
│   │   └── GlobalExceptionHandler.java
│   └── kafka/                       # Producer / Consumer
├── src/main/resources/
│   ├── application.yml
│   └── log4j2.xml
├── Dockerfile
├── compose.yml
├── .github/workflows/ci-cd.yml
└── pom.xml
```

---

## 🚀 Lancer le projet

```bash
# Terminal 1 — produit-service (lancer en premier)
cd produit-service
docker-compose up --build
# Swagger : http://localhost:8082/swagger-ui/index.html

# Terminal 2 — commande-service
cd commande-service
docker-compose up --build
# Swagger : http://localhost:8083/swagger-ui/index.html

# Terminal 3 — paiement-service
cd paiement-service
docker-compose up --build
# Swagger : http://localhost:8084/swagger-ui/index.html
```

---

## 🔗 Liens

| Ressource | URL |
|-----------|-----|
| GitHub produit-service | https://github.com/bassinediallo/produit-service |
| GitHub commande-service | https://github.com/bassinediallo/commande-service |
| GitHub paiement-service | https://github.com/bassinediallo/paiement-service |
| DockerHub | https://hub.docker.com/u/bassine20 |

---

## 👨‍💻 Auteur

**Bassine Diallo** 
Groupe ISI — Dakar, Sénégal


