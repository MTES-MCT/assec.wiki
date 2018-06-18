# Yarn

[Offical Documentation](https://yarnpkg.com/fr/)

**Ajouter une nouvelle librairie pour une application**
```bash
cd <nom_application>
yarn add package-1 <package-2 ...>
# yarn add package-1 <package-2 ...> --dev
# yarn add package-1@<specific_version> <...> --save-exact
```

**Ajouter une nouvelle librairie pour toutes les applications**
```bash
yarn add package -W
```

**Supprimer une librairie**
```bash
cd <nom_application>
yarn remove package-1 package-2 ...
```
