# Architecture de la base du projet

Proposition de conception d'architecture de la base du projet commune a tous

## Diagramme

![diagram](https://github.com/VCityTeam/DA-POM/blob/main/documentation/architecture/conception_citygmltool.png)

## Idées principales

* Outil en CLI (Command Line Interface), abstraction pour meilleure maintenabilité / extensions futures
* Abstraire le Parser XML (ici utilisation de [LibXML2](http://www.xmlsoft.org/index.html))
* Développement en modules
  * réutilisatibilité dans d'autres projets y compris en interne
  * ajout/modification/suppression de modules
  * tests unitaires facile à mettre en place
* Possibilité d'ajout de workflow / pipeline
  * idée : définir une séquence de modules à utiliser les uns à la suite des autres

## Modèle - Représentation en mémoire d'un fichier CityGML

CityModel : réutilisé de 3DUse (ensembles de classes représentant le contenu d'un fichier CityGML)

## Modules communs

| Nom du module| Description| Entrée | Sortie | Librairies externes 
|---|---|---|---|---|
| XMLParser | Parser les données CityGML | .gml | ? | [LibXML2](http://www.xmlsoft.org/index.html) | 
| GMLtoObj | exporter les données en .obj | CityGML | .obj | | 
| GMLtoFBX| exporter les données | CityGML | .fbx | | 
| LinkObjToUnwrapTextures| Attribue aux faces .obj les textures unwrap | .obj | .obj | |  
| Tiling | Divise un .obj en plusieurs parties | CityModel | ? | |
| ObjToTriangles | transforme un .obj en une liste de triangles | .obj | List<Triangle> | 
| TrianglesToObj | transforme une liste de rectangle en .obj | List<Triangle> | .obj | 
| Voxelizer | voxelize une liste de triangles | List<Triangle> | List<Triangle> | raycast folder | 
| Legonizer | découpe les voxels en petites briques | List<Rectangle> | List<Rectangle> | |

## Paramètres 

| Nom du Module | nom du paramètre | type | Description |
| --- | --- | --- | --- |
| Global | --help | | Affiche une aide selon les modules |
| Global | --debug | | Passe en debug mode |
| GMLtoObj | --obj | | |
| Voxelizer | --mapsize | int int | Définit la taille de la map voxelizé |
| Voxelizer | --maxheight | int | Hauteur maximale de la map voxélisé |


 