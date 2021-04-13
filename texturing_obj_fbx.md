

***
# Résultats

1ère étape : (photo0)
- Coordonnées de textures ajoutées au fichier `obj`
- mtl de test créé "à la main"

2ème étape : (photo1 || photo1.1)
- Ajout de usemtl [_nom_] => les textures s'appliquent sur l'obj mais pas au bon endroit apparement (mY,mZ,mX => mX,mY,mZ)

***
# Problématique
Unity lit un `obj` comme 1 seul objet (pas un ensemble de "morceaux"). Le texturing devient donc plus complexe.
De plus, on a vu que lors de la conversion dans ce format on perd la sémantique.

# Solutions
- Etant pas très à l'aise avec les coordonnées de textures, je me suis peut être mal orienté dans mes recherches. Donc si une personne qui s'y connait un peu plus, pourrais m'aider à mieux comprendre ce domaine.
- Sinon, utiliser le format `.fbx` serait peut être plus judicieux. Je pense que le code utilisé pour créer un `obj` peut être utilisé et adapté pour créer un `fbx`.