# Architecture de la base du projet

Proposition de conception d'architecture de la base du projet commune a tous

## Diagramme

![diagram](https://github.com/VCityTeam/DA-POM/blob/main/architecture/conception_citygmltool.png)

## Idées principales

* Outil en CLI (Command Line Interface), abstraction pour meilleure maintenabilité / extensions futures
* Abstraire le Parser XML (ici utilisation de [Xerces-C](http://xerces.apache.org/index.html))
* Développement en modules
  * réutilisatibilité dans d'autres projets y compris en interne
  * ajout/modification/suppression de modules
  * tests unitaires facile à mettre en place
* CityModel : réutilisation de la représentation en arbre d'un fichier CityGML de 3DUse
* Possibilité d'ajout de workflow / pipeline
  * idée : définir une séquence de modules à utiliser les uns à la suite des autres