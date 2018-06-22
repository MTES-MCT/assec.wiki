Ne pas utiliser  `git push --force`, si un commit doit être remplacé il faut utiliser `git push --force-with-lease` qui vérifiera d'abord sur le serveur distant si une mise à jour du code est déjà en cours<br>

L'utilisation de `git rebase` en mode `--interactive` est préférée pour gérer les branches `git`.La commande `git rebase` garantie une plus grande flexibilité d'utilisation que la commande `merge`<br>

Afin de gèrer plusieurs version de NodeJS sur le même poste de dévelopement,  [NVM](https://github.com/creationix/nvm) doit être installé, le fichier [.nvmrc](./.nvmrc) défini quelle version de est utilisé pour ce projet<br>

Les modules [Husky](https://github.com/typicode/husky), [ESLint](https://eslint.org), [StyleLint](https://stylelint.io) et [Prettier](https://prettier.io) permettent de maintenir un cadre dévelopment continu pour l'environnement de dev, chaque commit est vérifié et formatté  grâce au script [pre-commit](./.scripts/hooks/pre-commit) avant d'être poussé  sur le repository GIT distant