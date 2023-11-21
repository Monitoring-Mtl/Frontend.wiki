# Les technologies utilisées pour les cartes interactives

Les cartes interactives sont des éléments de visualisation qui permettent essentiellement de faire la partie frontale d'un système d'information géographique. Elles permettent de présenter diverses données géospatiales sous une forme conviviale et propice aux analyses. Elles complètent les [graphiques](../Technologies-‐-Graphiques) qui permettent la visualisation des données plus générales.

Pour la gestion des cartes interactives, la librairie utilisée est [OpenLayers](https://openlayers.org/). Il s'agit d'une des librairies les plus sophistiquées en la matière pour Javascript/Typescript.

Sur le plan de l'implémentation, un composant Map agit à titre de carte OpenLayers prototypale. Ce composant peut être configuré par un composant parent, par exemple StmMap. Ce dernier configure Map pour afficher les arrêts et les lignes des autobus de la STM. Suivant ce format, une autre carte pourrait être ajoutée rapidement avec une configuration différente.

À la fin de l'itération 4, la librairie est principalement utilisée pour afficher les routes des autobus et les arrêts associés.