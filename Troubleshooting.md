# Problèmes et solutions

## Problème de version de node
Pour régler un problème de version de node, vous pouvez soit mettre à jour node, ou utilisé [nvm](https://github.com/coreybutler/nvm-windows)

Exemples de commandes:
```
nvm install 14.17.3

nvm use 14.17.3

nvm ls
```

## Problème de désynchronisation de package.json et package-lock.json
L'erreur ressemble à celle-ci:
```
npm ERR! `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync.
```
Pour régler cette erreur, il suffit de s'assurer d'exécuter:
```
npm i
```
Cela devrait mettre à jour package-lock.json et régler le problème.