# Le format OBJ
OBJ est un format de fichier contenant la description d'une géométrie 3D. ([1](https://fr.wikipedia.org/wiki/Objet_3D_%28format_de_fichier%29))

Ce format définit un objet selon des sommets, des coordonnées de textures, des normales, et des faces.

* **Un sommet est défini de la manière suivante:**
  ```obj
  v 1.0 0.0 0.0 #sur les coordonnées x=1.0 y=0.0 z=0.0
  ```

* **Une coordonnée de texture est définie de la manière suivante:**
  ```obj
  vt 1.0 0.0
  ```

* **Une [normale](https://en.wikipedia.org/wiki/Normal_%28geometry%29) est définie de la manière suivante:**
  ```obj
  vn 0.0 1.0 0.0
  ```

Chaque face est ensuite définie par un ensemble d'indices faisant référence aux coordonnées des points, de texture et des normales définies précédemment.
Une face est composé de 3 sommet/coordonnéeDeTexture/normale, et est donc représenté en 3D par un triangle.
* **Par exemple, la face suivante**
  ```obj
  f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3
  ```

* **On peut définir plusieurs objets dans le meme fichier, dans ce cas il faut définir la séction d'un objet de la manière suivante:**
  ```obj
  o cube #o [nom de l'objet]
  ```

* **Lorsque plusieurs groupes de faces cohabitent dans le même objet, la section définissant chaque groupe est définie par:**
  ```obj
  g monGroupe #g [nom du groupe]
  ```

* **Des matériaux peuvent être référencés en important des fichiers [.mtl (Material Template Library)]**(https://fr.wikipedia.org/wiki/Material_Template_Library)
  ```obj
  usemtl cube_skin #usemtl [nom de matériau]
  ```

## Example
Un cube au format obj, importable dans Unity:
```obj
# cube.obj
#
 
o cube
 
v  0.0  0.0  0.0
v  0.0  0.0  1.0
v  0.0  1.0  0.0
v  0.0  1.0  1.0
v  1.0  0.0  0.0
v  1.0  0.0  1.0
v  1.0  1.0  0.0
v  1.0  1.0  1.0
 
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

vn  0.0  0.0  1.0
vn  0.0  0.0 -1.0
vn  0.0  1.0  0.0
vn  0.0 -1.0  0.0
vn  1.0  0.0  0.0
vn -1.0  0.0  0.0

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

***

## Sources 
1) [obj wikipedia](https://fr.wikipedia.org/wiki/Objet_3D_%28format_de_fichier%29)
2) [normale](https://en.wikipedia.org/wiki/Normal_%28geometry%29)
3) [mtl wikipedia](https://fr.wikipedia.org/wiki/Material_Template_Library)