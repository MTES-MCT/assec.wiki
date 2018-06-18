# Requirements

- [The Twelve-Factor App](https://12factor.net/fr/)
- [Node Version Manager (NVM)](https://github.com/creationix/nvm)
- [NodeJS v8.11.0](https://nodejs.org/en/)
- [Yarn](https://yarnpkg.com/lang/en/)
- [Git](https://git-scm.com)
- [Node Foreman](https://github.com/strongloop/node-foreman)

**Frontend**

- [ReactJS](https://reactjs.org)
- [SASS](https://sass-lang.com)
- [Apollo GraphQL](https://www.apollographql.com)
- [NextJS](https://github.com/zeit/next.js/)
- [Create React App](https://github.com/facebook/create-react-app)

**Backend**

- [ExpressJS](http://expressjs.com/fr/)
- [GraphQL](https://graphql.org/learn/)
- [Mongoose](http://mongoosejs.com)
- [MongDB](https://docs.mongodb.com)
- [Docker](https://docs.docker.com/reference/)

## Concept

Ce projet utilise le mode mono repo de [Yarn Workspaces](https://yarnpkg.com/lang/en/docs/workspaces/)<br>

Le Backoffice et le Widget ont été généré à l'aide de [create-react-app](https://github.com/facebook/create-react-app)<br>

Le Frontend/Landing Page a été généré grâce à [NextJS](https://github.com/zeit/next.js/)<br>

Le Backend [GraphQL](http://graphql.org)/NodeJS/Express est exploitée via [Apollo GraphQL](https://www.apollographql.com)<br>

Le container Docker/Nginx utilise l'image [Docker Nginx Proxy](https://github.com/jwilder/nginx-proxy)

La librairie [Fabric Python](http://www.fabfile.org) est utilisée pour déployer l'application sur le serveur VPS OVH

## Hébergement

- [Debuter avec un VPS OVH](https://docs.ovh.com/fr/vps/debuter-avec-vps/)
- [Sécuriser le VPS OVH](https://docs.ovh.com/fr/vps/conseils-securisation-vps/)

## Contribution

Ne pas utiliser  `git push --force`, si un commit doit être remplacé il faut utiliser `git push --force-with-lease` qui vérifiera d'abord sur le serveur distant si une mise à jour du code est déjà en cours<br>

L'utilisation de `git rebase` en mode `--interactive` est préférée pour gérer les branches `git`.La commande `git rebase` garantie une plus grande flexibilité d'utilisation que la commande `merge`<br>

Afin de gèrer plusieurs version de NodeJS sur le même poste de dévelopement,  [NVM](https://github.com/creationix/nvm) doit être installé, le fichier [.nvmrc](./.nvmrc) défini quelle version de est utilisé pour ce projet<br>

Les modules [Husky](https://github.com/typicode/husky), [ESLint](https://eslint.org), [StyleLint](https://stylelint.io) et [Prettier](https://prettier.io) permettent de maintenir un cadre dévelopment continu pour l'environnement de dev, chaque commit est vérifié et formatté  grâce au script [pre-commit](./.scripts/hooks/pre-commit) avant d'être poussé  sur le repository GIT distant

## Commandes

**`yarn dev`**
- Lance toutes les application en mode développment local

**`yarn build`**
- Compile toutes les applications pour une exploitation Docker/Production

**`yarn compose`**
- Lance l'application dans un Docker local pour debug

**`yarn cleanup`**
- Supprime tous les dossiers `node_modules` des sous-projets
- Supprime tous les fichiers `yarn-error.log` des sous-projets
- Supprime tous les fichiers `package-lock.json` et `yarn.lock` des sous-projets
- Réinstalle toutes les dépendances `node_modules` des sous-projets 

**`yarn bump <patch|minor|major>`**
- Incrémente la version du projet et des sous-projets `workspaces` 
