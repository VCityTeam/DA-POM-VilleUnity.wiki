# GMLSplit

## Objectif 
Le but de ce module est de découper un fichier CityGML (.gml), donné en entrée, en plusieurs fichiers OBJ représentants les tuiles découpées. 

## Fonctionnement

### Exécution
```sh
cd /path/to/executable
./<executable> [MYFILE.gml] --split x y [OPTIONS]
```
- [MYFILE.gml] : fichier CityGML
- x : taille de la tuile sur l'axe X
- y : taille de la tuile sur l'axe Y
- [OPTIONS] : 
  - dossier de location (ex: `monDossier` ou `monDossier/`)

### Déroulement

Ce module va découper un fichier CityGML (après construction de la structure de données CityModel) en plusieurs tuiles de taille définit en paramètres d'entrée. Il utilise le module [GMLCut](Module_GMLCut) en interne.

## Screenshots

Testé sur Bron, on peut voir les _chunks_ sélectionné en bleu.

```sh
# Taille de tuile : 500x500
citygmltool.exe /path/to/BRON_BATI_2018.gml --split 500 500
```

<p align="center">
  <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlsplit/split_bron_bati_2018.PNG">
</p>

```sh
# Taille de tuile : 500x500
citygmltool.exe /path/to/BRON_TIN_2018.gml --split 500 500
```

<p align="center">
  <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlsplit/split_bron_tin_2018.PNG">
</p>