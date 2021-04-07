
# Objectif 

Le but de ce module est de transformer les données 3D en un modèle [voxelisé](https://fr.wikipedia.org/wiki/Voxel).

# Utilisation
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --voxelizer[OPTIONS] 
```
### Déroulement
Il envoie un rayon pour chaque case et détermine le point le plus haut, puis retravaille le maillage afin d'avoir un modèle voxelisé


### Paramètres 

| Paramètre | optionnel | type | par défaut |
| --- | --- | --- | --- |
| Longueur de la map voxelisé | oui | int | 100 |
| Largeur de la map voxelisé | oui | int | 100 | 
| Hauteur maximale de la map voxelisé | oui | int | 255 |
| Hauteur minimale de la map voxelisé | oui | int | 0 |
| Nombre de lego | oui | int | 100000 |
| Scale | oui | int | 1 |


# Fonctionnement

### Principe

### Architecture

![UML](https://github.com/VCityTeam/DA-POM/blob/Voxelizer/documentation/architecture/UMLRaycastSimplifie(1)-Page-1(1).png)

![

Module pas encore fonctionnel