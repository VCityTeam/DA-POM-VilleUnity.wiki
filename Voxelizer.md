
# Objectif 

Le but de ce module est de transformer les données 3D en un modèle [voxelisé](https://fr.wikipedia.org/wiki/Voxel).

/ Screenshot du résultat prochainement /

# Utilisation
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --voxelizer[OPTIONS] 
```
### Déroulement
Il envoie un rayon pour chaque case et détermine le point le plus haut, puis retravaille le maillage afin d'avoir un modèle voxelisé


### Paramètres 

| Paramètre | optionnel | type | par défaut | Commande |
| --- | --- | --- | --- | --- |
| Longueur de la map voxelisé | oui | int | 100 | mapSizeX |
| Largeur de la map voxelisé | oui | int | 100 | mapSizeY |
| Hauteur maximale de la map voxelisé | oui | int | 255 | maxHeight |
| Hauteur minimale de la map voxelisé | oui | int | 0 | minHeight |
| Scale d'une case | oui | int | 1 | scale |
| Mode de maillage | oui | int | 0 | gridmode |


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

A faire : 

* Vérifier que le maillage fonctionne (normales dans le bon sens)
* Importation des données cityGML ( partie Julian )
* Gérer les doublons en diagonales
* Optimisation des données ?
* Sortie pour minecraft

