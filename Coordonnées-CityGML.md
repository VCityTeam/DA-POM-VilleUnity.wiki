# Coordonnées CityGML

Les coordonnées des fichiers CityGML sont beaucoup trop grandes pour être utilisables, notamment pour [le module de conversion en OBJ](Module_GMLtoOBJ). 

### Exemple : extrait de `LYON_2EME_BATI_2018.gml`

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

### Solution 

Récupération de la classe `DataProfile` du logiciel 3DUse, ce fichier contient les données d'une boîte englobante globale de Lyon. On pourra alors soustraire le point le plus petit de cette boîte englobante à chaque coordonnées, ce qui nous permettra d'obtenir des coordonnées utilisable (et visualisable) dans Unity. Utiliser une boîte englobante globale permet aussi de pouvoir modéliser deux fichiers CityGML différents (par exemple le 1er arrondissement et le 2ème arrondissement de Lyon) sans que les bâtiments se "chevauchent".

### Problèmes potentiels

Les données dans cette classe sont _hardcodé_, cela peut donc devenir difficile à maintenir à l'avenir si les coordonnées des fichiers CityGML changent. De plus, si l'on veut modéliser une autre ville, il faudra alors créer un autre profil.
