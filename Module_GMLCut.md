# GMLCut

## Objectif 
Le but de ce module est de découper un fichier CityGML (.gml) et de produire un fichier CityGML contenant les données contenues dans la zone définie en paramètre. 

## Fonctionnement

### Exécution
```sh
cd /path/to/executable
./<executable> [MYFILE.gml] --cut
```
- [MYFILE.gml] : fichier CityGML

### Déroulement

Ce module a été repris du logiciel [3DUse](https://github.com/VCityTeam/3DUSE).

Données en entrée : 
* fichier CityGML
* xmin : minimum sur l'axe X de la zone à découper
* ymin : minimum sur l'axe Y de la zone à découper
* xmax : maximum sur l'axe X de la zone à découper
* ymax : maximum sur l'axe Y de la zone à découper

### ⚠️Important ⚠️

* Le fichier CityGML en entrée doit avoir des `<gml:posList></gml:posList>` pour représenter les données des sommets (et non des `<gml:pos></gml:pos>`)

## Fonctionnalités du module

| Tâches                                                                | Status | Commentaires |
| :---                                                                  |:---:   | :---         |
| Spécifier un dossier où mettre le fichier produit                     | 🔲 | // TODO |
| Copier les fichiers de texture                                        | 🚧 | Remplacer la dépendance à QT pour la gestion des répertoires/fichiers |


## Screenshots