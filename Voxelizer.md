
# Objectif 

Le but de ce module est de transformer les données 3D en un modèle [voxelisé](https://fr.wikipedia.org/wiki/Voxel).

/ Screenshot du résultat prochainement /

# Utilisation
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --voxelizer[OPTIONS] 
```

Exemple : 
``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 300 0 12 300 1 0 0 1849293 5177152 ```
### Déroulement
Il envoie un rayon pour chaque case et détermine le point le plus haut, puis retravaille le maillage afin d'avoir un modèle voxelisé


### Paramètres 

| Paramètre | optionnel | type | par défaut | Commande |
| --- | --- | --- | --- | --- |
| Nombre de lancés de rayons de X | oui | int | 100 | mapSizeX |
| Nombre de lancés de rayons de Y | oui | int | 100 | mapSizeY |
| Nombre de découpage en hauteur | oui | int | 1 | horizontalStep |
| Mode de remaillage | oui | int | 1 | gridmode|
| Matériaux différents pour le sol et les bâtiments | oui | bool | 1 | material |
| Legonizer (print obj) / Minecraft (csv des blocs en 3D) | oui | bool | 0 | mode|


# Fonctionnement

### Principe

On execute des lancés de rayon de manière quadrillé sur les triangles. A partir de cela nous pouvons avoir une heightmap indiquant le point le plus haut de chaque cube. Nous effectuons un nouveaux maillage a partir de cette heightmap pour enfin la transformer en un fichier .obj de manière voxelisé.

![principe](https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/architecture/Voxelizer.png)

## Agencement des faces (gridMode)

Deux modes sont présents: 

**mode 0** (voir schéma ci dessous) :
* On calcule la différence de hauteur entre les faces
* On créer des faces d'un pas horizontal de 1, jusqu’à avoir atteint l'autre hauteur
(Choix du pas horizontale pas encore implémenté)

**mode 1** (Comme sur le schéma mais sans être découpé entre les deux faces de heightmap) :
* On calcule la différence de hauteur entre les faces
* On lie une case a une deuxième si elles ont une hauteur différente

Les mêmes vertex sont utilisés lorsque 2 faces sont côte à côte, il n'y a pas de doublons ( J'avais oublié les diagonales, il y a donc doublons lorsqu'elles sont en diagonales pour l'instant) 

Les faces sont rectangulaires et sont indexés comme ceci : 



![faces](https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/architecture/facesindex.png)

## UV

Le maillage est colorié en 2 couleurs : 
- Le sol
- Les batiments

### Architecture

Voici ci-dessous le diagramme UML du voxelizer

![UML](https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/architecture/UMLRaycastSimplifie(1)-Page-1(1).png)


# Avancement 

Fait : 
* Lancés de rayons
* Création de la heightmap
* Maillage de la heightmap
* Maillage par différence de hauteur et découpé par pas (avec un pas non défini par l'utilisateur)
* Sortie en OBJ
* Choix du pas horizontale (pour les 2 modes)
* UVmap
* Vérifier que le maillage fonctionne (normales dans le bon sens)
* Importation des données cityGML
* Gérer les doublons en diagonales (cas rare non couvert)

A faire : 

* Re-vérifier les UVmap
* Optimisations
* Mieux documenter
* Sortie pour minecraft

# Screenshot
* Eglise d'Ecully :
<img src="https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/screenshots/voxelizer/Eglise EGLISE_ECULLY.PNG" alt="Gif">

* Mairie de Vaulx-En-Velin :
<img src="https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/screenshots/voxelizer/MAIRIE_VAULX_EN_VELIN.PNG" alt="Gif">

