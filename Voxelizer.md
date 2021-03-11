# Voxelizer

## Objectif 
Le but de ce module est de transformer les données 3D en un modèle voxelisé.

## Fonctionnement
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --legonizer [OPTIONS] 
```
### Déroulement
Il envoie un rayon pour chaque case et détermine le point le plus haut, puis retravaille le maillage afin d'avoir un modèle voxelisé

Paramètres 
- Spécifier la longueur voxélisé de la map
- Spécifier la largeur voxélisé de la map
- Spécifier la hauteur maximale de la map

Module pas encore fonctionnel