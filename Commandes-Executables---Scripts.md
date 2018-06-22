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