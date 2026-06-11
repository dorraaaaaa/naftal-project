# naftal-project
📁 Structure du ProjetPlaintextbackend/
├── server.js                    # Point d'entrée Express
├── package.json                 # Dépendances Node.js
├── prisma/
│   ├── schema.prisma           # Schéma de base de données
│   ├── dev.db                  # Base SQLite locale (développement)
│   └── migrations/             # Migrations Prisma
└── src/
    ├── config/
    │   └── prisma.js           # Singleton Prisma Client
    ├── controllers/            # Logique métier
    │   ├── authController.js   # Authentification, utilisateurs
    │   ├── CarteController.js  # Gestion des cartes
    │   ├── tpeController.js    # Gestion des TPE
    │   ├── DechargeController.js # Décharges (transferts)
    │   ├── ArchiveController.js  # Archivage
    │   ├── commandeController.js   # Commandes CIB
    │   ├── stationController.js    # Stations
    │   ├── structureControllers.js # Structures
    │   ├── SuiviAnomalieController.js # Suivi anomalies
    │   ├── exportController.js # Exports
    │   └── importControllertpe.js  # Imports TPE
    ├── middlewares/
    │   ├── auth.js             # JWT + cache utilisateur (60s TTL)
    │   ├── errorHandler.js     # Gestion centralisée des erreurs
    │   ├── scopeMiddleware.js  # Contrôle d'accès par périmètre
    │   └── upload.js           # Multer pour fichiers
    ├── routes/                 # Définition des endpoints API
    │   ├── authRoutes.js
    │   ├── cartes.js
    │   ├── tpe.js
    │   ├── dechargeRoutes.js
    │   ├── structureRoutes.js
    │   ├── station.js
    │   ├── SuiviAnomalieRoutes.js
    │   ├── archiveRoutes.js
    │   ├── dashboardRoutes.js
    │   └── rapportRoutes.js
    └── utils/
        ├── AppError.js         # Classe d'erreur personnalisée
        ├── auditLogger.js      # Journalisation des actions
        └── dechargeNumbering.js # Numérotation des décharges

frontend/
├── int.html                    # Page principale (interface)
├── core.js                     # Fonctions utilitaires, helpers
├── api.js                      # Client API (fetch wrapper)
├── renderers.js                # Rendu des listes/tableaux
├── cards.js                    # Logique cartes (UI)
├── tpe.js                      # Logique TPE (UI)
├── pdf-report.js               # Génération rapports PDF
├── scope.js                    # Contrôle d'accès frontend
├── style.css                   # Styles CSS (dark mode pris en charge)
└── naftal-logo.png             # Logo NAFTAL
🛠️ Technologies UtiliséesBackendNode.js — Runtime JavaScript côté serveurExpress 5.x — Framework web minimaliste et rapidePrisma — ORM puissant pour PostgreSQL & SQLite avec gestion des migrationsPostgreSQL — Base de données relationnelle robuste (Production)SQLite — Base de données légère pour le développement localJWT (jsonwebtoken) — Gestion de l'authentification sécurisée par tokenbcryptjs — Hachage sécurisé des mots de passeexceljs / xlsx — Moteur d'import et d'export des fichiers Excel/CSVpdfkit — Génération dynamique de documents et rapports PDFmulter — Gestion des uploads de fichiers multipartcors — Sécurisation et gestion des partages de ressources cross-originFrontendVanilla JavaScript — Développement pur sans framework (ES6+) pour une performance optimaleLeaflet — Cartographie interactive pour la visualisation des wilayas et stations en AlgérieOpenStreetMap — Fournisseur de fonds de carte (Tiles)Inter Font — Typographie moderne et lisible📊 Modèle de DonnéesNom de la TableDescriptionstructureHiérarchie organisationnelle parent/enfant (DPE, Districts, Agences, Antennes)stationStations de service (liées à une structure, wilaya, géolocalisation)stock_carteCartes physiques actuellement en stockstock_tpeTPE physiques actuellement en stockcirculation_carteCartes déployées et actuellement en circulationcirculation_tpeTPE déployés et actuellement en servicedecharge_carteDocuments de décharge cartes (Type 1: Envoi, Type 2: Maintenance, Type 3: Retour)decharge_tpeDocuments de décharge TPE (Types 1, 2, 3)ligne_decharge_*Lignes de détails associées aux décharges (déclinées par type)suivi_maintenance_cartesSuivi et cycle de vie des cartes signalées défectueusessuivi_maintenance_tpeSuivi et cycle de vie des TPE signalés défectueuxutilisateurGestion des comptes utilisateurs et profilscommande_cibCommandes de nouveaux TPE avec processus de validation internehistorique_carte / tpeTraçabilité complète des changements d'état du matérielarchivee_carteTable d'archivage automatique des cartes expiréesaudit_logRegistre (journal) d'audit immuable retraçant toutes les actions utilisateurs👥 Rôles et Périmètres UtilisateursL'application implémente un contrôle d'accès strict basé sur le rôle et la structure de rattachement :ADMIN_DPE — Administrateur central. Accès total sur tout le système et validation des nouveaux comptes.CONSULTANT_DPE — Auditeur au niveau central. Accès complet en lecture seule.MEMBRE_DISTRICT — Gestionnaire au niveau District. Gère les agences et antennes rattachées à son district.CONSULTANT_DISTRICT — Auditeur de District. Lecture seule sur son périmètre géopolitique.MEMBRE_AGENCE / CONSULTANT_AGENCE — Opérateur ou auditeur au niveau de l'Agence locale.MEMBRE_ANTENNE / CONSULTANT_ANTENNE — Opérateur ou auditeur au niveau de l'Antenne.🔌 Endpoints API🔐 Authentification & Administration (/api/auth)MéthodeEndpointDescriptionPOST/loginConnexion de l'utilisateur et génération du token JWTPOST/registerDemande d'inscription (création de compte)PUT/validate/:idValidation d'un compte utilisateur (Réservé ADMIN_DPE)DELETE/delete/:idSuppression définitive d'un compte (Réservé ADMIN_DPE)POST/forgot-passwordDemande de réinitialisation de mot de passe oubliéGET/usersListe des utilisateurs (ADMIN_DPE & CONSULTANT_DPE uniquement)GET/auditConsultation du journal d'audit général💳 Gestion des Cartes (/api/cartes)MéthodeEndpointDescriptionGET/stockListe des cartes physiques en stockGET/circulationListe des cartes actives en circulationPOST/importImportation en masse via un fichier CSV ou ExcelPUT/:idModification des informations d'une cartePUT/:id/etatChangement d'état d'une carte (Bloquée, Perdue, Active, etc.)POST/:id/renouvelerLancement de la procédure de renouvellement d'une cartePOST/:id/porteurAssignation ou changement de porteur de carte📱 Gestion des TPE (/api/tpe)MéthodeEndpointDescriptionGET/stockInventaire des TPE disponibles en stockGET/parcListe du parc des TPE en cours d'exploitationGET/maintenanceListe des TPE envoyés ou en attente de maintenancePOST/importImportation groupée de matériels TPE par fichierPOST/transfert/type1-3Génération et traitement des décharges de transfert (Types 1, 2, 3)POST/:id/suiviOuverture d'un ticket de suivi d'anomalie sur un TPEPUT/suiviMise à jour de l'état d'avancement d'un dossier de maintenance📄 Décharges & Bons de Transfert (/api/decharges)MéthodeEndpointDescriptionPOST/type1Création d'une décharge d'envoi initial de matérielPOST/type2Création d'une décharge pour mise en maintenancePOST/type3Création d'une décharge de retour de matérielGET/listeHistorique et liste de toutes les décharges émises/reçuesPUT/:numero/accuse-receptionEnregistrement de l'accusé de réception d'un transfert🚀 Installation & ConfigurationPrérequisNode.js >= 18.xPostgreSQL >= 14.x (ou SQLite pour l'environnement de dev local)npm ou yarnConfiguration du BackendNaviguez dans le dossier backend :Bashcd backend
Installez les dépendances :Bashnpm install
Configurez l'environnement :Bashcp .env.example .env
Éditez le fichier .env fraîchement créé pour y configurer vos accès de base de données (DATABASE_URL) ainsi que votre clé secrète JWT (JWT_SECRET).Exécutez les migrations Prisma pour initialiser la base de données :Bashnpx prisma migrate dev
Lancez le serveur d'application :Bashnpm start
Lancement du FrontendLe frontend est conçu en architecture monolithique statique (Vanilla JavaScript). Il ne nécessite aucune compilation :Ouvrez simplement le fichier frontend/int.html dans le navigateur de votre choix, ouServez le dossier frontend/ via un serveur HTTP léger (ex: serve, http-server ou Nginx).⚙️ Variables d'Environnement (.env)Exemple de configuration type pour le fichier de configuration backend :Extrait de code# Connexion principale à la base de données PostgreSQL
DATABASE_URL="postgresql://user:pass@localhost:5432/naftal?schema=public"

# Requis par Prisma pour certaines fonctionnalités de migration directe
DIRECT_URL="postgresql://user:pass@localhost:5432/naftal"

# Clé secrète robuste pour la signature des jetons de session
JWT_SECRET="votre_secret_jwt_ici_tres_securise"

# Port d'écoute du serveur Express
PORT=8081
🌟 Fonctionnalités PrincipalesGestion rigoureuse des stocks : Visibilité complète des stocks de cartes et de TPE ventilés par niveau de structure (DPE, District, Agence, Antenne).Suivi de la circulation : Traçabilité en temps réel du cycle de vie du matériel déployé sur le terrain avec détection et archivage automatique en cas d'expiration.Workflow de décharges : Gestion formalisée des transferts physiques de matériel via 3 types de décharges avec signature électronique et accusé de réception intégré.Maintenance & Anomalies : Suivi rigoureux des dysfonctionnements, du diagnostic initial jusqu'au retour à l'état fonctionnel ou à la réforme.Gestion des Commandes CIB : Processus d'approvisionnement encadré avec validation hiérarchique à plusieurs niveaux.Génération de documents : Export instantané au format Excel et génération native de rapports officiels au format PDF via pdfkit.Cartographie Interactive : Module d'aide à la décision affichant la géolocalisation des stations-service NAFTAL à l'aide de Leaflet.Journalisation d'audit : Système d'historisation immuable qui enregistre l'auteur, la date et la nature de chaque action sensible pour parer à toute anomalie.🔒 Sécurité et Bonnes PratiquesAuthentification stateless : Sécurisée par des jetons JWT (JSON Web Tokens) dotés d'une durée de validité limitée à 24 heures.Protection des mots de passe : Hachage fort réalisé côté serveur via l'algorithme de chiffrement bcryptjs (configuré à 10 rounds de sel).Sécurité par Périmètre (Scope) : Un middleware inspecte chaque requête entrante pour s'assurer qu'un utilisateur d'une agence ou d'une antenne donnée ne puisse jamais modifier ou lire des données appartenant à une autre entité structurelle.Optimisation des performances : Mise en place d'un mécanisme de cache mémoire d'une durée de vie (TTL) de 60 secondes pour éviter les requêtes redondantes sur le profil de l'utilisateur. Le cache est instantanément invalidé lors de toute modification de données.CORS Contrôlés : Restrictions d'accès HTTP configurées pour accepter uniquement les requêtes provenant des origines et domaines frontend autorisés."""
