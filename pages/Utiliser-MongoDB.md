**Installation**

```bash
# install with homebrew
brew update
brew install mongodb
# default path is usually /data/db
sudo mkdir -p /mongodb/db
# grant permission to anyone
sudo chmod -R go+w /mongodb/db
```

**Démarrer MongoDB avec un fichier de configuration spécifique**

```bash
mongod --config <path to conf file>
```

**Dump d'une BDD locale vers un fichier zip**

```bash
mongodump --archive=backups/local.gz --gzip --db <my database name>
```

**Importer une BDD depuis un fichier zip**

```bash
mongorestore --gzip --archive=backups/local.gz
```

**Se connecter à la BDD dans un container Docker**

```bash
docker exec -it <my container name> mongo
```
