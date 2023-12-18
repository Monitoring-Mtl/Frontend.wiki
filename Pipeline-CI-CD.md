# Étapes du pipeline

Le pipeline CI/CD comporte plusieurs étapes; les principales sont décrites ci-dessous. [Voir également le diagramme du pipeline.](https://www.figma.com/file/aQURhveyN0owsHfojx2rzW/Pipeline-du-frontend?type=whiteboard&node-id=0%3A1&t=Blwwdt6pMoIjLt0i-1)

## Étape 1: Build

L'application se fait build selon le même build optimisé du déploiement. Cela est nécessaire pour exécuter les tests E2E, mais également pour attraper les erreurs qui ne sont pas soulevées avec le build de développement. 

## Étape 2: Tests automatisés

Les tests automatisés sont exécutés selon le script de CI. Le serveur et lancé et les tests unitaires, de composants et E2E sont exécutés.

## Étape 3: Analyses statiques de code

Des analyses statiques de code sont ensuite effectuées, notamment pour éviter que des vulnérabilités connues soient intégrées à l'application.

## Étape 4: Revue

Si toutes les étapes ont passées avec succès, au moins un autre développeur doit approuver la PR avant de la merger.

## Étape 5 : Déploiement avec Amplify

Dès que les commits sont mergés aux branches [develop](https://develop.deblefknjpdom.amplifyapp.com/) ou [main](https://app.monitoring-mtl.info/), le déploiement avec Amplify commence. Il build une version optimisée du projet, l'exécute et le publie à l'URL correspondant.


