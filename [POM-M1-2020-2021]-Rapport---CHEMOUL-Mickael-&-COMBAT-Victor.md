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
  <h1 align="center"> Représentation de la ville dans des moteurs de jeux (<i>Unity</i>) </h1>

  <h3 align="center"> <i> Rapport de POM 2020 - 2021 </i> </h3>
  <p align="center">
    <b> CHEMOUL Mickael (<i>11500326</i>) & COMBAT Victor (<i>11608446</i>) </b>
  </p>
  ❗ TODO: Résumé

  <b> Mots-clés : ville virtuelle, CityGML, OBJ, Unity
</p>


## Table des matières

* [Introduction et contexte](#intro)
* [Méthodologie de travail](#methodologie)
* [Travail réalisé](#travail)
  * [1. Travail de recherche](#t1)
  * [2. Récupération du parser CityGML de 3DUse](#t2)
  * [3. Choix du format 3D utilisé](#t3)
  * [4. Découpage en morceaux (_chunks_)](#t4)
* [Résultats obtenus](#resultat)
* [Conclusion](#conclusion)

## Table des figures

* [Figure 1 : extrait du weekly du 15/04/2021](#figure-1)
* [Figure 2 : exemple d'archive des données pour Lyon 4ème](#figure-2)
* [Figure 3 : exemple d'un noeud de type 'RoofSurface' (toit) composé d'un 'Polygon' composé de coordonnées 3D](#figure-3)
* [Figure 4 : structure de données 'CityModel'](#figure-4)
* [Figure 5 : exemple d'un fichier OBJ (.obj) représentant un cube simple](#figure-5)
* [Figure 6 : visualisation du fichier cube.obj précédent](#figure-6)
* [Figure 7 : exemple d'une texture](#figure-7)
* [Figure 8 : exemple d'un fichier MTL (.mtl)](#figure-8)
* [Figure 9 : résultat de la conversion en OBJ d'un bâtiment CityGML texturé](#figure-9)
* [Figure 10 : schéma découpage solution 1](#figure-10)
* [Figure 11 : plusieurs chunks OBJ](#figure-11)
* [Figure 12 : schéma découpage solution 2](#figure-12)
* [Figure 13 : à gauche le bâtiment initial, à droite le résultat du découpage](#figure-13)
* [Figure 14 : découpage totale en tuiles du terrain de la commune de Bron](#figure-14)
* [Figure 15 : structure à respecter pour l'importation dans Unity](#figure-15)
* [Figure 16 : Lyon 1er - Hôtel de ville, Place des Terreaux et Musée des Beaux-Arts](#figure-16)
* [Figure 17 : Lyon 3ème](#figure-17)
* [Figure 18 : Lyon 5ème - La Basilique Notre Dame de Fourvière](#figure-18)

## Introduction et contexte <a name="intro"/>

Dans le cadre de l'UE Projet pour l'Orientation en Master (POM) du second semestre de Master 1 Informatique à l'Université Claude Bernard Lyon 1, nous avons travaillé sur un projet d'une durée de 4 mois dont l'objectif est de _représenter la ville dans des moteurs de jeux_, plus particulièrement le moteur de jeu Unity. Ce projet s'inscrit dans le cadre du projet DatAgora et a été encadré par Gilles GESQUIERE et Corentin GAUTIER.

### Le projet DatAgora

La prise de décision politique, économique ou sociale doit de plus en plus s'appuyer sur des données tout en mobilisant une approche interdisciplinaire. Le volume des données reste bien sûr un défi (données de grande taille) mais la nature multi-sources est également importante pour trouver le bon ensemble de données, l'associer à celles qui existent déjà et l'enrichir avec une modélisation et un apprentissage adaptés à un domaine donné. Il s'agit d'un défi scientifique, technique, organisationnel et humain. La complexité et la diversité des données signifient également que nous devons atteindre une échelle appropriée en termes de traitement, de visualisation et de capacités de collaboration autour de ces données. Ainsi, des initiatives ont déjà été proposées dans le passé, à l'échelle internationale, mais aussi en France, pour créer des lieux dédiés aux données et à leurs représentations. Il s'agit généralement de très grandes infrastructures. Dans l'approche proposée ici, nous mobilisons les données dans des processus d'aide à la décision, qui nécessitent une compréhension et une contextualisation préalables. A court terme, nous voulons créer un nouveau lieu de rencontre local autour des données. Contrairement aux approches proposées dans CAVE (environnements immersifs), nous choisissons de travailler sur des dispositifs peu coûteux qui peuvent être facilement dupliqués en plusieurs endroits, et installés rapidement de manière simple.

L'objectif est de donner la possibilité de mobiliser les données et de proposer différentes modalités de visualisation. Il s'agit également d'observer et de mettre en œuvre de nouvelles méthodes de médiation des données, ou d'observer cette médiation. Il est alors nécessaire de fournir de nouveaux outils (numériques) pour aider dans ces processus de médiation. L'originalité des approches est que les groupes de chercheurs participant au réseau sont issus de plusieurs disciplines, ce qui permet un croisement des expertises scientifiques autour d'un même dispositif. Ils fournissent également de nouveaux moyens de médiation des données avec des expériences basées initialement sur des travaux de recherche (modélisation, visualisation, médiation, sciences des données, etc.) ). En rendant ces expériences disponibles dans un lieu physique, ils ont permis de réunir des experts (en mobilité, par exemple) et de les faire échanger sur les scénarios proposés, tout en rendant transparentes les considérations techniques préalables.

Le public cible est assez large. L'objectif est de permettre aux étudiants, aux chercheurs ou aux enseignants de mobiliser les salles pour être des utilisateurs, des experts ou des développeurs de nouvelles stations. Le choix de traiter les problèmes de manière multidisciplinaire permet de faire appel à des experts en SHS, SPI ou en sciences de l'environnement. Le déploiement d'une salle dédiée à la métropole lyonnaise (Urban Lab Erasme) ou aux entreprises est actuellement à l'étude. Les expériences réalisées devraient également servir à accroître la visibilité du site, ainsi qu'à des activités de vulgarisation scientifique. Par exemple, il serait possible de concevoir des animations telles que "données et vie privée", "données et mobilité", "interactions de rencontre", etc.

## Méthodologie de travail <a name="methodologie"/>

La méthodologie de travail employé durant ce projet est une méthodologie agile, avec la mise en place de réunions hebdomadaires (_weekly minutes_) ayant pour objectif de faire un récapitulatif du travail réalisé au cours de la semaine et de prévoir le travail de la semaine suivante. Ces _weekly minutes_ ont été réalisé via l'outil de communication Discord.

<a name="figure-1"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/img_rapport/extrait_weekly_15-04-2021.png"
     width="600"/>
  <p align="center"> <b> <i> Figure 1 : extrait du weekly du 15/04/2021 </i> </b> </p>
</p>

Pour assurer la pérennité de notre travail, celui ci a été soigneusement documenté dans la partie [wiki](https://github.com/VCityTeam/DA-POM-VilleUnity/wiki) de ce dépôt GitHub.

## Travail réalisé <a name="travail"/>

### 1. Travail de recherche <a name="t1"/>

Dans un premier temps, nous avons dû effectuer des recherches sur les données que nous allions utiliser. Nos encadrants nous ont alors orienté vers les données de la ville de Lyon, trouvable en libre accès ici : https://data.grandlyon.com/recherche?q=maquette%203d&sort=-relevance.

Ces données ont été trié par commune, chacune étant une archive compressée et contenant des textures, ainsi que des fichiers au format CityGML des bâtiments, des ponts et du terrain.

<a name="figure-2"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/img_rapport/archive_data_lyon4.png"
     width="500"/>
  <p align="center"> <b> <i> Figure 2 : exemple d'archive des données pour Lyon 4ème </i> </b> </p>
</p>

#### CityGML

Le format CityGML est né de l'[Open Geospatial Consortium](https://www.ogc.org/standards/citygml), c'est un format basé XML donc possède une structure arborescente. Il permet de représenter des données de géométries, de topologies et d'apparence à l'aide de textures. Le gros point fort de ce format est qu'il permet de rajouter de la sémantique aux données citées précédemment. Par exemple, on peut savoir qu'un ensemble de sommets correspond à un toit ou à un mur d'un bâtiment.

<a name="figure-3"/>
<p align="center">

```xml

<bldg:RoofSurface gml:id="UUID_f8f0e004-931b-4042-a05d-a68ab6ee1fe9">
  <bldg:lod2MultiSurface>
    <gml:MultiSurface gml:id="UUID_bc3ae13f-eebc-47d5-a1cf-1ee96415271b" srsName="EPSG:3946" srsDimension="3">
      <gml:surfaceMember>
        <gml:Polygon gml:id="UUID_863d409b-054f-47f1-8210-774312f813e7">
          <gml:exterior>
            <gml:LinearRing gml:id="UUID_0ae3485f-4cc6-4641-81fe-19aebe1e61a8">
              <gml:posList>
                1842115.5702939557  5174539.11708393   188.43191585539438
                1842113.8417439559  5174535.83350493   190.14340152864577
                1842113.3567359557  5174536.102829932  190.1413677908372
                1842112.8642879557  5174535.140975932  190.63964416547202
                1842119.1098519557  5174531.880884934  190.58155732228616
                1842121.2520509558  5174536.204998931  188.35731952535673
                1842115.5702939557  5174539.11708393   188.43191585539438
              </gml:posList>
            </gml:LinearRing>
          </gml:exterior>
        </gml:Polygon>
      </gml:surfaceMember>
    </gml:MultiSurface>
  </bldg:lod2MultiSurface>
</bldg:RoofSurface>

```

<p align="center"> <b> <i> Figure 3 : exemple d'un noeud de type 'RoofSurface' (toit) composé d'un 'Polygon' composé de coordonnées 3D </i> </b> </p>
</p>

Après avoir bien appréhendé les données au format CityGML, la prochaine étape a été de se renseigner sur les formats de données 3D supportés par Unity. En effet, Unity ne supporte pas le format CityGML nativement, ainsi, l'objectif étant de représenter ces données directement dans Unity, celui ci doit pouvoir lire ces données, il y a alors deux possibilités : 
* Créer un _parser_ intégré à Unity qui va lire et traiter les données CityGML
* Créer un _parser_ externe et convertir les données CityGML dans un format intermédiaire qu'Unity pourra traiter

Pour nous aider dans ce choix, nos encadrants nous ont orienté vers le logiciel [3DUse](https://github.com/VCityTeam/3DUSE), qui a été développé il y a quelques années par l'équipe de recherche de Gilles GESQUIERE, et embarque un _parser_ CityGML pour ensuite effectuer divers traitement sur les données obtenues.

De ce fait, nous nous sommes attardé sur l'analyse de 3DUse, et notamment sur le _parser_ CityGML embarqué en son sein. Vous pouvez retrouver des éléments importants de notre étude sur 3DUse dans cette annexe : [Analyse de 3DUse _(annexe)_](3DUSE).


### 2. Récupération du _parser_ CityGML de 3DUse <a name="t2"/>

Après étude du _parser_ CityGML de 3DUse, nous avons décidé de le récupérer et de l'isoler au sein de notre projet, et ce pour deux raisons principales.

Premièrement, le format CityGML possède une sémantique très variée (et extensible), par conséquent il y a beaucoup de type de nœud différent comme par exemple : `Building`, `RoofSurface`, `WallSurface`, `Bridge`, `ReliefFeature`, `WaterBody` pour n'en citer que quelques un. Ces nœuds ne seront pas traité de la même façon en fonction de leur sémantique, un `Building` sera différent d'un `Bridge`. Le _parser_ de 3DUse gère déjà un bon nombre de cas, le récupérer nous a fait ainsi gagner un temps de développement considérable.

Deuxièmement, ce _parser_ va construire une structure de données appelé `CityModel` qui sera directement utilisable par la suite. Ce `CityModel` contient toutes les données d'un fichier CityGML, notamment les données de géométries, de sémantiques et d'apparences (textures et matériaux).

<a name="figure-4"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/img_rapport/structure_citymodel.png"
     width="600"/>
  <p align="center"> <b> <i> Figure 4 : structure de données 'CityModel' </i> </b> </p>
</p>

Ayant opté pour la solution impliquant un _parser_ CityGML externe à Unity, nous avons donc dû utiliser le `CityModel` pour convertir les données CityGML en un format qu'Unity peut supporter.


### 3. Choix du format 3D utilisé <a name="t3"/>

Pour choisir un format 3D, nous avons d'abord dû effectuer des recherches sur les formats existants. Une annexe est disponible à ce sujet : [Formats Fichier 3D _(annexe)_](Formats_fichiers_3D).

Deux formats ressortent de cette étude : **FBX (.fbx)** et **OBJ (.obj)**. <br>
Ces deux formats sont majoritairement utilisés dans l'industrie du film et du jeu vidéo. Premièrement, ils sont tous deux pris en charge par Unity. Deuxièmement, ils permettent d'encoder des données de géométrie et de surface, ainsi que des données d'apparence (couleurs et textures). Ils peuvent donc parfaitement répondre à nos besoins de modélisation de bâtiments texturés.

#### Le format OBJ (.obj)

Le format OBJ répond à l'ensemble de nos besoins, et étant un format plus simple à comprendre que le format FBX, nous avons donc choisi de développer un module de conversion en OBJ. Des informations supplémentaires sont disponibles sur la page dédié à [ce module _(annexe)_](Module_GMLtoOBJ).

<a name="figure-5"/>
<p align="center">

```obj
# (Ceci est un commentaire !)
# Exemple : cube.obj
 
o cube # Nom de l'objet

# v [x] [y] [z] : coordonnées d'un sommet
v  0.0  0.0  0.0
v  0.0  0.0  1.0
v  0.0  1.0  0.0
v  0.0  1.0  1.0
v  1.0  0.0  0.0
v  1.0  0.0  1.0
v  1.0  1.0  0.0
v  1.0  1.0  1.0

# vt [u] [v] : coordonnées de textures (entre 0.0 et 1.0)
vt 0.25 0.0
vt 0.5  0.0
vt 0    0.25
vt 0.25 0.25
vt 0.5  0.25
vt 0.75 0.25
vt 0.0  0.5
vt 0.25 0.5
vt 0.5  0.5
vt 0.75 0.5
vt 0.25 0.75
vt 0.5  0.75
vt 0.25 1.0
vt 0.5  1.0

# vn [x] [y] [z] : définition des normales
vn  0.0  0.0  1.0
vn  0.0  0.0 -1.0
vn  0.0  1.0  0.0
vn  0.0 -1.0  0.0
vn  1.0  0.0  0.0
vn -1.0  0.0  0.0

# f [v1/vt1/vn1] [v2/vt2/vn2] [v3/vt3/vn3] : définition des triangles (3 sommets)
# pour chaque sommet : [indice du sommet] / [indice de coordonnées de textures] / [indice de normale]
f  1/11/2  7/14/2  5/12/2
f  1/11/2  3/13/2  7/14/2 
f  1/7/6  4/4/6  3/3/6 
f  1/7/6  2/8/6  4/4/6 
f  3/1/3  8/5/3  7/2/3 
f  3/1/3  4/4/3  8/5/3 
f  5/10/5  7/6/5  8/5/5 
f  5/10/5  8/5/5  6/9/5 
f  1/11/4  5/12/4  6/9/4 
f  1/11/4  6/9/4  2/8/4 
f  2/8/1  6/9/1  8/5/1 
f  2/8/1  8/5/1  4/4/1 
```
 <p align="center"> <b> <i> Figure 5 : exemple d'un fichier OBJ (.obj) représentant un cube simple </b> </i> </p>
</p>

<a name="figure-6"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/img_rapport/exemple_cube_obj.png"
     width="400"/>
  <p align="center"> <b> <i> Figure 6 : visualisation du fichier cube.obj précédent </i> </b> </p>
</p>

#### Le fortmat mtl (.mtl)

Une fois notre objet créé, il est nécessaire de lui associer ses textures. Une texture pour un `obj` peut être sous plusieurs formes. Ici, il s'agira principalement d'image.

<a name="figure-7"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/img_rapport/exemple_texture.jpg"
     width="400"/>
  <p align="center"> <b> <i> Figure 7 : exemple d'une texture </i> </b> </p>
</p>

Afin de pouvoir relier ces textures à notre objet, nous devons générer en plus du `.obj` un fichier au format `mtl`. Grâce à ce fichier de matériaux, et en rajoutant quelques informations dans le `.obj`, l'objet saura où trouver et comment appliquer ses textures.

<a name="figure-8"/>
<p align="center">

```mtl
# Generated MTL object from DA-POM project 2020 
# 

newmtl 18400_51860
Ka 1.000000 1.000000 1.000000
Kd 1.000000 1.000000 1.000000
Ks 0.000000 0.000000 0.000000
Tr 1.000000
illum 1
Ns 0.000000
map_Kd CURIS_AU_MONT_D_OR_TIN_2018_appearance/18400_51860.jpg
```

 <p align="center"> <b> <i> Figure 8 : exemple d'un fichier MTL (.mtl) </b> </i> </p>
</p>

<a name="figure-9"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/13-04-2021/Texturing/Test%202.png"
     width="400"/>
  <p align="center"> <b> <i> Figure 9 : résultat de la conversion en OBJ d'un bâtiment CityGML texturé </i> </b> </p>
</p>

Les fichiers OBJ générés peuvent être de taille conséquente, ce qui peut impacter les performances. De plus, que faire si l'on veut travailler ou visualiser une zone précise de la ville ? Avoir un fichier pour la ville entière n'est pas très flexible. Ainsi, nous avons développé un module qui va s'occuper de découper en tuile les données CityGML.


### 4. Découpage en morceaux (_chunks_) <a name="t4"/>

Il y a plusieurs possibilités pour découper en morceaux les données des fichiers CityGML. Une étude plus élaborée est disponible ici : [Découpage intelligent d'un fichier CityGML](Découpage-intelligent-d'un-fichier-CityGML).

La première solution à laquelle nous avons réfléchis consiste à _parser_ le fichier CityGML donné en entrée pour obtenir un CityModel, puis diviser ce CityModel en plusieurs fichier OBJ.

<a name="figure-10"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/solution1.PNG"
     width="900"/>
  <p align="center"> <b> <i> Figure 10 : schéma découpage solution 1 </i> </b> </p>
</p>

Le gros avantage de cette solution est que chaque fichier OBJ représenterait un _chunk_, il n'y aurait donc aucun conflit entre les _chunks_ (doublon d'un bâtiment ou bâtiment coupé en deux). <br>
On pourrait ainsi obtenir quelque chose comme ceci : 

<a name="figure-11"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/chunks_obj.PNG"
     width="600"/>
  <p align="center"> <b> <i> Figure 11 : plusieurs chunks OBJ </i> </b> </p>
</p>

En revanche, cette solution présente deux inconvénients majeurs : 
* Il faut _parser_ tout le fichier CityGML donné en entrée, ce qui est une opération lente
* La construction du CityModel est consomme beaucoup de mémoire vive


Nous avons alors réfléchis à une seconde solution, qui consisterait à diviser le fichier CityGML en entrée en plusieurs petits fichiers CityGML et d'ensuite convertir chaque fichier CityGML obtenus en fichier OBJ.

<a name="figure-12"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/decoupage_intelligent_citygml/solution2.PNG"
     width="900"/>
 <p align="center"> <b> <i> Figure 12 : schéma découpage solution 2 </i> </b> </p>
</p>

Cette solution pourrait être plus efficace sur les étapes de _parsing_, de construction du CityModel et de conversion en OBJ car chaque étape du processus travaillerait sur des instances de plus petite taille et serait potentiellement parallélisable. 

Cependant, la difficulté avec cette solution est de diviser un fichier CityGML en plusieurs petits fichiers CityGML. 3DUse permet de découper une zone d'un fichier CityGML et produit un fichier CityGML contenant les données de cette zone, cependant les bâtiments sur la frontière de la zone sont découpés.

<a name="figure-13"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_002.PNG" width="300">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlcut/sandbox_houses_002_0x0-250x250.PNG" width="250">
 <p align="center"> <b> <i> Figure 13 : à gauche le bâtiment initial, à droite le résultat du découpage </i> </b> </p>
</p>


Après concertation lors du _weekly_ du 01/04/2021, compte tenu du temps restant pour le projet et de la difficulté de la seconde solution, nos encadrants nous ont orienté vers le logiciel 3DUse. En effet, 3DUse possède une fonctionnalité qui permet de découper un `CityModel` en une tuile (solution 1, évoquée précédemment). Cette fonction de découpage va assigner les bâtiments aux tuiles en fonction de leur centre de gravité, c'est-à-dire que si un bâtiment a un centre de gravité à l'intérieur de la zone définie par la tuile alors il appartiendra a cette tuile, si son centre de gravité est à l'extérieur alors il sera rejeté de cette tuile.

Nous avons ainsi récupérer et isoler cette fonction dans un module appelé [GMLCut (_annexe_)](Module_GMLCut) auquel nous avons rajouté la conversion du CityModel obtenu, représentant la tuile, en format OBJ.

Cependant, la fonction de base implémenté dans 3DUse supporte uniquement certains nœuds CityGML : `ReliefFeature`, `WaterBody`, `Building`, `RoofSurface` et `WallSurface`. Nous avons alors dû améliorer cette fonction, notamment en ajoutant le support des types `Bridge`, `BuildingPart` et `GroundSurface` que l'on retrouve très souvent dans les données de la métropole de Lyon.

Le découpage d'une zone précise est donc possible avec le module GMLCut. L'objectif du projet étant de modéliser un fichier CityGML, qui représente une zone plus large de la ville qu'une tuile, nous avons ainsi développer un dernier module appelé [GMLSplit (_annexe_)](Module_GMLSplit) qui permet de produire un ensemble de tuiles sur un fichier CityGML entier, en utilisant en interne le module GMLCut.

<a name="figure-14"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/gmlsplit/split_bron_tin_2018.PNG">
 <p align="center"> <b> <i> Figure 14 : découpage totale en tuiles du terrain de la commune de Bron </i> </b> </p>
</p>

## Résultats obtenus <a name="resultat"/>

Cette section présente les résultats obtenus en fin de projet, dans le moteur de jeu Unity.

#### Processus d'importation dans Unity

Pour que les fichiers **.obj** et **.mtl** soit correctement liés aux textures, il faut respecter ces étapes : 
1. Importer les dossiers de textures dans Unity
2. Importer les fichiers **.obj** et **.mtl** dans le dossier parent des dossiers contenant les textures

Il faut donc avoir une hiérarchie comme ceci : 

<a name="figure-15"/>
<p align="center">

```bash
# Exemple avec les données du 1er arrondissement de Lyon
LYON_1ER_2018
    │
    ├───BATI_2018 # Chaque paire .obj/.mtl est une tuile
    │   │   LYON_1ER_BATI_2018_1841_5175.mtl
    │   │   LYON_1ER_BATI_2018_1841_5175.obj
    │   │   LYON_1ER_BATI_2018_1841_5176.mtl
    │   │   LYON_1ER_BATI_2018_1841_5176.obj
    │   │   LYON_1ER_BATI_2018_1842_5175.mtl
    │   │   LYON_1ER_BATI_2018_1842_5175.obj
    │   │   LYON_1ER_BATI_2018_1842_5176.mtl
    │   │   LYON_1ER_BATI_2018_1842_5176.obj
    │   │
    │   └───LYON_1ER_BATI_2018_appearance # Dossier des textures pour les bâtiments
    │
    ├───PONT_2018 # Chaque paire .obj/.mtl est une tuile
    │   │   LYON_1ER_PONT_2018_1841_5175.mtl
    │   │   LYON_1ER_PONT_2018_1841_5175.obj
    │   │   LYON_1ER_PONT_2018_1841_5176.mtl
    │   │   LYON_1ER_PONT_2018_1841_5176.obj
    │   │   LYON_1ER_PONT_2018_1842_5175.mtl
    │   │   LYON_1ER_PONT_2018_1842_5175.obj
    │   │   LYON_1ER_PONT_2018_1842_5176.mtl
    │   │   LYON_1ER_PONT_2018_1842_5176.obj
    │   │   LYON_1ER_PONT_2018_1843_5175.mtl
    │   │   LYON_1ER_PONT_2018_1843_5175.obj
    │   │   LYON_1ER_PONT_2018_1843_5176.mtl
    │   │   LYON_1ER_PONT_2018_1843_5176.obj
    │   │
    │   └───LYON_1ER_PONT_2018_appearance # Dossier des textures pour les ponts
    │
    └───TIN_2018 # Chaque paire .obj/.mtl est une tuile
        │   LYON_1ER_TIN_2018_1841_5175.mtl
        │   LYON_1ER_TIN_2018_1841_5175.obj
        │   LYON_1ER_TIN_2018_1841_5176.mtl
        │   LYON_1ER_TIN_2018_1841_5176.obj
        │   LYON_1ER_TIN_2018_1842_5175.mtl
        │   LYON_1ER_TIN_2018_1842_5175.obj
        │   LYON_1ER_TIN_2018_1842_5176.mtl
        │   LYON_1ER_TIN_2018_1842_5176.obj
        │   LYON_1ER_TIN_2018_1843_5175.mtl
        │   LYON_1ER_TIN_2018_1843_5175.obj
        │   LYON_1ER_TIN_2018_1843_5176.mtl
        │   LYON_1ER_TIN_2018_1843_5176.obj
        │
        └───LYON_1ER_TIN_2018_appearance # Dossier des textures pour le terrain

```

 <p align="center"> <b> <i> Figure 15 : structure à respecter pour l'importation dans Unity </i> </b> </p>
</p>

#### Visualisation des résultats

Vous pouvez retrouver plus de _screenshots_ de différentes parties de la métropole de Lyon ici : [Galerie (_annexe_)](Galerie). <br>
Nous avons aussi enregistré des vidéos dans lesquelles nous pouvons nous déplacer dans la ville, que vous retrouverez ici : 
* Lien de la playlist : [https://www.youtube.com/playlist?list=PLYhGJkXJhCpgmPOTuv7m638-VC7x7ILz_](https://www.youtube.com/playlist?list=PLYhGJkXJhCpgmPOTuv7m638-VC7x7ILz_)
* Vidéo de LYON 1ER et LYON 2EME : [LYON 1ER + LYON 2EME (_Youtube_)](https://www.youtube.com/watch?v=cdm7WSkxAeU&list=PLYhGJkXJhCpgmPOTuv7m638-VC7x7ILz_)
* Vidéo des MONT D'OR : [LYON MONT D'OR (_Youtube_)](https://www.youtube.com/watch?v=gNNqZkjudSA&list=PLYhGJkXJhCpgmPOTuv7m638-VC7x7ILz_)


<a name="figure-16"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/galerie/lyon_1er_hdv_terreaux_musee_beaux_arts.PNG">
 <p align="center"> <b> <i> Figure 16 : Lyon 1er - Hôtel de ville, Place des Terreaux et Musée des Beaux-Arts </i> </b> </p>
</p>
<br>

<a name="figure-17"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/galerie/lyon_3eme.PNG">
 <p align="center"> <b> <i> Figure 17 : Lyon 3ème </i> </b> </p>
</p>
<br>

<a name="figure-18"/>
<p align="center">
 <img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/galerie/lyon_5eme_fourviere_02.PNG">
 <p align="center"> <b> <i> Figure 18 : Lyon 5ème - La Basilique Notre Dame de Fourvière </i> </b> </p>
</p>


## Conclusion <a name="conclusion"/>

Durant ce projet, nous avons pris conscience de la difficulté qu'est la représentation de données de grande taille dans des environnements 3D mais aussi des vastes applications potentielles de ce domaine, à la fois en terme de recherche et développement mais aussi d'applications industriels et grand public.

Nous avons choisi de mettre en place un processus de développement qui n'est pas forcément le plus simple, mais qui présente de nombreux avantages. Avec une approche modulaire, nous avons réussi à isoler des composantes clés du processus : 
* Module de _parsing_ des données CityGML
* Module de conversion au format OBJ des données CityGML
* Module de découpage d'une tuile
* Module de découpage en plusieurs tuiles

Evidemment, certains de ces modules interagissent et dépendent les uns des autres, mais cela permet une grande flexibilité pour le développement futur. Premièrement, notre objectif était de représenter la ville dans le moteur de jeu Unity, pour autant nous ne sommes pas dépendant d'Unity et pouvons par conséquent changer facilement d'environnement de représentation 3D. Deuxièmement, l'isolement des modules précédents permet de les modifier, les améliorer ainsi que d'ajouter d'autres modules. Troisièmement, il est aussi possible de supprimer et remplacer certains modules par d'autres, notamment le module de conversion au format OBJ.

### Remise en question du choix du format OBJ

Avec le recul, le choix du format OBJ n'est probablement pas le meilleur choix. Le format OBJ est un format très répandu ce qui le rend facilement portable d'une application à une autre, il présente cependant plusieurs inconvénients. 

Tout d'abord l'utilisation d'un fichier MTL séparé pour la gestion des textures et des matériaux peut s'avérer contraignante lorsque l'on manipule beaucoup de fichiers OBJ/MTL, dans le cas d'un découpage en plusieurs tuiles. De plus, cela peut compliquer le partage et favoriser la perte d'un des deux fichiers. <br>
Pour terminer, la conversion actuelle ne permet pas de conserver la sémantique CityGML initiale (**Building**, **RoofSurface**, **Bridge**, etc.), une fois cette conversion effectuée, il n'y a donc aucun moyen simple de faire la différence entre un toit ou un mur d'un bâtiment, ou entre un pont et un bâtiment, par exemple. Le format OBJ est un format simple et par conséquent la conservation de cette sémantique pourrait s'avérer compliquée étant donnée que les nœuds des types CityGML peuvent avoir une structure très profonde.

Le format FBX (.fbx) pourrait répondre à ces problèmes, premièrement il est supporté par Unity. Il est aussi très populaire dans l'industrie du cinéma et du jeu vidéo, ce qui le rend facilement portable. Les informations d'apparence (textures et matériaux) sont contenues dans le même fichiers, ce qui peut le rendre plus lourd en octets. Contrairement au format OBJ, le format FBX possède une structure en arbre contenant des nœuds, ce qui permet d'avoir une profondeur très grande et par conséquent permettrait de stocker la sémantique CityGML dans ces nœuds.


### Remerciements

Pour finir, nous tenons à adresser nos remerciements à nos encadrants, Gilles GESQUIERE et Corentin GAUTIER, pour leur bienveillance à notre égard, leur suivi et leurs conseils du début à la fin de ce projet. 

A leurs côtés, nous avons eu l'occasion durant de ce projet de découvrir un domaine très intéressant ainsi que d'appliquer les compétences apprises lors de notre formation et nos expériences passées, tout en développant de nouvelles compétences à l'aide d'une méthodologie de travail agile qui pourront être un atout au cours de notre avenir professionnel. 