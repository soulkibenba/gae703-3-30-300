# Sherbrooke 3-30-300

Application cartographique Web : les quartiers défavorisés de Sherbrooke ont-ils moins d'arbres et de parcs près de chez eux ?

**Voir l'application :** https://soulkibenba.github.io/gae703-3-30-300/

La règle du 3-30-300 vise trois arbres visibles de chaque logement, 30 % de canopée dans chaque quartier et un parc d'au moins 0,5 ha à 300 m ou moins. L'application montre le résultat par adresse et par aire de diffusion, selon la défavorisation, ainsi que les 23 secteurs prioritaires.

`index.html` est un fichier autonome : on peut aussi le télécharger et l'ouvrir dans un navigateur. Seul le fond de carte demande une connexion Internet.

## Limites
- Le critère des trois arbres est une estimation : la part de canopée dans un rayon de 15 m autour du bâtiment (79 % d'accord avec 47 bâtiments vérifiés à la main).
- Les arbres viennent d'un lidar de 2018.
- Les résultats décrivent des secteurs et des adresses, pas des personnes.

## Sources
- Canopée : ministère des Ressources naturelles et des Forêts du Québec, lidar 2018 (CC BY 4.0)
- Parcs, adresses, rues et sentiers : Ville de Sherbrooke, données ouvertes, 2026 (CC BY 4.0)
- Indice de défavorisation 2021 : Institut national de santé publique du Québec (CC BY 4.0)
- Bâtiments : Microsoft, Canadian Building Footprints, 2019 (ODbL)
- Plans d'eau : contributeurs d'OpenStreetMap, 2026 (ODbL)
- Bibliothèque Leaflet 1.9.4 (BSD 2 clauses) ; fonds de carte Esri

## Auteur
Souleymane Ba, travail de session du cours GAE703 (Géomatique de la santé et de la sécurité), Université de Sherbrooke, décembre 2026. Code produit avec l'aide de Claude (Anthropic).
