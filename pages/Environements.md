# Environnements

## Development

#### Applications Frontend et Admin

Pour les applications créées en local avec Create-React-App<br>
Il est possible de créer plusieurs fichiers de configuration pour le build<br>
Il peut y avoir différents build, le build pour le test local de la machine Docker et le build pour la machine Docker de production<br>

Pour la machine Docker de test local on va utiliser le fichier .env.production.local<br>
Pour la machine Docker de production on va utiliser le fichier .env.production<br>

Le fichier `.env.production` doit être committé<br>
Le fichier `.env.production.local` ne doit pas être committé<br>

[Plus d'infos](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#adding-development-environment-variables-in-env)
