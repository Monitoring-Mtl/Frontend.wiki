# Les technologies utilisées pour les graphiques

Alors que les [cartes interactives](../Technologies-‐-Cartes-interactives) servent à la visualisation de données géospatiales, les graphiques remplissent le même rôle pour les données en général.

Pour afficher des graphiques, deux librairies sont présentement utilisées, soit [D3.js](https://d3js.org/) et [Chart.js](https://www.chartjs.org/).

## D3.js

D3.js est une librairie complexe qui permet de créer des graphiques interactifs. Cette librairie permet de manipuler les éléments graphiques à bas niveau, ce qui offre beaucoup de flexibilité. En revanche, il peut être plus difficile et plus long de créer des graphiques avec celle-ci comparativement à d'autres librairies. Nous réservons donc D3.js pour deux cas: la création de SVG assez simples et la création de graphiques interactifs complexes, lesquels seraient pratiquement impossible avec d'autres librairies.

## Chart.js

Chart.js permet également la création de graphiques. Son API est plus convivial, mais elle offre moins de flexibilité et de contrôle que D3.js. Pour ces raisons, la librairie Chart.js ets idéale pour deux cas: les graphiques plus simples et le prototypage de graphiques plus complexes. Ainsi, lorsque la puissance de D3.js n'est pas nécessaire et ne ferait que coûter plus de temps de développement, Chart.js convient parfaitement. Également, elle permet de tester une première version simplifiée d'un graphique avant de se lancer dans une version plus complexe avec D3.js.