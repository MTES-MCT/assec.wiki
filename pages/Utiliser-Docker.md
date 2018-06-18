**Build d'une image**
```bash
docker build -t <image:name> .
```

**Ouvrir un shell dans un container**
```bash
# `-it` run in interactive mode TTY
# `--rm` remove container when stopping
# default defined entry-point in CMD
# `--name=mycontainer` set container's name (default use docker's random)
docker run -it --rm --name=mycontainer <image:name>
# docker run -e "NODE_ENV=development" -p 3100:3100 -it --rm --name=mycontainer <image:name>
```

**Bash en tant que l'user root**
```Bash
# run as `root`
# prompt in bash as entry-point
docker exec -it -u root <container_name> /bin/bash
```
