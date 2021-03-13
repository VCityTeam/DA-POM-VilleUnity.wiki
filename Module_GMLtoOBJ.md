# GMLtoOBJ

## Objectif 
Le but de ce module est de générer à partir d'un fichier `.gml` qui a été convertis, au préalable, en `cityModel` en un fichier `.obj`.

## Fonctionnement
### Exécution
```sh
cd DA-POM/x64/Debug
./POM-Project.exe [MYFILE.gml] --obj [OPTIONS]
```
### Déroulement
Le module parcourt le `citymodel` qui à été généré à partir du module `XMLParser`. <br>
Il construit ensuite le fichier `.obj` selon [ce format](OBJ_format)

## Fonctionnalités du module

| Tâches                                                                               | Status    |
| :---                                                                                 |    :---:  |
| Spécifier un dossier                                                                 |     ✅    |
| Spécifier le nom du fichier de sortie `.obj`                                         |     ✅    |
| Corriger le problème de coordonnées (centrer sur 0)                                  |     ✅    |
| Corriger le problème de rotation dans unity (-90° sur l'axe x)                       |     🚧    |
| Gérer les fichiers avec des Ponts                                                    |     🔲    |
| Gérer les fichiers avec plusieurs batiments (Building / BuildingPart)                |     🔲    |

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
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/11-03-2021/chateau_eau_vaulx_en_velin/11-03-2021_chateau_eau_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_001.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_002.PNG" alt="Gif" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/12-03-2021/chateau_eau_vaulx_en_velin/12-03-2021_chateau_eau_vaulx_en_velin_003.PNG" alt="Gif" width="33%" height="300px">
</p>