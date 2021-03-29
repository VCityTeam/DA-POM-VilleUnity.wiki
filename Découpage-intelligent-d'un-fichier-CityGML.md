# Réflexion sur le découpage intelligent d'un fichier CityGML

## Problématique

Les fichiers CityGML étant très lourds en taille, il est actuellement impossible de visualiser (en .obj) dans Unity. <br>
Il faut donc découper en morceaux ('_chunks_') les données. Pour cela, l'idéal serait de mettre en place une découpe intelligente du CityGML, c'est à dire éviter de découper au milieu des bâtiments.

# Solution 1 : Découper les données à partir d'un CityModel du fichier CityGML entier.

**Idée :** Parser le fichier CityGML en entier

//TODO: SCHEMA

//TODO: IMAGE CHUNKS OBJ

| **➕ Avantages** | **➖ Inconvénients** |
| :---             | :---                  |
| Chaque chunk est composé d'OBJ donc pas de problème de conflits entre chunk | Parsing lent               |
| Possibilité de paralléliser la conversion d'OBJ ?                           | CityModel lourd en mémoire |
| Facile à implémenter                              | Traitement sur les objets pour former des OBJ avec des objets proches les uns des autres |

# Solution 2 : Découper le fichier CityGML avant parsing

**Idée :** Découper le fichier CityGML (en utilisant le module GMLCut) en plus petits fichier CityGML, puis les parser pour ensuite les convertir en fichier OBJ.

//TODO: SCHEMA

## Quad-tree

//TODO

## BVH (_Bounding Volume Hierarchy_)

//TODO

### SAH ?

# Ressources

*
*
*