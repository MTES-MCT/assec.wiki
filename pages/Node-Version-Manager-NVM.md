[Official Documentation](https://github.com/creationix/nvm)

**Install a specific node version to be managed by NVM**
```bash
nvm install v<x.x.x>
```

[NVM file example](https://github.com/MTES-MCT/assec/blob/master/.nvmrc)

**Use a specific version defined in a .nvmrc file**
```bash
cd myproject
nvm use
```

**Import global packages from specific a version to the current one**
```bash
nvm reinstall-packages v<x.x.x>
```
