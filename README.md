# naftal-project
Application de gestion des cartes à puce et terminaux de paiement électronique (TPE) pour le réseau NAFTAL.

Architecture
┌─────────────────────────┐
│      Frontend           │
│  (Vanilla JavaScript)   │
│  int.html / *.js / *.css │
└───────────┬─────────────┘
            │ HTTP/JSON
            ▼
┌─────────────────────────┐
│       Backend           │
│    (Node.js/Express)    │
│   server.js + routes    │
└───────────┬─────────────┘
            │ ORM
            ▼
┌─────────────────────────┐
│      PostgreSQL         │
│    (via Prisma)         │
└─────────────────────────┘


Structure du projet
backend/
├── server.js                    # Point d'entrée Express
├── package.json                 # Dépendances Node.js
├── prisma/
│   ├── schema.prisma           # Schéma de base de données
│   ├── dev.db                  # Base SQLite locale (développement)
│   └── migrations/           # Migrations Prisma
├── src/
│   ├── config/
│   │   └── prisma.js           # Singleton Prisma Client
│   ├── controllers/            # Logique métier
│   │   ├── authController.js   # Authentification, utilisateurs
│   │   ├── CarteController.js  # Gestion des cartes
│   │   ├── tpeController.js    # Gestion des TPE
│   │   ├── DechargeController.js # Décharges (transferts)
│   │   ├── ArchiveController.js  # Archivage
│   │   ├── commandeController.js   # Commandes CIB
│   │   ├── stationController.js    # Stations
│   │   ├── structureControllers.js # Structures
│   │   ├── SuiviAnomalieController.js # Suivi anomalies
│   │   ├── exportController.js # Exports
│   │   └── importControllertpe.js  # Imports TPE
│   ├── middlewares/
│   │   ├── auth.js             # JWT + cache utilisateur (60s TTL)
│   │   ├── errorHandler.js     # Gestion centralisée des erreurs
│   │   ├── scopeMiddleware.js  # Contrôle d'accès par périmètre
│   │   └── upload.js           # Multer pour fichiers
│   ├── routes/                 # Définition des endpoints API
│   │   ├── authRoutes.js
│   │   ├── cartes.js
│   │   ├── tpe.js
│   │   ├── dechargeRoutes.js
│   │   ├── structureRoutes.js
│   │   ├── station.js
│   │   ├── SuiviAnomalieRoutes.js
│   │   ├── archiveRoutes.js
│   │   ├── dashboardRoutes.js
│   │   └── rapportRoutes.js
│   └── utils/
│       ├── AppError.js         # Classe d'erreur personnalisée
│       ├── auditLogger.js      # Journalisation des actions
│       └── dechargeNumbering.js # Numérotation des décharges
frontend/
├── int.html                    # Page principale (interface)
├── core.js                     # Fonctions utilitaires, helpers
├── api.js                      # Client API (fetch wrapper)
├── renderers.js                # Rendu des listes/tableaux
├── cards.js                    # Logique cartes (UI)
├── tpe.js                      # Logique TPE (UI)
├── pdf-report.js               # Génération rapports PDF
├── scope.js                    # Contrôle d'accès frontend
├── style.css                   # Styles CSS (dark mode)
└── naftal-logo.png             # Logo NAFTAL
Technologies
Backend
Node.js - Runtime JavaScript côté serveur
Express 5.x - Framework web minimaliste
Prisma - ORM PostgreSQL avec migrations
PostgreSQL - Base de données (production)
SQLite - Base de données (développement)
JWT (jsonwebtoken) - Authentification par token
bcryptjs - Hashage des mots de passe
exceljs / xlsx - Import/export fichiers Excel/CSV
pdfkit - Génération de documents PDF
multer - Upload de fichiers multipart
cors - Gestion des CORS
Frontend
Vanilla JavaScript - Sans framework (ES6+)
Leaflet - Cartographie interactive (wilayas Algérie)
OpenStreetMap - Tiles cartographiques
Inter Font - Typographie
Modèle de données
Principaux modules
Table	Description
structure	DPE, Districts, Agences, Antennes (hiérarchie parent/enfant)
station	Stations de service (liées à une structure, wilaya, géolocalisation)
stock_carte	Cartes physiques en stock
stock_tpe	TPE physiques en stock
circulation_carte	Cartes en circulation (déployées)
circulation_tpe	TPE en service
decharge_carte	Décharges cartes (type 1: envoi, type 2: maintenance, type 3: retour)
decharge_tpe	Décharges TPE
ligne_decharge_*	Lignes de décharge (3 types)
suivi_maintenance_cartes	Dossiers suivi cartes défectueuses
suivi_maintenance_tpe	Dossiers suivi TPE défectueux
utilisateur	Comptes utilisateurs
commande_cib	Commandes de TPE
historique_carte/tpe	Historique des changements d'état
archivee_carte	Archives des cartes expirées
audit_log	Journal d'audit des actions
Rôles utilisateurs
ADMIN_DPE - Administrateur central (accès total, validation utilisateurs)
CONSULTANT_DPE - Auditeur central (lecture seule)
MEMBRE_DISTRICT - Membre district (gestion agences/antennes rattachées)
CONSULTANT_DISTRICT - Auditeur district (lecture seule)
MEMBRE_AGENCE - Membre agence
CONSULTANT_AGENCE - Auditeur agence
MEMBRE_ANTENNE - Membre antenne
CONSULTANT_ANTENNE - Auditeur antenne
Endpoints API
Authentification (/api/auth)
Méthode	Endpoint	Description
POST	/login	Connexion utilisateur
POST	/register	Création utilisateur
PUT	/validate/:id	Validation par ADMIN_DPE
DELETE	/delete/:id	Suppression par ADMIN_DPE
POST	/forgot-password	Demande réinitialisation
GET	/users	Liste utilisateurs (ADMIN_DPE/CONSULTANT_DPE)
GET	/audit	Journal d'audit
Cartes (/api/cartes)
Méthode	Endpoint	Description
GET	/stock	Cartes en stock
GET	/circulation	Cartes en circulation
POST	/import	Import CSV/Excel
PUT	/:id	Modifier carte
PUT	/:id/etat	Changer état
POST	/:id/renouveler	Renouveler carte
POST	/:id/porteur	Assigner porteur
TPE (/api/tpe)
Méthode	Endpoint	Description
GET	/stock	TPE en stock
GET	/parc	TPE en service
GET	/maintenance	TPE en maintenance
POST	/import	Import fichier
POST	/transfert/type1-3	Décharges
POST	/:id/suivi	Ouvrir suivi
PUT	/suivi	Modifier suivi
Décharges (/api/decharges)
Méthode	Endpoint	Description
POST	/type1	Décharge envoi initial
POST	/type2	Décharge maintenance
POST	/type3	Décharge retour
GET	/liste	Liste des décharges
PUT	/:numero/accuse-reception	Accusé réception
Installation
Prérequis
Node.js >= 18.x
PostgreSQL >= 14.x (ou SQLite pour dev)
npm ou yarn
Backend
cd backend
npm install
cp .env.example .env
# Éditer .env avec DATABASE_URL et JWT_SECRET
npx prisma migrate dev
npm start
Frontend
Le frontend est statique, il suffit d'ouvrir frontend/int.html dans un navigateur ou de le servir via un serveur web simple.

Variables d'environnement
DATABASE_URL="postgresql://user:pass@localhost:5432/naftal?schema=public"
DIRECT_URL="postgresql://user:pass@localhost:5432/naftal"
JWT_SECRET="votre_secret_jwt_ici"
PORT=8081
Fonctionnalités principales
Gestion des stocks - Suivi cartes et TPE par structure
Circulation - Cartes/TPE déployés avec état d'expiration automatique
Décharges - Workflow type 1/2/3 pour transferts et maintenance
Suivi maintenance - Dossiers anomalies avec traçabilité complète
Commandes CIB - Commande de TPE avec workflow validation
Archivage - Cartes expirées automatiquement archivées
Audit - Journalisation de toutes les actions
Cartographie - Visualisation des stations sur carte Algérie
Sécurité
Authentification JWT avec expiration 24h
Hashage bcrypt des mots de passe (10 rounds)
Contrôle d'accès basé sur le rôle et la hiérarchie structurelle
Cache utilisateur en mémoire (invalidé après modifications)
CORS configuré pour le frontend
