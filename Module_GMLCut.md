# GMLCut

## Objectif 
Le but de ce module est de découper un fichier CityGML (.gml) et de produire un fichier CityGML contenant les données dans la zone définie en paramètre. 

## Fonctionnement

### Exécution
```sh
cd /path/to/executable
./<executable> [MYFILE.gml] --cut xmin ymin xmax ymax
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
* Il ne doit y avoir AUCUN vecteur représentant la position d'un sommet à 0, donc aucun groupe de 3 coordonnées dans les `<gml:posList>` doit être à 0

## Fonctionnalités du module

| Tâches                                                                | Status | Commentaires |
| :---                                                                  |:---:   | :---         |
| Spécifier un dossier où mettre le fichier produit                     | 🔲 | // TODO |
| Copier les fichiers de texture                                        | 🚧 | Remplacer la dépendance à QT pour la gestion des répertoires/fichiers |


## Screenshots _(après la conversion en .obj)_

Fichier CityGML utilisé : https://github.com/VCityTeam/DA-POM/blob/gmlsplit/data/citygml/sandbox_houses_002.gml

* 1ère image: CityGML non découpé
* 2ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 0 0 250 250`
* 3ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 100 100 200 200`

<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002.PNG" width="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002_0x0-250x250.PNG" width="250px">
<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002_100x100-200x200.PNG" width="250px">