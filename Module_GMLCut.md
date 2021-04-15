# GMLCut

## Objectif 
Le but de ce module est de découper des données CityGML en tuile, soit en découpant directement le fichier CityGML et produit un autre fichier CityGML, soit en passant par la structure de données `CityModel` et produit un `CityModel` représentant les données de la tuile. 

## Fonctionnement

### Exécution
```sh
cd /path/to/executable
./<executable> [MYFILE.gml] --cut xmin ymin xmax ymax [OPTION]
```
- [MYFILE.gml] : fichier CityGML
- [OPTION] : "ASSIGN" pour choisir le découpage via le `CityModel` et assigner les bâtiments en fonction de leur centre de gravité

### Déroulement

Le code de ce module a été repris (et légèrement adapté) du logiciel [3DUse](https://github.com/VCityTeam/3DUSE).

Données en entrée : 
* fichier CityGML
* xmin : minimum sur l'axe X de la zone à découper
* ymin : minimum sur l'axe Y de la zone à découper
* xmax : maximum sur l'axe X de la zone à découper
* ymax : maximum sur l'axe Y de la zone à découper

### ⚠️Important ⚠️

#### Découpage du fichier CityGML
* Le fichier CityGML en entrée doit avoir des `<gml:posList></gml:posList>` pour représenter les données des sommets (et non des `<gml:pos></gml:pos>`)
* Il ne doit y avoir AUCUN vecteur représentant la position d'un sommet à 0, donc aucun groupe de 3 coordonnées dans les `<gml:posList>` doit être à 0

#### Découpage du `CityModel`
* Dépendance de la bibliothèque [GDAL](https://gdal.org/index.html)
* 💥 Problème lors de la compilation avec Visual Studio 2017/2019 : `xsd.exe s'est arrété avec le code 1.`
* ✔️ Solution (pas super propre...) : suppression des fichiers posant problèmes (cf. [commit](https://github.com/VCityTeam/DA-POM/commit/d86a1abb1c03fd78d8fc400d6f8d79eb7a79e6f3) )
* 💥 Problème lors de l'exécution : `Critical error detected c0000374` (corruption de la mémoire ?) intervient lorsqu'un pointeur sur une classe de GDAL est nettoyé
* Le fichier CityGML en entrée doit avoir des `WallSurface`, `RoofSurface` et/ou `GroundSurface`

## Fonctionnalités du module

| Tâches                                                                | Status | Commentaires |
| :---                                                                  |:---:   | :---         |
| Spécifier un dossier où mettre le fichier produit                     | 🔲 | // TODO |
| Copier les fichiers de texture                                        | 🚧 | Remplacer la dépendance à QT pour la gestion des répertoires/fichiers |


## Screenshots _(après la conversion en .obj)_

### Découpage du fichier CityGML
Fichier CityGML utilisé : https://github.com/VCityTeam/DA-POM/blob/gmlsplit/data/citygml/sandbox_houses_002.gml

* 1ère image: CityGML non découpé
* 2ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 0 0 250 250`
* 3ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 100 100 200 200`

<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002.PNG" width="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002_0x0-250x250.PNG" width="250px">
<img src="https://github.com/VCityTeam/DA-POM/blob/gmlsplit/documentation/screenshots/gmlcut/sandbox_houses_002_100x100-200x200.PNG" width="250px">

### Découpage du `CityModel` avec assignation des bâtiments en fonction de leur centre de gravité

🚧 TODO