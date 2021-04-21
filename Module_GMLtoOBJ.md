# GMLtoOBJ

## Objectif 
Le but de ce module est de générer à partir d'un fichier `.gml` qui a été convertis, au préalable, en `cityModel` en un fichier `.obj`.

## Fonctionnement
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --obj [OPTIONS]
```
- [MYFILE.gml] : fichier gml (ex: `D:/Users/Me/Desktop/maison.gml`)
- [OPTIONS] : 
  - fichier de location (ex: `monDossier` ou `monDossier/`)
  - Nom du fichier obj de sortie (ex: `myObject.obj`)
  - Chemin + nom du fichier obj de sortie (ex: `monDossier/myObject.obj`) ⚠️ _Tous les dossiers parcourus doivent déjà exister_ ⚠️

### Déroulement

#### Pré-requis : **`CityModel`** obtenu en sortie du module **`XMLParser`**

Le processus se déroule de la façon suivante : 
* Étape n°1 : Pour chaque enfants **`CityObject`** du **`CityModel`**
  * Étape n°2 : Pour un **`CityObject`** donné : 
    * si il n'a pas d'enfants : traitement des **`Geometry`**
      * enregistrement des données dans le fichier de sortie (cf. [format OBJ](OBJ_format) )
    * si il a des enfants : appel récursif, retour à l'Étape n°1, pour chaque enfants **`CityObject`** du **`CityObject`** courant

## Fonctionnalités du module

| Tâches                                                                | Status | Commentaires |
| :---                                                                  |:---:   | :---         |
| Spécifier un dossier en argument de la CLI                            | ✅     | Possibilité de spécifier un dossier en argument de la CLI où mettre les fichiers .obj créés. **Fonctionne uniquement avec un seul dossier, ex: XXX/ fonctionnera mais pas XXX/YYY/** |
| Spécifier le nom du fichier de sortie `.obj`                          | ✅     | Possibilité de spécifier un nom pour le fichier .obj créé en argument de la CLI. **ex: /path/to/test.obj ne fonctionnera que si tous les dossiers intermédiaires existent.** |
| Corriger le problème de coordonnées (centrer sur 0)                   | ✅     | Solution: soustraire les coordonnées de la boîte englobante contenu dans le fichier CityGML |
| Corriger le problème de rotation dans unity (-90° sur l'axe x)        | ✅     | Inversion des coordonnées (x,y,z) en (y,z,x) => rotation et normales correctes dans unity |
| Gérer les normales                                                    | ✅     | Testé avec 208_EGLISE_ECULLY.gml |
| Gérer les fichiers avec des Bridge                                    | ✅     | Testé avec VAULX_EN_VELIN_PONT_2018.gml |
| Gérer les fichiers avec plusieurs batiments (Building / BuildingPart) | ✅     | Testé avec une version modifié de LYON_1ER_BATI_2015.gml |

## Textures
### Objectif
L'étape de génération de l'`obj` étant terminé, nous devons maintenant nous occuper des textures.
### Déroulement
 - Ajout des coordonnées de textures dans le fichier `obj`
 - Ajout des normales dans le fichier `obj`
 - liaison des faces avec les coordonées de textures et les normales dans le fichier `obj`
 - création du fichier `mtl` automatiquement (dans le meme dossier que le fichier `obj`)
 - Liaison du fichier `obj` avec le fichier `mtl`

## Unity
### Objectif
Le but principal de ce module, était de générer les fichier nécessaire afin de pouvoir importer le model 3D dans [Unity](https://unity.com/fr).
### Déroulement
Une fois l'`obj` et le `mtl` générés grace à ce module, il suffit d'importer dans unity, d'abord le fichier des textures et le `mtl` et ensuite l'`obj`.
### Example
Executer : 
```sh
.\POM-Project.exe .\ECULLY_TIN_2015.gml --obj output/EcullyTIN.obj
```
Importer ensuite, le dossier des textures possédant les `JPEG`, ainsi que `EcullyTIN.mtl` dans Unity. <br>
Ensuite, importer `EcullyTIN.obj` dans unity.
## Screenshots

<h2 align="center"> Écully - Église </h2>

<p align="center">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_ecully/11-03-2021_eglise_ecully_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_ecully/11-03-2021_eglise_ecully_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_ecully/11-03-2021_eglise_ecully_003.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_ecully/12-03-2021_eglise_ecully_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_ecully/12-03-2021_eglise_ecully_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_ecully/12-03-2021_eglise_ecully_003.PNG" alt="Gif" width="33%" height="300px">
</p>

<h2 align="center"> Écully - Mairie </h2>

<p align="center">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/mairie_ecully/11-03-2021_mairie_ecully_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/mairie_ecully/11-03-2021_mairie_ecully_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/mairie_ecully/11-03-2021_mairie_ecully_003.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/mairie_ecully/12-03-2021_mairie_ecully_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/mairie_ecully/12-03-2021_mairie_ecully_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/mairie_ecully/12-03-2021_mairie_ecully_003.PNG" alt="Gif" width="33%" height="300px">
</p>

<h2 align="center"> Vaulx-en-Velin - Église </h2>

<p align="center">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_vaulx_en_velin/11-03-2021_eglise_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_vaulx_en_velin/11-03-2021_eglise_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/eglise_vaulx_en_velin/11-03-2021_eglise_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_vaulx_en_velin/12-03-2021_eglise_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_vaulx_en_velin/12-03-2021_eglise_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/eglise_vaulx_en_velin/12-03-2021_eglise_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="300px">
</p>

<h2 align="center"> Vaulx-en-Velin - Chateau d'eau </h2>

<p align="center">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="450px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="450px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="450px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="450px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="450px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="450px">
</p>