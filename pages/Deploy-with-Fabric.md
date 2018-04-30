# Déployer en utilisant la librairie Python Fabric

- Se connecter au serveur de production/staging... en tant que root

- Ajouter un utilisateur (login `deploy` par exemple)
`adduser <myusername>`

- Se déconnecter du serveur

- Tester la connexion au serveur avec l'utilisateur `<myusername>`

- Créer

- Se déconnecter du serveur

- Générer une clé SSH en suivant le guide Github sur son poste, en utilisant par exemple une valeur de clé comme `<myusername>@<mydomain.com>`

- Copier la clé SSH publique (*.pub) nouvellement générée
`pbcopy < <macle.pub>`

- Copier/Coller la clé dans `github` > `settings` > `deploy keys`
