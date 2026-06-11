
# ⛽ NAFTAL - Gestion de paiement - Cartes NAFTALCARD et TPE

Une application complète pour la gestion, le suivi et la maintenance des cartes et des Terminaux de Paiement Électronique (TPE) au sein du réseau NAFTAL.

- (ce projet a été réalisé pour notre pfe -2026)
---

##  Architecture

Le projet est divisé en deux parties principales :
*   **Frontend :** Interface utilisateur en Vanilla JavaScript.
*   **Backend :** API RESTful en Node.js/Express, connectée à une base de données PostgreSQL via Prisma.

```mermaid
graph TD
    A[Frontend: Vanilla JS, HTML, CSS] -->|HTTP/JSON| B(Backend: Node.js / Express)
    B -->|Prisma ORM| C[(PostgreSQL)]
```

---

## 📁 Structure du Projet

### Backend (`/backend`)
Point d'entrée : `server.js`
*  `server.js` :  Point d'entrée Express
*  `package.json` : Dépendances Node.js
*   `prisma/` : Schéma de base de données (`schema.prisma`) et migrations.
*   `src/config/` : Configuration (ex: instance Prisma).
*   `src/controllers/` : Logique métier (Auth, Cartes, TPE, Décharges, etc.).
*   `src/middlewares/` : Sécurité et validation (Auth JWT, scopes, upload Multer, gestion des erreurs).
*   `src/routes/` : Définition des points de terminaison de l'API.
*   `src/utils/` : Utilitaires (journalisation, numérotation, etc.).

### Frontend (`/frontend`)
Point d'entrée : `int.html`
*   `api.js` : Client API (requêtes fetch).
*   `core.js`, `renderers.js` : Fonctions utilitaires et affichage dynamique.
*   `cards.js`, `tpe.js` : Logique métier de l'interface.
*   `pdf-report.js` : Génération de rapports.
*   `scope.js` : Gestion des droits d'accès côté client.
*   `int.html` : Page principale (interface)
*   `renderers.js` : Rendu des listes/tableaux
*    `tpe.js` : Logique TPE (UI)
---

## 🛠️ Technologies

| Catégorie | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express 5.x, Prisma, JWT, bcryptjs, exceljs, pdfkit, multer |
| **Base de données** | PostgreSQL (Production)/supabase , SQLite (Développement local) |
| **Frontend** | HTML, CSS, Vanilla JavaScript (ES6+), Leaflet (Cartographie), OpenStreetMap |

---

## ✨ Fonctionnalités Principales

* **Gestion des stocks :** Suivi en temps réel des stocks de cartes et de TPE par structure.
* **Circulation :** Suivi du matériel déployé sur le terrain avec gestion automatique des états d'expiration.
* **Décharges :** Workflow formalisé (workflows types 1, 2 et 3) pour l'encadrement des transferts et de la maintenance.
* **Suivi maintenance :** Gestion complète des dossiers d'anomalies avec traçabilité de bout en bout.
* **Commandes CIB :** Tunnel de commande de TPE soumis à un circuit de validation interne.
* **Archivage :** Processus d'archivage automatique pour les cartes arrivées à expiration.
* **Audit :** Journalisation immuable de l'intégralité des actions menées sur l'application.
* **Cartographie :** Visualisation géographique interactive des stations-service sur une carte de l'Algérie.

---

## 🔒 Sécurité & Optimisation

* **Authentification :** Sécurisée par jetons JWT (JSON Web Tokens) avec une durée de validité de 24 heures.
* **Chiffrement :** Hachage robuste des mots de passe en base de données via `bcryptjs` (10 rounds de sel).
* **Contrôle d'accès :** Restriction stricte des privilèges basée sur le rôle de l'utilisateur et son positionnement dans la hiérarchie structurelle.
* **Performance :** Cache utilisateur géré en mémoire (TTL de 60 secondes, invalidé instantanément lors de modifications) pour limiter les requêtes redondantes.
* **Protection CORS :** Configuration rigoureuse des partages de ressources HTTP restreinte au domaine du frontend.

---

## 👥 Rôles et Autorisations

L'accès est géré selon une hiérarchie stricte (DPE > District > Agence > Antenne) :
*   **ADMIN_DPE** : Accès total.
*   **CONSULTANT_DPE / DISTRICT / AGENCE / ANTENNE** : Lecture seule selon le niveau.
*   **MEMBRE_DISTRICT / AGENCE / ANTENNE** : Gestion sur leur périmètre spécifique.

---

## 🚀 Installation & Lancement

### 1. Prérequis
* Node.js (v18+)
* PostgreSQL (v14+)

### 2. Backend
```bash
cd backend
npm install
cp .env.example .env
# Configurez DATABASE_URL et JWT_SECRET dans le fichier .env
npx prisma migrate dev
npm start
```

### 3. Frontend
Ouvrez simplement le fichier `frontend/int.html` dans votre navigateur ou utilisez un serveur local (ex: Live Server).

---

## 🔌 Endpoints API

### Authentification (`/api/auth`)

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/login` | Connexion utilisateur |
| `POST` | `/register` | Création utilisateur |
| `PUT` | `/validate/:id` | Validation par ADMIN_DPE |
| `DELETE` | `/delete/:id` | Suppression par ADMIN_DPE |
| `POST` | `/forgot-password` | Demande réinitialisation |
| `GET` | `/users` | Liste utilisateurs (ADMIN_DPE/CONSULTANT_DPE) |
| `GET` | `/audit` | Journal d'audit |

### Cartes (`/api/cartes`)

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/stock` | Cartes en stock |
| `GET` | `/circulation` | Cartes en circulation |
| `POST` | `/import` | Import CSV/Excel |
| `PUT` | `/:id` | Modifier carte |
| `PUT` | `/:id/etat` | Changer état |
| `POST` | `/:id/renouveler` | Renouveler carte |
| `POST` | `/:id/porteur` | Assigner porteur |

###  TPE (`/api/tpe`)

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/stock` | TPE en stock |
| `GET` | `/parc` | TPE en service |
| `GET` | `/maintenance` | TPE en maintenance |
| `POST` | `/import` | Import fichier |
| `POST` | `/transfert/type1-3` | Décharges |
| `POST` | `/:id/suivi` | Ouvrir suivi |
| `PUT` | `/suivi` | Modifier suivi |

###  Décharges (`/api/decharges`)

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/type1` | Décharge envoi initial |
| `POST` | `/type2` | Décharge maintenance |
| `POST` | `/type3` | Décharge retour |
| `GET` | `/liste` | Liste des décharges |
| `PUT` | `/:numero/accuse-reception` | Accusé réception |

---


