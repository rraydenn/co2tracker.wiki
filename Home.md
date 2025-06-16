# Sujet: site grand public géré par des experts
Bienvenue sur la page principale du Wiki du projet CO2 Tracker !
### [Équipe](equipe)

### Prochaines réunions: 
\
### Outils
- Développement : VSCode
- Front: VueJS (en typescript), leaflet, ORS, nominatim, overpass
- Back: AdonisJS, PostgreSQL

### [UX](UX)

### Architecture
Client web:
```
frontend/
├── .env.development         # Variables d'environnement pour le développement
├── .env.example             # Modèle d'exemple pour les variables d'environnement
├── .gitignore
├── index.html               # Point d'entrée HTML principal
├── package.json             # Dépendances du projet
├── README.md
├── tsconfig.json            # Configuration TypeScript
├── vite.config.ts           # Configuration de Vite
└── src/
    ├── App.vue              # Composant racine Vue
    ├── main.ts              # Point d'entrée de l'application
    ├── shims-vue.d.ts       # Déclarations TypeScript pour Vue
    ├── style.css            # Styles globaux
    ├── assets/              # Ressources statiques
    │   └── vue.svg          # Logo de Vue
    ├── components/          # Composants UI réutilisables
    │   ├── forms/           # Composants de formulaire
    │   │   └── LoginForm.vue # Formulaire d'authentification
    │   └── results/         # Composants d'affichage des résultats
    │       ├── CO2Stats.vue  # Affichage des statistiques de CO2
    │       ├── Comparisons.vue # Comparaisons ludiques de CO2
    │       ├── ProfileHeader.vue # En-tête de profil utilisateur
    │       └── TripHistory.vue # Historique des trajets
    ├── router/              # Configuration du routeur
    │   └── index.ts         # Définition des routes
    ├── services/            # Modules de services et d’API
    │   ├── co2.ts           # Service de calcul de CO2
    │   ├── geocoding.ts     # Service de géocodage
    │   ├── map.ts           # Service de gestion de carte
    │   └── routing.ts       # Service de calcul d’itinéraire
    ├── stores/              # Stores Pinia
    │   ├── account.ts       # Store du compte utilisateur
    │   ├── auth.ts          # Store d’authentification
    │   └── trip.ts          # Store de planification des trajets
    ├── styles/              # Feuilles de styles
    │   ├── animations.css   # Animations CSS
    │   ├── main.css         # Styles principaux
    │   └── variables.css    # Variables CSS
    ├── types/               # Définitions de types TypeScript
    │   ├── map.ts           # Types liés à la carte
    │   ├── trip.ts          # Types liés aux trajets
    │   └── user.ts          # Types liés aux utilisateurs
    ├── utils/               # Fonctions utilitaires
    │   ├── formatters.ts    # Formateurs de données
    │   └── logger.ts        # Utilitaire de journalisation
    └── views/               # Composants de pages liées aux routes
        ├── AccountPage.vue  # Page du compte utilisateur
        ├── HomePage.vue     # Page d'accueil (suivi du CO2)
        ├── InfoPage.vue     # Page d'information
        ├── LoginPage.vue    # Page de connexion
        └── RegisterPage.vue # Page d'inscription

```
Côté serveur:
```
api/
├── .env.development         # Variables d'environnement pour le développement
├── .env.example             # Modèle d'exemple pour les variables d'environnement
├── .gitignore
├── ace.js                   # Point d'entrée du CLI AdonisJS
├── adonisrc.ts              # Configuration d'AdonisJS
├── eslint.config.js         # Configuration ESLint
├── package.json             # Dépendances du projet
├── README.md
├── tsconfig.json            # Configuration TypeScript
├── tsconfig.sonar.json      # Configuration TypeScript pour SonarQube
├── app/                     # Code source de l'application
│   ├── controllers/         # Contrôleurs HTTP
│   │   └── addresses_controller.ts   # Contrôleur des adresses
│   │   └── users_controller.ts       # Contrôleur des utilisateurs
│   │   └── transports_controller.ts  # Contrôleur des moyens de transport
│   │   └── histories_controller.ts   # Contrôleur de l'historique
│   ├── exceptions/          # Gestionnaires d'exceptions
│   │   └── handler.ts       # Gestionnaire d'erreurs principal
│   ├── middleware/          # Middleware HTTP
│   ├── models/              # Modèles de base de données
│   └── validators/          # Validateurs des requêtes
├── bin/                     # Points d'entrée de l'application
│   ├── console.ts           # Point d'entrée pour la CLI
│   ├── server.ts            # Point d'entrée du serveur HTTP
│   └── test.ts              # Point d'entrée pour les tests
├── config/                  # Fichiers de configuration
│   ├── app.ts               # Configuration de l'application
│   ├── auth.ts              # Configuration de l'authentification
│   ├── bodyparser.ts        # Configuration du body parser
│   ├── cors.ts              # Configuration CORS
│   ├── database.ts          # Configuration de la base de données
│   ├── hash.ts              # Configuration du hachage
│   ├── logger.ts            # Configuration du logger
│   └── swagger.ts           # Configuration Swagger/OpenAPI
├── database/                # Fichiers liés à la base de données
│   ├── factories/           # Fabrication de modèles pour les tests
│   ├── migrations/          # Migrations de la base de données
│   └── seeders/             # Générateurs de données (seeds) pour la base
├── start/                   # Fichiers d'amorçage de l'application
│   ├── env.ts               # Configuration des variables d'environnement
│   ├── kernel.ts            # Noyau de l'application
│   └── routes.ts            # Définition des routes HTTP
└── tests/                   # Fichiers de tests
    ├── bootstrap.ts         # Configuration d'amorçage des tests
    └── functional/          # Tests fonctionnels

```