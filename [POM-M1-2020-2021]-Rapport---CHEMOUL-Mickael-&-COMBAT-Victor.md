<details>
<summary> # Brouillon </summary>

# Brouillon

## Plan

<details>
<summary> Introduction et contexte </summary>

### Introduction et contexte

* Rappeler le contexte du projet : master 1, POM, Datagora, encadré par Gilles GESQUIERE et Corentin GAUTIER

</details>

<details>
<summary> Méthodologie de travail </summary>

### Méthodologie de travail

* Rappeler la méthodologie de travail : 
  * methode agile, weekly (lien)
  * point d'honneur sur la documentation de notre travail tout au long du projet
  * outil de communication (Discord)
  * lien avec les autres projets (Legonizer et Ville Minecraft)

</details>

<details>
<summary> Travail réalisé </summary>

### Travail réalisé

<details>
<summary> 1. Travail de recherche </summary>

#### 1. Travail de recherche

* recherche sur le format CityGML, annexe : [CityGML](CityGML)
* recherche sur les formats supportés par Unity
* analyse de 3DUse pour éventuellement reprendre des parties qui nous intéressent, annexe : [3DUse](3DUSE)

</details>

<details>
<summary> 2. Récupération du parser CityGML de 3DUse </summary>

#### 2. Récupération du parser CityGML de 3DUse

* expliquer ce choix : 
  * gain de temps de développement par rapport à créer un parser directement dans Unity, le format CityGML peut avoir beaucoup de type de noeud différent, par conséquent cela prendrait énormément de temps de traiter tous les cas, 3DUse a déjà un parser qui gère énormément de cas
  * meilleure maintenabilité : se détacher d'Unity pour le parsing permet d'utiliser ce parser pour divers environnement
* parler de la structure de données `CityModel` ❓ 

</details>

<details>
<summary> 3. Choix du format 3D utilisé </summary>

#### 3. Choix du format 3D utilisé

* faire la transition avec le fait qu'Unity ne supporte pas le CityGML nativement, donc il faut passer par un format intermédiaire
* résumer l'étude (comparatif) des formats 3D, annexe : [Formats 3D](Formats_fichiers_3D)
* expliquer le choix du format OBJ, annexe : [Format OBJ](OBJ_format)
  * présenter rapidement le format
  * points forts / points faibles
* choses à dire sur la partie textures ❓ 

</details>

<details>
<summary> 4. Découpage en morceaux (_chunks_) </summary>

#### 4. Découpage en morceaux (_chunks_)

* expliquer pourquoi c'est important
  * performance
  * fichier CityGML très gros, peut être utile de découper pour travailler sur une zone précise
* présenter l'étude du problème, annexe : [Découpage d'un fichier CityGML](Découpage-intelligent-d'un-fichier-CityGML)
* solution choisie : après discussion lors du weekly (//TODO: trouver le lien du weekly 🥵)
  * solution dans 3DUse : découpage du `CityModel` avec assignation des centres de gravité

</details>

</details>

<details>
<summary> Résultats obtenus </summary>

#### Résultats obtenus

* expliquer rapidement le process d'importation dans Unity pour donner du contexte (importer les textures, puis .obj et .mtl)
* mettre les images 😃 , annexe : [Galerie](Galerie)
* mettre le lien vers les vidéos Youtube

</details>

<details>
<summary> Conclusion et ouverture </summary>

#### Conclusion et ouverture

* conclure sur les résultats obtenus
* ouverture : ⚠️ AU CHOIX EN FONCTION DE LA LONGUEUR DU RAPPORT
  * remise en question du choix du format OBJ
    * //TODO
  * découpage en chunks c'est bien, mais pour vraiment améliorer les performances il est nécessaire de pouvoir les charger/décharger dynamiquement
* retours personnels du projet 
  * satisfaction du travail accompli
  * encadrement et suivi du projet
  * 

</details>

</details>

<hr>

<!-- =========== REDACTION =========== -->

<!--  -->
<p align="center">
  <h3 align="center"> <i> Rapport de POM 2020 - 2021 </i> </h2>

  <h1 align="center"> Représentation de la ville dans des moteurs de jeux </h1>

  <p align="center">
    <b> CHEMOUL Mickael (<i>11500326</i>) & COMBAT Victor (<i>11608446</i>) </b>
  </p>
  <!--
  <p align="center">
   <img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/galerie/lyon_1er_opera.PNG" alt="" width="300">
   <img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/galerie/lyon_3eme.PNG" alt="" width="300">
  </p>
  <p align="center">
   <img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/galerie/lyon_5eme_fourviere_02.PNG" alt="" width="300">
   <img src="https://github.com/VCityTeam/DA-POM/blob/main/documentation/screenshots/galerie/mont_d_or.PNG" alt="" width="300">
  </p>
  -->
</p>


## Table des matières

* ### [Introduction et contexte](#)
* ### [Méthodologie de travail](#)
* ### [Travail réalisé](#)
  * #### [1. Travail de recherche](#)
  * #### [2. Récupération du parser CityGML de 3DUse](#)
  * #### [3. Choix du format 3D utilisé](#)
  * #### [4. Découpage en morceaux (_chunks_)](#)
* ### [Résultats obtenus](#)
* ### [Conclusion et ouverture](#)


## Introduction et contexte

Dans le cadre de l'UE Projet pour l'Orientation en Master (POM) du second semestre de Master 1 Informatique à l'Université Claude Bernard Lyon 1, nous avons travaillé sur un projet d'une durée de 4 mois dont l'objectif est de _représenter la ville dans des moteurs de jeux_, plus particulièrement le moteur de jeu Unity. Ce projet s'inscrit dans le cadre du projet DatAgora et a été encadré par Gilles GESQUIERE et Corentin GAUTIER.

### Le projet DatAgora

❗ TODO

## Méthodologie de travail

La méthodologie de travail employé durant ce projet est une méthodologie agile, avec la mise en place de réunions hebdomadaires (_weekly minutes_) ayant pour objectif de faire un récapitulatif du travail réalisé au cours de la semaine et de prévoir le travail de la semaine suivante. Ces _weekly minutes_ ont été réalisé via l'outil de communication Discord.

Pour assurer la pérennité de notre travail, celui ci a été soigneusement documenté dans la partie [wiki](https://github.com/VCityTeam/DA-POM-VilleUnity/wiki) de ce dépôt GitHub.

## Travail réalisé

### 1. Travail de recherche

Dans un premier temps, nous avons dû effectuer des recherches sur les données que nous allions utiliser. Nos encadrants nous ont alors orienté vers les données de la ville de Lyon, trouvable en libre accès ici : https://data.grandlyon.com/recherche?q=maquette%203d&sort=-relevance.

Ces données ont été trié par commune, chacune étant une archive compressée et contenant des textures, ainsi que des fichiers au format CityGML des bâtiments, des ponts et du terrain.

❗ TODO: image montrant le contenu d'une archive

#### CityGML


