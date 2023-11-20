# Les technologies utilisées pour les cartes interactives

Les cartes interactives sont des éléments de visualisation qui permettent essentiellement de faire un système d'information géographique plus ou moins avancé selon les besoins du logiciel. 

Pour la gestion des cartes interactives, la librairie utilisée est [OpenLayers](https://openlayers.org/). Il s'agit d'une des librairies les plus sophistiquées en la matière pour Javascript/Typescript.

Sur le plan de l'implémentation, un composant Map agit à titre de carte OpenLayers prototypale, lequel est utilisé par le composant parent StmMap. Ce dernier configure Map pour afficher les arrêts et les lignes. Suivant ce format, une autre carte pourait être ajoutée rapidement avec une configuration complètement différente du composant de base Map.

À la fin de l'itération 4, la librairie est principalement utilisée pour afficher les routes des autobus et les arrêts associés. 