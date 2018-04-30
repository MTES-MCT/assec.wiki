Welcome to the assec wiki!

# Documentation

- [Utiliser Git](./pages/0_utiliser-git.md)
- [Node Version Manager (NVM)](Node-Version-Manager-NVM)
- [Yarn](./yarn.md)
- [Docker](./docker.md)
- [MongDB](mongodb)

### Export Propluvia SIG to GeoJSON using QGis

- Open QGis
- Open SIG layer zip file
- Right click on a layer in the left panel "couches"
- Click "Save as..."
- Select an output format (GeoJSON)
- Select an output file
- Select a SCR value (ESPG-4326)
- Save file

### Connect to MongoDB shell

```bash
# Connect to server
docker exec -it mongoContainer mongo
```
