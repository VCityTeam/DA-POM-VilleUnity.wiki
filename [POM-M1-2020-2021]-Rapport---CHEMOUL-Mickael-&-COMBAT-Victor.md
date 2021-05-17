# Brouillon

## Plan

### Introduction et contexte

* Rappeler le contexte du projet : master 1, POM, Datagora, encadré par Gilles GESQUIERE et Corentin GAUTIER

### Méthodologie de travail

* Rappeler la méthodologie de travail : methode agile, weekly (lien), outil de communication (Discord), lien avec les autres projets (Legonizer et Ville Minecraft)

### Travail réalisé

#### 1. Travail de recherche

* recherche sur le format CityGML, annexe : [CityGML](CityGML)
* recherche sur les formats supportés par Unity
* analyse de 3DUse pour éventuellement reprendre des parties qui nous intéressent, annexe : [3DUse](3DUSE)

#### 2. Récupération du parser CityGML de 3DUse

* expliquer ce choix : 
  * gain de temps de développement par rapport à créer un parser directement dans Unity, le format CityGML peut avoir beaucoup de type de noeud différent, par conséquent cela prendrait énormément de temps de traiter tous les cas, 3DUse a déjà un parser qui gère énormément de cas
  * meilleure maintenabilité : se détacher d'Unity pour le parsing permet d'utiliser ce parser pour divers environnement
* parler de la structure de données `CityModel` ❓ 

#### 3. Choix du format 3D utilisé

* faire la transition avec le fait qu'Unity ne supporte pas le CityGML nativement, donc il faut passer par un format intermédiaire
* résumer l'étude (comparatif) des formats 3D, annexe : [Formats 3D](Formats_fichiers_3D)
* expliquer le choix du format OBJ, annexe : [Format OBJ](OBJ_format)
  * présenter rapidement le format
  * points forts / points faibles

#### 4. Découpage en morceaux (_chunks_)

*