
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

## 🔌 API Principales

*   **Auth :** `/api/auth` (Login, Register, Audit...)
*   **Cartes :** `/api/cartes` (Stock, Circulation, Import...)
*   **TPE :** `/api/tpe` (Parc, Maintenance, Transferts...)
*   **Décharges :** `/api/decharges` (Génération et suivi des bons)
