# 3DUSE (Analyse du code)

Lien du dépôt GitHub : https://github.com/VCityTeam/3DUSE

## Parsing de fichiers CityGML

* Utilise des parsers XML externes : 
  * [Xerces-C++](http://xerces.apache.org/xerces-c/apiDocs-3/index.html)
  * [libxml2](http://www.xmlsoft.org/)
* Utilisation d'une **pile** pendant le **parsing des noeuds XML**
  * **empile** un objet lorsqu'un **nouveau tag de début** est rencontré
  * **dépile** un objet lorsqu'un **tag de fin** est rencontré
* Récupère les polygones, textures, materials, etc

## Architecture de 3DUSE (fichiers/modules importants)

#### Voir [`doc/SoftwareEngineering/Model_View_Controller_GUI_architecture.md`](https://github.com/VCityTeam/3DUSE/blob/master/doc/SoftwareEngineering/Model_View_Controller_GUI_architecture.md) pour plus de détails

* `src/utils/cmdline/triangulate.cpp/.h` : triangule en fonction d'un contour/polygone donné
* `src/filters/raytracing/` : calcule les intersections entre un rayon et des triangles
* `src/filters/Tiling/TilingCityGML.cpp/.h` : découpe le fichier CityGML en un ensemble de tuiles dont la taille est définie en entrée
* Classe _Application_ (`src/core/application.cpp/.h`)
  * Stocke la scène, les paramètres, les contrôleurs, et la liste des noeuds sélectionnés
* Classe _Settings_ (`src/core/settings.cpp/.h`)
  * Stocke les paramètres de l'application (chargement de textures ou non)
* Classe _DataProfile_ (`src/core/dataprofile.cpp/.h`)
  * Stocke les paramètres permettant de positionner les données dans l'espace
    * Bounding box (zone couverte par les données)
    * Taille des tuiles
    * Profils de données déjà présent : Paris, Lyon, Sablons
* Classe _Scene_ (`src/core/scene.cpp/.h`)
  * Stocke les layers et fonctions de recherche de noeuds grâce aux URIs
* Gestion des layers
  * Classe _abstractLayer_ (`src/abstractlayer.cpp/.h`)
    * classe mère, abstraite
    * un layer possède un nom, possibilité de récupérer un URI sur un layer avec _getURI_
  * Classe _LayerCityGML_ (`src/layerCityGML.cpp/.h`)
    * dérive de _abstractLayer_
    * stocke les tuiles des données CityGML
    * fonctions d'accès à ces tuiles et noeuds CityGML

### Raycast dans 3DUSE

Une [documentation](https://github.com/VCityTeam/3DUSE/blob/master/src/filters/raytracing/doc/FilterRaytracingDocumentation.md) est déja disponible sur le dépot 3DUSE

Voici ci-dessous l'UML simplifié du raycast dans 3DUSE : 

![diagram](https://github.com/VCityTeam/DA-POM/blob/main/documentation/architecture/UMLRaycastSimplifie.png)
