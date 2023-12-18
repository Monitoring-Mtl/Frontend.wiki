# Conception simplifiée de l'application

## Conception générale
La conception à haut niveau de l’application est illustrée par le diagramme suivant.

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/access-design.png)

D’entrée de jeu, pour faire les visualisations à l’aide d’une carte et des différents graphiques, un format de présentation style tableau de bord était très approprié. Notre application a donc été conçue pour être un tableau de bord affiché sur une seule page. Cette page est composée d’un formulaire avec les contrôles, de la carte et des graphiques. Elle utilise également un service qui permet de communiquer avec l’application dorsale de l’équipe 1 pour obtenir les données. Ce service utilise des fonctions qui se basent sur le patron de conception factory pour créer les objets de données qui seront utilisés par les visualisations. 

Les visualisations sont toutes basées sur un patron simple illustré par la figure ci-dessous.

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/pattern-design.png)

À partir des objets de données générés, un composant nommé, lequel réalise généralement un récit utilisateur d’analyse, va produire un objet d’options. L’objet d’options a pour but de configurer le composant de visualisation (carte ou graphique). Le composant de visualisation peut être réutilisé et étendu facilement selon l’évolution des besoins.

## Conception des éléments de visualisation

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/map-design.png)

Comme mentionné ci-haut, les éléments de visualisations suivent tous le même format. Premièrement, le composant nommé « StmMap » réalise les exigences liées à la carte à partir des objets de données contenant les informations sur les routes et les arrêts. Il les utilise pour produire un objet « MapOptions », que le composant « Map » va utiliser pour se configurer et afficher la carte. La carte va notamment afficher les différentes couches, comme la carte d’OpenStreetMap, et la ligne sélectionnée et ses arrêts. Elle va également configurer sa gestion d’événements avec les fonctions de rappel de l’objet d’options.

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/access-design.png)

Deuxièmement, le composant « AccessRampChart » réalise les exigences liées au récit pour l’analyse des données de la rampe d’accès. L’objet de données « StmAnalysis » est utilisé pour générer les arcs du graphique circulaire et les fonctions de rappel qui vont servir à afficher le pourcentage et à générer l’infobulle. 

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/occupancy-design.png)

Troisièmement, le composant « OccupancyChart » réalise les exigences liées au récit pour l’analyse des données du niveau d’occupation. L’objet de données « StmAnalysis » est encore une fois utilisé pour générer l’objet d’options pour configurer le graphique de Chart.js.

![](https://github.com/Monitoring-Mtl/Frontend/blob/develop/design/renders/punctuality-design.png)

Quatrièmement, le composant « BusPunctualityChart » réalise les exigences liées au récit pour l’analyse des données de la ponctualité des autobus. La conception est pratiquement la même que pour le graphique du niveau d’occupation, démontrant bien la réutilisabilité du format.

## Procédure pour ajouter une nouvelle analyse

L’ajout d’une nouvelle analyse peut être très rapide, surtout si le composant de visualisation de base existe déjà. Par exemple, si un nouveau récit utilisateur avait pour objectif d’afficher une carte avec des données géospatiales sur les Bixi,  le composant « Map » pourrait facilement être réutilisé pour une nouvelle carte. Il faudrait d’abord créer des fonctions pour aller chercher les données de l’API, par le module « ServerlessApiService » ou l’équivalent. Ensuite, il faudrait générer des objets de données pour contenir les données sur les Bixi à afficher, par un équivalent au module « StmFactory ». Enfin, il faudrait créer un composant « BixiMap », lequel générerait un objet de type « MapOptions » à partir des données sur les Bixi. Cet objet d’options serait passé en paramètre au composant « Map », et celui-ci se configurerait pour afficher les données sur les Bixi.

Pour un nouveau graphique, le processus est pratiquement le même. Si le graphique de base n'existe pas déjà, un graphique linéaire, par exemple, il faudrait simplement ajouter une étape pour créer un composant « LineChart ».