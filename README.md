# Relais — MVP de messagerie

Application de messagerie temps réel : salons publics **et** messages privés,
avec comptes protégés par mot de passe.

⚠️ **Stockage en mémoire** : comptes, salons et messages sont perdus à chaque
redémarrage du serveur. C'est volontaire pour ce MVP — voir "Aller plus loin".

## Structure

```
messaging-app-mvp/
├── render.yaml        config de déploiement Render (un clic)
├── server/             API REST + WebSocket + interface client
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   └── public/          interface web (HTML/CSS/JS, aucun framework)
│       ├── index.html
│       ├── style.css
│       ├── app.js
│       └── config.js
└── README.md
```

Client et serveur sont désormais **un seul service** : le serveur Express
sert à la fois l'API/le WebSocket et les fichiers de l'interface. Plus besoin
de deux terminaux, ni de gérer le CORS entre deux origines différentes.

## Démarrer en local

```bash
cd messaging-app-mvp/server
npm install
npm start
```

Ouvrez **http://localhost:4000**. Pour tester la messagerie entre deux
comptes, ouvrez un second onglet en navigation privée et créez un second
compte.

## Déployer en ligne (Render, gratuit)

### Option A — Blueprint (le plus rapide)

1. Poussez ce dossier sur un dépôt GitHub.
2. Sur [render.com](https://render.com) : **New** → **Blueprint**.
3. Connectez le dépôt. Render lit `render.yaml` à la racine et configure
   tout automatiquement (dossier `server/`, build, démarrage, variable
   `JWT_SECRET`).
4. Cliquez **Apply**. Au bout de quelques minutes, votre appli est en ligne
   sur une URL du type `https://relais-xxxx.onrender.com`.

### Option B — Manuellement

1. Poussez le dossier sur GitHub.
2. Sur Render : **New** → **Web Service** → connectez le dépôt.
3. Renseignez :
   - **Root Directory** : `server`
   - **Build Command** : `npm install`
   - **Start Command** : `npm start`
   - **Plan** : Free
4. (Optionnel) Ajoutez une variable d'environnement `JWT_SECRET` avec une
   valeur aléatoire, dans l'onglet **Environment**.
5. **Create Web Service**.

Aucune modification de code n'est nécessaire : `config.js` détecte
automatiquement l'adresse du serveur (`window.location.origin`), que ce soit
en local ou une fois déployé.

### À savoir sur le plan gratuit

Le service s'endort après une quinzaine de minutes sans requête, et redémarre
(en quelques secondes) à la visite suivante. Comme le stockage est en
mémoire, ce redémarrage efface aussi tous les comptes et messages — pas
seulement lors d'une mise à jour manuelle. Pour un vrai usage en continu,
voir "Aller plus loin" ci-dessous.

## Fonctionnalités

- **Comptes** : inscription et connexion par pseudo + mot de passe (hashé
  avec bcrypt), session via jeton JWT valable 7 jours.
- **Salons publics** : trois salons par défaut (Général, Aléatoire,
  Technique), possibilité d'en créer d'autres depuis l'interface.
- **Messages privés** : conversation 1-à-1 avec n'importe quel autre compte
  enregistré, avec indicateur en ligne / hors ligne.
- **Temps réel** : messages, présence et indicateur de saisie ("en train
  d'écrire…") transmis instantanément via WebSocket (Socket.IO).

## Aller plus loin

- **Persistance** : remplacer les `Map()` en mémoire du serveur par une
  vraie base (PostgreSQL, MongoDB, SQLite…) pour ne plus perdre les données
  au redémarrage — utile en particulier sur le plan gratuit de Render, qui
  redémarre régulièrement.
- **Fichiers/images** : ajouter l'envoi de pièces jointes.
- **Notifications** : notifications navigateur ou push mobile pour les
  nouveaux messages reçus hors de l'onglet actif.
- **Nom de domaine personnalisé** : Render permet d'en brancher un gratuitement
  une fois le service en ligne (onglet **Settings** → **Custom Domains**).
