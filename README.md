# Elite Runners 

> Une application web qui anime une communauté de coureurs à travers des défis collectifs : cumuler des kilomètres, maintenir des séries de jours d'activité, grimper dans les classements et se motiver en groupe.

**Projet personnel full-stack** conçu, développé et déployé de bout en bout — de l'idée jusqu'au code.

---

## Le contexte : pourquoi ce projet ?

Je fais partie d'un Runclub **Elite Runners**, où l'on se motive mutuellement à travers des défis réguliers. Le problème : ces défis étaient organisés à la main (messages de groupe, suivis dans un tableur), ce qui était fastidieux et peu engageant.

J'ai donc imaginé et construit une application web complète pour automatiser tout ça : un espace où un responsable crée des défis, où chaque membre enregistre ses activités, et où tout le monde suit sa progression en temps réel.

C'est un projet que j'ai mené **seul, du début à la fin** : conception, design, programmation du site visible par l'utilisateur (le « front-end ») et du système invisible qui gère les données (le « back-end »).

---

## Ce que fait l'application (en clair)

### Pour un membre de la communauté
- **Créer un compte** et se connecter de façon sécurisée.
- **Voir le défi en cours** et sa progression sur une page d'accueil claire.
- **Enregistrer ses activités** (par exemple « j'ai couru 8 km aujourd'hui »).
- **Suivre les classements** : qui a parcouru le plus de kilomètres, qui tient la plus longue série de jours d'affilée.
- **Consulter son profil** avec ses statistiques personnelles et l'historique de ce qu'il a accompli.
- **Débloquer des paliers** (badges) au fur et à mesure de ses progrès, pour rester motivé.

### Pour un responsable (administrateur)
- **Créer et organiser des défis** de différents types.
- **Gérer leur déroulement** : lancer, mettre en pause, ou clôturer un défi.
- **Gérer les membres** de la communauté (ajouter, retirer, promouvoir).

### Deux types de défis
1. **Défis de distance** — atteindre un objectif de kilomètres, seul ou en groupe.
2. **Défis de régularité (« streaks »)** — maintenir une série de jours consécutifs d'activité, l'idée étant d'ancrer une habitude.

Petite subtilité pensée pour être juste : quand un défi se termine, son classement final est **figé définitivement**. Même si les membres continuent de courir ensuite, le palmarès de ce défi reste gravé — comme un trophée.

---

## Aperçu

**Tableau de bord**

<img width="1899" alt="Tableau de bord" src="https://github.com/user-attachments/assets/956d2cea-2a00-4295-a56e-f85bb0768128" />

**Classement**

<img width="1893" alt="Classement" src="https://github.com/user-attachments/assets/e1b8c884-c060-4484-be92-b07646371a1a" />

**Page de connexion**

<img width="1892" alt="Page de connexion" src="https://github.com/user-attachments/assets/6e195dba-d276-4a43-8d4b-853250ea5561" />

### Maquette

La maquette de l'application en version mobile (accueil, connexion, inscription, classement, profil, ajout d'une activité, menu) est disponible dans le dossier [`maquette/`](maquette/).

<p>
  <img width="250" alt="Maquette — Accueil" src="maquette/Accueil%20%C2%B7%20Elite%20Runners.png" />
  <img width="250" alt="Maquette — Classement" src="maquette/Classement%20%C2%B7%20Elite%20Runners.png" />
  <img width="250" alt="Maquette — Profil public" src="maquette/Profil%20public%20%C2%B7%20Camille%20Martin%20%C2%B7%20Elite%20Runners.png" />
</p>

---

## Ce que ce projet démontre comme compétences

Ce projet m'a permis de mettre en pratique et de démontrer :

- **Le développement full-stack** : je maîtrise aussi bien la partie visible (interface utilisateur) que la partie serveur (logique et données).
- **La conception d'une base de données** et la gestion d'informations structurées (membres, défis, activités).
- **La sécurité** : authentification des utilisateurs, mots de passe hachés (jamais stockés en clair), gestion des droits (un membre ordinaire ne peut pas faire les mêmes actions qu'un administrateur).
- **La création d'interfaces soignées et responsives** : l'application s'adapte automatiquement à l'ordinateur comme au téléphone.
- **La traduction d'un besoin réel en produit fonctionnel** : partir d'un problème concret vécu dans ma communauté et livrer une solution complète.
- **L'autonomie et la persévérance** : mener un projet d'envergure seul, de la première ligne de code jusqu'au produit fini.

---

## Technologies utilisées

Pour les lecteurs techniques, voici les principaux outils employés :

| Partie | Technologies |
|--------|--------------|
| **Interface (front-end)** | React, Vite, React Router, Axios |
| **Serveur (back-end)** | Node.js, Express |
| **Base de données** | MongoDB (MongoDB Atlas) |
| **Sécurité** | Authentification par jetons (JWT), hachage des mots de passe (bcrypt) |
| **Design** | Bulma, police Poppins, icônes Material Symbols |

En termes simples : l'application repose sur des technologies modernes et largement utilisées dans l'industrie du développement web.

---

## Lancer le projet (pour un développeur)

> Cette section s'adresse à quelqu'un qui souhaite faire tourner le projet sur son ordinateur. Un recruteur peut passer directement à la section suivante.

<details>
<summary><b>Voir les instructions d'installation</b></summary>

### Prérequis
- Node.js v20 ou supérieur
- Un compte MongoDB Atlas (gratuit)

### Installation

Le projet contient deux parties : l'API (serveur), à la racine du dépôt, et l'application (interface), dans `ER-challenges.app`.

```bash
# 1. Cloner le dépôt
git clone https://github.com/Huge43/ER-Challenges.git
cd ER-Challenges

# 2. Installer le serveur (à la racine)
npm install

# 3. Installer l'interface
cd ER-challenges.app
npm install
```

### Configuration

Copier `.env.example` en `.env` à la racine du dépôt, puis remplir les valeurs :

```env
MONGO_URI=<lien de connexion MongoDB Atlas>
PORT=5000
JWT_SECRET=<longue phrase aléatoire>
CORS_ORIGIN=http://localhost:5173
CLUB_TZ=America/Toronto
```

Par défaut, l'interface appelle l'API sur `http://localhost:5000/api`. Pour une autre adresse, définir `VITE_API_URL` dans `ER-challenges.app/.env`.

### Démarrage

Dans deux terminaux séparés :

```bash
# Terminal 1 — le serveur (à la racine)
npm run dev

# Terminal 2 — l'interface
cd ER-challenges.app
npm run dev
```

L'application s'ouvre sur **http://localhost:5173**

### Tests

```bash
npm test
```

Les tests de l'API tournent sur une base MongoDB en mémoire, téléchargée automatiquement au premier lancement.

### Premier admin

Créer un compte depuis la page d'inscription, puis lui donner le rôle `admin` directement dans MongoDB Atlas (champ `role`). Les admins suivants se nomment depuis la page Membres.

</details>

---

## Suite du projet

Fonctionnalités prévues pour les prochaines versions :

- **Connexion via Google / Microsoft** pour simplifier l'inscription.
- **Mode équipes** : des équipes qui s'affrontent au sein d'un même défi.
- **Photos et médias** associés aux activités.
- **Notifications** pour garder la communauté engagée.

---

## À propos de l'auteur

**Glodie Ilunga Katanga**
Étudiant en développement d'applications au Collège de Maisonneuve (Montréal)

- GitHub : [github.com/Huge43](https://github.com/Huge43)

