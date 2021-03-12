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

## TODO
- Spécifier un dossier :white_check_mark:
- Spécifier le nom du `.obj` :white_check_mark:
- Corriger le problème de coordonnées (centrer sur 0) :white_check_mark:
- corriger le problème de rotation dans unity (-90° sur l'axe x)

## Screenshots

#### Mairie Vaulx-en-Velin (11/03/2021)

![mairie_vaulx_en_velin](https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/mairie_vaulx_en_velin.PNG)
