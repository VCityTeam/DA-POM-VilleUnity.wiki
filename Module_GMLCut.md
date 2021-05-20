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
- [OPTION] : "CUT" pour choisir le découpage du fichier CityGML
  * Par défaut : découpage du CityModel avec assignation des bâtiments en fonction des centre de gravité et transformation en fichier OBJ

### Déroulement

Le code de ce module a été repris (et légèrement adapté) du logiciel [3DUse](https://github.com/VCityTeam/3DUSE).

Données en entrée : 
* fichier CityGML
* xmin : minimum sur l'axe X de la zone à découper
* ymin : minimum sur l'axe Y de la zone à découper
* xmax : maximum sur l'axe X de la zone à découper
* ymax : maximum sur l'axe Y de la zone à découper
* "CUT" : active le mode découpe du fichier CityGML

### ⚠️Important ⚠️

#### Découpage du fichier CityGML (mode "CUT")
* Le fichier CityGML en entrée doit avoir des `<gml:posList></gml:posList>` pour représenter les données des sommets (et non des `<gml:pos></gml:pos>`)
* Il ne doit y avoir AUCUN vecteur représentant la position d'un sommet à 0, donc aucun groupe de 3 coordonnées dans les `<gml:posList>` doit être à 0

#### Découpage du `CityModel` (mode par défaut)
* Dépendance de la bibliothèque [GDAL](https://gdal.org/index.html)
* 💥 Problème lors de la compilation avec Visual Studio 2017/2019 : `xsd.exe s'est arrété avec le code 1.`
* ✔️ Solution (pas super propre...) : suppression des fichiers posant problèmes (cf. [commit](https://github.com/VCityTeam/DA-POM/commit/d86a1abb1c03fd78d8fc400d6f8d79eb7a79e6f3) )
* 💥 Problème lors de l'exécution : `Critical error detected c0000374` (corruption de la mémoire ?) intervient lorsqu'un pointeur sur une classe de GDAL est nettoyé
* ✔️ Solution : remplacer le code de création et destruction des classes GDAL/OGR
```c++
/* ..:: Instanciation d'une classe OGR ::.. */
//OGRPolygon* PolyTile = new OGRPolygon;
OGRPolygon* PolyTile = (OGRPolygon*)OGRGeometryFactory::createGeometry(wkbPolygon); // OK !

/* ..:: Destruction d'une classe OGR ::.. */
//delete PolyTile;
OGRGeometryFactory::destroyGeometry(PolyTile); // OK !

```
* Source : https://trac.osgeo.org/gdal/ticket/5045 

<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/prevent_error_gdal_ogr.PNG">

* Doc GDAL (createGeometry) : https://gdal.org/doxygen/classOGRGeometryFactory.html#ae4887e270d5099357f9a19b1eda6027a

<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/gmlcut/doc_gdal_create_geometry.PNG">

* Doc GDAL (destroyGeometry) : https://gdal.org/doxygen/classOGRGeometryFactory.html#aae001086e26985d95c36ccd255a8c6d5

<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/doc_gdal_destroy_geometry.PNG">

## Fonctionnalités du module

| Tâches                                                                | Status | Commentaires |
| :---                                                                  |:---:   | :---         |
| Ajout par rapport à la version de 3DUse : supporte `ReliefFeature`, `WaterBody`, `Building`, `BuildingPart`, `RoofSurface`, `WallSurface`, `GroundSurface`, `Bridge` | ✅ | Les `Building` doivent être composé de `RoofSurface`, `WallSurface` et/ou `GroundSurface`. Le `BuildingPart` fonctionne uniquement si un `Building` en possède un seul. |
| Généralisation de la fonction `assign`                                | ❌ | Impossible de généraliser cette fonction, du moins en l'état actuel, obligé de tester chaque cas, difficile à maintenir à l'avenir ... |
| Spécifier un dossier où mettre le fichier produit                     | 🔲 | // TODO |
| Copier les fichiers de texture                                        | 🚧 | Remplacer la dépendance à QT pour la gestion des répertoires/fichiers |


## Screenshots _(après la conversion en .obj)_

### Découpage du fichier CityGML
Fichier CityGML utilisé : https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/data/citygml/sandbox_houses_002.gml

* 1ère image: CityGML non découpé
* 2ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 0 0 250 250 CUT`
* 3ème image: `./citygmltool.exe /path/to/sandbox_houses_002.gml --cut 100 100 200 200 CUT`

<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_002.PNG" width="300px">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_002_0x0-250x250.PNG" width="250px">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_002_100x100-200x200.PNG" width="250px">

### Découpage du `CityModel` avec assignation des bâtiments en fonction de leur centre de gravité
Fichier CityGML utilisé : https://github.com/VCityTeam/DA-POM/blob/gmlsplit/data/citygml/sandbox_houses_003.gml (avec sémantique WallSurface, etc)

`./citygmltool.exe /path/to/sandbox_houses_003.gml --cut 0 0 250 250`

<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_003_0x0-250x250_assign.PNG" width="350px">