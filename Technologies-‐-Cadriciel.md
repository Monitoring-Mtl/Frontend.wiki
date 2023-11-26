# Cacriciel et autre technologies utilisées pour l'application

## React et Next.js

Next.js est un cadriciel construit par-dessus React qui est supporté par un grand nombre d'utilisateurs. Il a la particularité de permettre à la fois des composants clients et serveurs. Les composants serveurs sont le type par défaut. Ils sont générés du côté du serveur, puis envoyés au client. Ils ne permettent pas la manipulation dynamique du DOM ou de définir des "states" (voir "useState"). Les composants clients peuvent être définis comme tel en écrivant la ligne de code suivante au-dessus du fichier du composant : ```"use client";```. La structure des dossiers d'un projet Next.js est différente de celle d'un projet React. La structure du dossier ```app``` définit les routes (URL) de l'application. À la racine, nous avons les fichiers ```layout.tsx``` et ```page.tsx```. Le fichier ```layout.tsx``` définit le DOM retourné pour l'URL racine, mais aussi pour tous les autres URL. Le fichier ```page.tsx```, au contraire, définit le DOM retourné pour l'URL racine uniquement. Nous aurions pu définir des routes en créant des dossiers contenant eux aussi des fichiers ```layout.tsx``` et ```page.tsx```, mais nous n'avons que la page d'accueil pour l'instant.

### Pourquoi Next.js et pas React?

Create React App est déprécié depuis le début de l'année 2023 :
https://www.theodinproject.com/lessons/node-path-react-new-setting-up-a-react-environment

Après avoir exploré les cadriciels alternatifs, nous pensons que Next.js était le meilleur choix pour le projet à cause de l'expérience React de l'équipe, la structure modulaire de Next.js et le fait que Next.js est supporté par un grand nombre d'utilisateurs.

### Détails supplémentaires

Le site web local se rafraîchit automatiquement quand le code est sauvegardé. Notre philosophie est que le dossier ```components``` contient des composants utilisés dans les ```layouts```, et les ```layouts``` sont utilisés dans les pages. Les ```components``` sont de petits éléments. Ce sont aussi nos implémentation personnalisés de composants venant d'autres librairies.

## Librairies complémentaires

### Tailwind

Tailwind est une librairie de styles qui nous permet de styliser rapidement notre site en utilisant des noms de classes appliqués à des balises HTML. Son jumeau est Bootstrap. Nous avons choisi Tailwind, car l'équipe avait plus d'expérience dans celle-ci. Bootstrap et Tailwind sont presque équivalent, nous trouvons cependant qu'il est plus facile d'appliquer des thèmes de couleur personnalisés sur Tailwind. Nous tentions d'éviter le plus possible d'utiliser Tailwind dans les pages. L'idéal est de l'utiliser dans les composants afin de réduire la duplication de code. Définir le style dans un composant modulaire afin de pouvoir l'utiliser partout est semblable à créer une classe CSS et l'appliquer sur une balise HTML, donc nous évitions de créer des classes CSS afin que le style soit le plus possible uniforme, au niveau de Tailwind, en évitant du CSS pur.

### MUI

MUI est une librairie qui contient des composants pré-stylisés et construits en suivant les meilleures pratiques du web. Cela accélère le développement du layout et des composants. Cela nous permet aussi de suivre plus facilement les directives d'accessibilité web (voir WCAG). MUI est facilement personnalisable. Nous pouvons définir nos propres composants qui utilisent les composant MUI, mais en modifiant le style ou les contrôles. Le composant du fichier ```Button.tsx``` est un bon exemple.

### Formik

Formik est une librairie qui nous aide à gérer les formulaire. Le composant ```<Formik>``` nous offre des contrôles sur l'initialisation du formulaire, la validation du formulaire, la soumission du formulaire, la modification du formulaire, les erreurs des champs du formulaire, et bien d'autres. Formik nous a permis de ne pas avoir à définir manuellement la logique de bas niveau des formulaires. Un exemple est disponible dans le fichier ```SelectBusLineForm.tsx```.

### Yup

Yup est une librairie qui nous aide à valider les formulaires. Nous définissons un schéma yup qui représente les champs du formulaire, nous ajoutons des validations sur les champs du formulaire et définissons les messages d'erreur pour chaque validation. Le schéma yup peut être passé à Formik, et ce dernier pourra utiliser le schéma yup pour faire la validation du formulaire automatiquement. Aux dernières nouvelles, yup n'est pas utilisé dans le projet pour l'instant, mais un exemple est disponible dans le fichier ```SelectBusLineForm.tsx```.


