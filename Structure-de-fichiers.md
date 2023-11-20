# Structure de fichiers

Cette page a pour objectif de permettre le repérage rapide dans la structure de fichiers de l'application.

## Racine

La racine contient divers fichiers de configuration, ainsi que les répertoires src, public, cypress et scripts. 


### public

Le dossier qui contient les static assets du projet.

### scripts

Contient différents scripts, notamment le script de test pour le pipeline

## src

Le répertoire src contient le coeur du code source. Il se subdivise en les répertoires app, factories, services, types et utils.

### src/app

Ce répertoire contient l'application en soi, structuré en projet [Next.js](https://nextjs.org/).

### src/factories

Ce répertoire contient des factories basées sur le patron de conception du même nom. Leur rôle est de constitué les types utilisés dans le frontend à partir des données des API. 

### src/services

Ce répertoire contient les services utilisés par l'application. Un des pricnipaux service est celui qui donne accès à l'API principal du backend.

### src/types
Ce répertoire contient les divers types utilisés dans le frontend, lesquels sont essentiellement des objets de données à afficher ou des options de visualisation.

### src/utils
Ce répertoire contient divers utilitaires, notamment pour la gestion des couleurs et pour des fonctions mathématiques.

## cypress
Ce répertoire contient les fichiers pour le cadriciel de tests [Cypress](https://docs.cypress.io/api/table-of-contents).

### cypress/unit
Ce répertoire contient les fichiers de tests unitaires.

### cypress/e2e
Ce répertoire contient les fichiers de tests end-to-end.

### cypress/fixtures
Ce répertoire contient les fixtures de tests.

### cypress/*
D'autres répertoires existent selon le modèle de base de Cypress, mais ils ne sont pas présentement utilisés.