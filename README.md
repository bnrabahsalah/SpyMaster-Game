# SpyMaster Game 🕵️

Jeu de déduction en équipe inspiré des jeux d'espions, jouable dans le navigateur et **en multijoueur**. Deux équipes, Rouge et Bleue, s'affrontent : chaque équipe a un **SpyMaster** qui connaît le rôle secret des 25 mots et donne des indices, et des **agents** qui doivent retrouver les mots de leur équipe sans tomber sur l'assassin.

**▶️ Jouer en ligne : [bnrabahsalah.github.io/SpyMaster-Game](https://bnrabahsalah.github.io/SpyMaster-Game/)**

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-WebSocket-339933?logo=nodedotjs&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/déployé%20sur-GitHub%20Pages-222?logo=github)

![Plateau vu par le SpyMaster rouge](docs/plateau.png)
*Vue du SpyMaster : il voit la couleur de chaque mot (rouge, bleu, neutre, assassin en noir).*

## ✨ Fonctionnalités

- **Création ou rejoindre une partie** avec un code de salle.
- **Profil joueur** : pseudo et avatar.
- **4 rôles** : agents et SpyMaster pour chaque équipe, plus un « Word Master » qui peut choisir les 25 mots.
- **Indices** : le SpyMaster saisit un mot et un nombre ; le tour passe à l'autre équipe en fin de tour.
- **Score en direct** et journal de la partie.
- **Deux modes multijoueur** :
  - **Local** : plusieurs onglets sur le même PC, synchronisés avec l'API `BroadcastChannel` ;
  - **En ligne** : un serveur **WebSocket** (Node.js) relaie les actions entre les joueurs d'une même salle.
- **Déploiement automatique** sur GitHub Pages à chaque push (GitHub Actions).

| Écran d'accueil | Choix du profil |
|:---:|:---:|
| ![Accueil](docs/accueil.png) | ![Profil](docs/profil.png) |

## 🏗️ Architecture

```
Navigateur (joueur 1) ──┐
Navigateur (joueur 2) ──┼──► Serveur WebSocket (Node.js)
Navigateur (joueur 3) ──┘     • une « salle » par code de partie
                              • relaie les actions (JOIN, ACTION)
                              • garde le dernier état pour les nouveaux arrivants
```

L'hôte (le premier joueur qui crée la partie) génère le plateau ; l'état de la partie est ensuite partagé avec tous les joueurs de la salle.

## 🗂️ Structure du projet

```
SpyMaster-Game/
├── public/                 # Site statique (déployé sur GitHub Pages)
│   ├── index.html          # Interface : équipes, plateau 5×5, profils
│   ├── app.js              # Logique du jeu, rôles, synchronisation Local / WebSocket
│   └── styles.css
├── ws-server/              # Serveur multijoueur
│   ├── server.js           # Serveur WebSocket (bibliothèque ws)
│   └── package.json
└── .github/workflows/
    └── static.yml          # Déploiement GitHub Pages
```

## 🚀 Lancer en local

**Jeu (mode Local, plusieurs onglets) :**

```bash
git clone https://github.com/bnrabahsalah/SpyMaster-Game.git
cd SpyMaster-Game/public
python -m http.server 8000
```

Ouvrir http://localhost:8000 dans plusieurs onglets et rejoindre avec le même code.

**Serveur WebSocket (mode en ligne) :**

```bash
cd ws-server
npm install
npm start
```

Dans le jeu, choisir l'onglet **WebSocket**, saisir l'adresse du serveur (`ws://...`) et un code de salle.

## 🛠️ Technologies

**JavaScript** (DOM, `BroadcastChannel`, `WebSocket`) · **HTML / CSS** · **Node.js** + **ws** · **GitHub Actions** · **GitHub Pages**

## 👤 Auteur

**Salah Benrabah**, étudiant en Master 1 Informatique à l'Université d'Évry Paris-Saclay.
[GitHub](https://github.com/bnrabahsalah) · benrabahsalah60@gmail.com
