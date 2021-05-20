# Réflexion sur le découpage intelligent d'un fichier CityGML

## Problématique

Les fichiers CityGML étant très lourds en taille, il est actuellement impossible de visualiser (en .obj) dans Unity. <br>
Il faut donc découper en morceaux ('_chunks_') les données. Pour cela, l'idéal serait de mettre en place une découpe intelligente du CityGML, c'est à dire éviter de découper au milieu des bâtiments.

# Solution 1 : Découper les données à partir d'un CityModel du fichier CityGML entier.

**Idée :** Parser le fichier CityGML en entier, puis créer les chunks directement en fichier OBJ à partir du `CityModel`.

<p align="center"> <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/solution1.PNG"
     width="900"/> </p>

<p align="center"> <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/chunks_obj.PNG"
     width="600"/> </p>

| **➕ Avantages** | **➖ Inconvénients** |
| :---             | :---                  |
| Chaque chunk est composé d'OBJ donc pas de problème de conflits entre chunk | Parsing lent               |
| Possibilité de paralléliser la conversion d'OBJ ?                           | CityModel lourd en mémoire |
| Facile à implémenter                              | Traitement sur les objets pour former des OBJ avec des objets proches les uns des autres |

# Solution 2 : Découper le fichier CityGML avant parsing

**Idée :** Découper le fichier CityGML (en utilisant le module GMLCut) en plus petits fichier CityGML, puis les parser pour ensuite les convertir en fichier OBJ.

<p align="center"> <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/solution2.PNG"
     width="900"/> </p>

## Quad-tree

<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/8/8b/Point_quadtree.svg"
     width="400"/>
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/quadtree.PNG"
     width="400"/>
</p>

Requiert la présence de l'enveloppe totale dans le fichier CityGML **et** qu'elle soit correcte, si ce n'est pas le cas il faudra la calculer.

Requiert le calcul des boîtes englobantes des objets.

Problème lors d'une intersection entre une région du Quad-tree et d'une boîte englobante, que faire dans ce cas ?
* Possible solution : agrandir/rétrécir/fusionner la région pour éviter les intersections
* Problème : selon la topologie de la ville, fusion infinie ...

## BVH (_Bounding Volume Hierarchy_)

<p align="center">
<img src="https://hughchen.github.io/html/cs184/asst3/images/part2/bvh.jpg"
     width="400"/>
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/bvh_example.PNG"
     width="400"/>
</p>
 
* construction du BVH : top-down, bottom-up ou par méthode d'insertion ?
* bottom-up ou méthode d'insertion : ne requiert pas la boîte englobante totale
* degrés des noeuds / profondeur de l'arbre

### SAH (_Surface Area Heuristic_)

<img src="https://miro.medium.com/max/700/1*JOaOx9bEDjJ4mg7HtJnaoQ.png"
     width="400"/>

* Peut être utile ?
* **A creuser**
* Heuristique pour découper un espace (basé sur des probabilités)

# Ressources

* https://en.wikipedia.org/wiki/Bounding_volume_hierarchy
* https://fr.wikipedia.org/wiki/Quadtree
* https://medium.com/@bromanz/how-to-create-awesome-accelerators-the-surface-area-heuristic-e14b5dec6160