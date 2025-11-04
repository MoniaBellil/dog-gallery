# Dog Gallery — Application Fullstack Angular & NestJS

##  Description

**Dog Gallery** est une application web responsive permettant d’afficher et de rechercher les races de chiens sous forme de trombinoscope à partir de l’API publique [TheDogAPI](https://thedogapi.com/).  
Chaque fiche de chien affiche :
-  Une photo  
-  Le nom de la race  
-  Le pays d’origine  
-  La taille  
-  L’espérance de vie  
-  Le tempérament  

L’application repose sur une **architecture client/serveur** :
- **Backend NestJS** : joue le rôle de proxy vers l’API TheDogAPI, gère le cache et les erreurs.  
- **Frontend Angular** : propose une interface responsive, une pagination, une recherche et des fiches détaillées.

---

##  Structure du projet


dog-gallery-project/
│
├── dog-gallery/ # Frontend Angular
│ ├── src/
│ ├── angular.json
│ ├── package.json
│ └── Dockerfile
│
├── dog-proxy-server/ # Backend NestJS
│ ├── src/
│ ├── package.json
│ ├── jest.config.js
│ └── Dockerfile
│


##  Installation et exécution

Backend (NestJS)
cd dog-proxy-server
npm install
npm run start:dev
L’API est accessible sur http://localhost:3000


Frontend (Angular)
cd dog-gallery
npm install
npm start
L’application est disponible sur http://localhost:4200

###  Prérequis
- **Node.js v20+**
- **npm**
- **Docker & Docker Compose**
- **Git**

###  Intégration Continue (GitLab CI/CD)

Build du backend et du frontend

Tests unitaires et end-to-end

Déploiement via Docker Compose

###  Lancement avec Docker (recommandé)

Depuis la racine du projet :

```bash
docker-compose up --build


############# Backend — NestJS  #########

Langage : TypeScript

Framework : NestJS

Cache : node-cache pour limiter les appels à TheDogAPI

Gestion des erreurs & timeouts intégrée

Tests unitaires : Jest


###### Frontend — Angular ###########

Framework : Angular 16

Style : SCSS (mobile-first responsive)

Pagination, recherche par race

Fiches détaillées de chaque chien

Gestion du Dark Mode

Système de favoris via localStorage

Tests end-to-end : Cypress
#"#"#" Commandes"
npm run open:e2e    # Lancer les tests end-to-end avec Cypress
npm run lint         # Vérifier les erreurs et mauvaises pratiques (ESLint)
npm run format       # Formater le code (Prettier)
npm run test         # Lancer les tests unitaires (Jest)
