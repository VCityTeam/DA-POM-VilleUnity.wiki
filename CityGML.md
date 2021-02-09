# Le format [CityGML](https://en.wikipedia.org/wiki/CityGML)

* né de l'[Open Geospatial Consortium](https://www.ogc.org/standards/citygml)
* fichier au format XML
* contient des données de géométrie, topologie, sémantique et d'apparence
* géré en module (Core, Building, Relief, Vegetation, etc)
* ensemble d'attribut sur un noeud (nom, type, dates, etc)
* hiérarchique (arborescence)
  * Exemple : Arrondissement composé de ...
    * _Building_, composé de ...
      * _BuildingPart_, composé de ...
        * _Wall_, composé de ...
          * _Window_
* permet de faire le lien entre la géométrie et la sémantique (et surtout de la garder contrairement à d'autres format de données 3D)
* possibilité d'étendre le format avec d'autres XMLSchema

# Données CityGML sur Lyon

* données CityGML sur Lyon : [Data Grand Lyon](https://data.grandlyon.com/jeux-de-donnees/maquettes-3d-texturees-2018-communes-metropole-lyon/donnees)

### Particularités
* Divisés par communes
* Un seul niveau de LOD
* Textures implémentés

Les maquettes 3D des communes de la Métropole de Lyon sont composées de deux couches minimum :
* Le Modèle numérique de terrain (TIN) et ses textures associées
* Les bâtiments 3D texturés (BATIS).


Elles peuvent être complétées par une ou plusieurs des couches ci-dessous  :  
* Les surfaces en eau (WATER) et leurs textures associées
* Les bâtiments « remarquables » (mairies, églises etc…)
* Les ponts  « remarquables »
* Les objets « remarquables » (statues, fontaines etc…)



