# Cacriciel et autre technologies utilisées pour l'application

## React et Next.js

Next.js est un cadriciel construit par-dessus React qui est supporté par un grand nombre d'utilisateurs. Il a la particularité de permettre à la fois des composants clients et serveurs. Les composants serveurs sont le type par défaut. Ils sont générés du côté du serveur, puis envoyés au client. Ils ne permettent pas la manipulation dynamique du DOM ou de définir des "states" (voir "useState"). Les composants clients peuvent être définis comme tel en écrivant la ligne de code suivante au-dessus du fichier du composant : ```"use client";```. La structure des dossiers d'un projet Next.js est différente de celle d'un projet React. La structure du dossier ```app``` définit les routes (URL) de l'application. À la racine, nous avons les fichiers ```layout.tsx``` et ```page.tsx```. Le fichier ```layout.tsx``` définit le DOM retourné pour l'URL racine, mais aussi pour tous les autres URL. Le fichier ```page.tsx```, au contraire, définit le DOM retourné pour l'URL racine uniquement. Nous aurions pu définir des routes en créant des dossiers contenant eux aussi des fichiers ```layout.tsx``` et ```page.tsx```, mais nous n'avons que la page d'accueil pour l'instant.

### Pourquoi Next.js et pas React?

Create React App est déprécié depuis le début de l'année 2023 :
https://www.theodinproject.com/lessons/node-path-react-new-setting-up-a-react-environment

Après avoir exploré les cadriciels alternatifs, nous pensons que Next.js était le meilleur choix pour le projet à cause de l'expérience React de l'équipe, la structure modulaire de Next.js et le fait que Next.js est supporté par un grand nombre d'utilisateurs.

## Librairies complémentaires

### Tailwind

TODO

### MUI

TODO

### Autre librairie 1

TODO

### Autre librairie n

TODO

