# Sources vers des alternatives à tester
### Dépôt GitHub
* https://github.com/TJaenichen/CityGML2GameObject (interpretation de fichier CityGML directement dans Unity avec les GameObject)
* https://github.com/tudelft3d/CityGML2OBJs (conversion CityGML en .OBJ)
* https://github.com/citygml4j/citygml-tools (utilitaires sur des fichiers CityGML)
  * CityJSON -> citygml-tools -> cjio export 
  * citygml-tools -> https://github.com/citygml4j/citygml-tools 
  * validity != 100% (https://www.cityjson.org/datasets/) 

### Node package
* NPM -> https://www.npmjs.com/package/citygml-to-obj

# Résultat des tests
* CityGML2OBJs -> Obsolète, pas de support, projet abandonné
* citygml-tools -> Pas assez fiable, et gourmant en ressources
* CityGML2GameObject -
* NPM -> Obsolète, pas de support, projet abandonné

# Conclusion
Il sera plus simple et efficace de passer par le [projet](https://github.com/VCityTeam/DA-POM) déjà débuté plustôt que de repartir de quelque chose de non fonctionnel de la liste de projets ci-dessus.