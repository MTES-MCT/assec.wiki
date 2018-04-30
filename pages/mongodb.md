## Install locally

```bash
# install with homebrew
brew update
brew install mongodb
# default path is usually /data/db
sudo mkdir -p /mongodb/db
# grant permission to anyone
sudo chmod -R go+w /mongodb/db
```

## Start service locally

**Start MongoDB with a DB path to**

```bash
mongod --dbpath <path to database defined at install>
```

**Start MongoDB with a config file**

```bash
mongod --config <path to conf file>
```

[Config file example](https://github.com/MTES-MCT/assec/blob/master/mongo/mongod.conf)

## Commands

**Dump a local Database to an archive file**

```bash
mongodump --archive=backups/local.gz --gzip --db <my database name>
```

**Import a Database archive file**

```bash
mongorestore --gzip --archive=backups/local.gz
```

## From Docker

**Connect to server**

```bash
docker exec -it <my container name> mongo
```
