# Objectif
L'étape de génération de l'`obj` étant terminé grâce à [ce module](Module_GMLtoOBJ), nous devons maintenant nous occuper des textures.
<br><br>
Pour ce faire: 
1. Créer un fichier `.mtl` (cf [MTL format](https://fr.wikipedia.org/wiki/Material_Template_Library))
2. Rajouter le nécessaire dans le fichier `.obj`
   * Cordonnées de textures
   * Le lien vers le fichier `.mtl` avec `mtllib myMTL.mtl`
   * Spécifier quel groupe de texture du `.mtl` utiliser avec `usemtl MyGroupe`
3. Tester dans unity

# Tâches
🔲 = A faire | 🚧 = En cours | ✅ = Fait
| Tâches                      | Status | Commentaires | Etape suivante |
| :---                        |:---:   |:---:         | :---           |
| Créer un fichier `.mtl`     | 🚧     | Fichier fait à la main | Créer un fichier automatiquement |
| Modifier le fichier `.obj`  | ✅     | Cordonnées de textures Ajoutés + Lien vers le `mtl`| Spécifier les groupes de textures automatiquement |
| Tester dans unity           | ✅     || |
| Tester avec différents type de fichier `.gml`| 🔲     || |

# Screenshots

1ère image:
- Coordonnées de textures ajoutées au fichier `obj`
- mtl de test créé "à la main"

2ème et 3ème image:
- Ajout de usemtl [_nom_] => les textures s'appliquent sur l'obj mais pas encore fonctionnel

<p align="center">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/13-04-2021/Texturing/Test%200.PNG" alt="img" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/13-04-2021/Texturing/Test%201.1.PNG" alt="img" width="33%" height="300px">
</p>
<p align="center">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/13-04-2021/Texturing/Test%201.PNG" alt="img" width="33%" height="300px">
<img src="https://github.com/VCityTeam/DA-POM-VilleUnity/blob/main/documentation/screenshots/13-04-2021/Texturing/Test%202.png" alt="img" width="33%" height="300px">
</p>

***
***
## Archives
### Problematique
Unity lit un `obj` comme 1 seul objet (pas un ensemble de "morceaux"). Le texturing devient donc plus complexe.
De plus, on a vu que lors de la conversion dans ce format on perd la sémantique.
### Solutions
- Etant pas très à l'aise avec les coordonnées de textures, je me suis peut être mal orienté dans mes recherches. Donc si une personne qui s'y connait un peu plus, pourrais m'aider à mieux comprendre ce domaine.
- Sinon, utiliser le format `.fbx` serait peut être plus judicieux. Je pense que le code utilisé pour créer un `obj` peut être utilisé et adapté pour créer un `fbx`.