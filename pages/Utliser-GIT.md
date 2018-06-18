**Dupliquer un repository**
```bash
git clone https://github.com/betagouv/assec
```
> Use SSH or HTTPS depends on your system configuration<br>
> See [github's documentation](https://help.github.com/articles/connecting-to-github-with-ssh/) for more

**Ajouter des changements aux sources**
```bash
# Tout
git add -A . 
# git add <path/to/my/file>
# git add <path/to/my/file> <path/to/my/file> ...
```

**Ajouter les changements dans une nouvelle sauvegarde**
```bash
git commit -m "Un message de commit explicite"
```

**Update remote repository with pending commits**
```bash
git push
# !!! DO NOT USE `git push --force`
# In case you have amend or rebase your previous pushed commit
# git push --force-with-lease
```

**Rebase à partir d'un commit specifique**
```bash
git rebase --interactive <commit_hash>
```

**Lister les sauvegardes temporaires**
```bash
git stash list
```

**Suppimer les sauvegardes temporaires**
```bash
git stash clear
```

**Appliquer les sauvegardes temporaires**
```bash
git stash apply <index>
```
