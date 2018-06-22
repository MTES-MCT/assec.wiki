## Prérequis

1. **Install NodeJS**

[Downloads](https://nodejs.org/en/download/)

2. **Install NVM (Node Version Manager)**

[Documentation](https://github.com/creationix/nvm#installation)

3. **Install Docker**

[Documentation](https://docs.docker.com/install/)

4. **Récupération du projet et installation des librairies externes**
```bash
git clone git@github.com:MTES-MCT/assec.git
cd assec
nvm use
yarn install
```

5. **Définir les noms de domaine utile aux applications**

Ajouter le contenu du fichier ./.kiss/hosts.example au fichier  /etc/hosts du système local

6. **Lancer la compilation des containers Docker**

```bash
yarn sass
yarn build
yarn compose
```

- Frontend: http://assec.docker.loc<br>
- Admin/Backoffice: http://admin.docker.loc<br>