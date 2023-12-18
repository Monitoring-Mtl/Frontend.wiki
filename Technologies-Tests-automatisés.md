# Cypress

Nous utilisons Cypress pour nos tests automatisés. Cypress a été choisi comme cadriciel de test automatisé car en plus de permettre les tests unitaires et de composants, il permet de réaliser des tests E2E (end-to-end ou de bout en bout). 

## Exploration manuelle
Pour mieux comprendre les tests E2E avec Cypress, exécutez la commande ```npm run cypress:open``` et sélectionnez un des fichiers de test.
![image](https://github.com/Monitoring-Mtl/Frontend/assets/60677723/318793f6-0e27-485b-a710-a6d1f4e300d0)

## Tests unitaires et de composants

Cypress supporte les tests unitaires selon le format de Mocha/Chai, ainsi que des tests de composants.

Commandes:
```
npm run build
npm run start
npm run cypress:component
```

## Tests E2E

Les tests E2E simule et teste le parcours complet d'un utilisateur, de l'entrée des données jusqu'à l'obtention des résultats, afin de tester le fonctionnement correct de l'ensemble de l'application.

Commandes:
```
npm run build
npm run start
npm run cypress:e2e
```

## Tests automatisés en local

Si le processus de serveur n'est pas en état d'exécution:
```
npm test
```

Si le processus de serveur est en état d'exécution:
```
npm cypress:test
```

## Tests automatisés en CI

Le script a exécuté se retrouve au chemin: ```scripts/ci_tests.sh``` et la commande est ```npm run ci:test```.

## Couverture de tests
Pas encore disponible, voir ce [billet](https://github.com/Monitoring-Mtl/Frontend/issues/72).