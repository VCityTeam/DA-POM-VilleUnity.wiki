# Recherche sur les différents formats de fichiers 3D

Dans le cadre de notre projet, nous serons très certainement amené à transformer des données au format CityGML en un format intermédiaire. <br>
Le but de ce travail a donc été de se renseigner sur les formats de fichiers 3D existants et quelles sont leurs particularités. <br>
Ce document est un résumé de notre travail de recherche, il est mentionnée seulement les éléments que l'on a trouvé pertinent.

## OBJ (.obj)

* [Wikipedia](https://fr.wikipedia.org/wiki/Objet_3D_(format_de_fichier))
* prend en charge l'encodage approximatif et précis de la géométrie de surface
* codage précis : utilisation des courbes et des surfaces lisses telle que [NURBS](https://fr.wikipedia.org/wiki/NURBS)
* possibilité de coder des informations d'apparence (couleurs et textures) dans un fichier externe .mtl
* ne supporte pas l'animation
* format ASCII open-source
* format binaire propriétaire

## FBX (.fbx)

* format propriétaire développé par Autodesk depuis 2006
* largement utilisé dans l'industrie du film et du jeu vidéo
* codage de l'apparence et prise en charge de l'animation
* format ASCII libre
* format binaire propriétaire
  * Blender a mis a disposition [quelques informations](https://code.blender.org/2013/08/fbx-binary-file-format-specification/#:~:text=Binary%20File%20Structure,unsigned%20int%2C%20the%20version%20number) sur la structure du fichier au format binaire mais cela n'a rien d'officiel 

## STL (.stl)

* STereoLithography
* industries concernées : impression 3D, prototypage rapide, fabrication assistée par ordinateur
* très utilisé pour l’impression 3D car les imprimantes ne peuvent pas imprimer au delà d’une certaine résolution
* ne stocke aucune données liées à l'apparence, la scène et les animations
* codage de la géométrie de surface à l'aide d'un maillage triangulaire

## COLLADA (.dae)

* COLLAborative Design Activity
* créé par le consortium technologique à but non lucratif [Khronos](https://www.khronos.org/collada/)
* codage de la géométrie, l'apparence, et prise en charge de l'animation
* un des rares format prenant en charge la cinématique et la physique
* foramt XML

## Conclusion

Pour conclure, les formats les plus pertinents sont FBX et OBJ car ils sont majoritairement utilisés et supporte toutes les fonctionnalités voulues.

### Avec Unity

Unity supporte l'importation de fichiers au formats .fbx, .dae, .3ds, .dxf et .obj

## Sources

* https://www.lesimpressions3d.com/2019-most-common-3d-file-formats/#:~:text=Nous%20expliquons%20simplement%20les%20formats,informations%20sur%20les%20modèles%203D
* https://www.d-booker.fr/content/128-obj-x3d-collada-quel-format-3d-pour-quelle-finalite-
* https://fileinfo.fr/extension/obj
* https://fileinfo.fr/extension/fbx
* https://docs.unity3d.com/Manual/3D-formats.html