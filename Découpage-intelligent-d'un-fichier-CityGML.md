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

//TODO: IMAGE

Requiert la présence de l'enveloppe totale dans le fichier CityGML **et** qu'elle soit correcte, si ce n'est pas le cas il faudra la calculer.

Requiert le calcul des boîtes englobantes des objets.

Problème lors d'une intersection entre une région du Quad-tree et d'une boîte englobante, que faire dans ce cas ?
* Possible solution : agrandir/rétrécir/fusionner la région pour éviter les intersections
* Problème : selon la topologie de la ville, fusion infinie ...

## BVH (_Bounding Volume Hierarchy_)

//TODO: IMAGE

A définir : 
* construction du BVH : top-down, bottom-up ou par méthode d'insertion ?
* bottom-up ou méthode d'insertion : ne requiert pas la boîte englobante totale

### SAH ?

# Ressources

*
*
*