# Fonctionnalités de Substrate :

    * Compatibilité sur différents types de map minecraft (Alpha, Beta, ...)
    * Séparation des blocks, chunks, et des regions de la map minecraft
    * Système de coordonnées local et global
    * Gestion de la lumière et des fluides automatique (ou manuelle)
    * Edition de mondes existants ou création de nouveaux
    * Import et export de schematic (Format de sauvegarde d'une partie de monde)
    * Edition bas niveau de fichier NBT (accès direct au fichier)

Etape nécessaire pour faire fonctionner Substrate :<br>

Suivi de ce [tuto](https://kenbourke.medium.com/introduction-and-index-d186635c0f34) pour installer le nécessaire pour .NET (sur windows)<br>

Une fois .NET installé, on récupère le projet test et on exécute la commande "dotnet run anvil ./saves" à l'endroit où se situe le .csproj

* dotnet run -> permet de build et d'exécuter le fichier
* anvil ./saves -> arguments que l'on passe au programme, anvil correspond au type de monde minecraft (alpha/beta/anvil), ./saves correspond à l'emplacement auquel le fichier du monde va être créé

erreur à l'exécution du programme :<br>

>PS D:\Code\Projets\POM> dotnet run anvil ./saves/<br>                                                                                     D:\Code\Projets\POM\Program.cs(2,7): error CS0246: Le nom de type ou d'espace de noms 'Substrate' est introuvable (vous manque-t-il une directive using ou une reference d'assembly??) [D:\Code\Projets\POM\POM.csproj]<br> 
D:\Code\Projets\POM\Program.cs(3,7): error CS0246: Le nom de type ou d'espace de noms 'Substrate' est introuvable (vous manque-t-il une directive using ou une reference d'assembly??) [D:\Code\Projets\POM\POM.csproj]<br> 
D:\Code\Projets\POM\Program.cs(4,7): error CS0246: Le nom de type ou d'espace de noms 'Substrate' est introuvable (vous manque-t-il une directive using ou une reference d'assembly??) [D:\Code\Projets\POM\POM.csproj]<br> 
D:\Code\Projets\POM\Program.cs(102,32): error CS0246: Le nom de type ou d'espace de noms 'ChunkRef' est introuvable (vous manque-t-il une directive using ou une reference d'assembly??) [D:\Code\Projets\POM\POM.csproj]<br> 
La build a echoue. Corrigez les erreurs de la build et reexecutez-la. <br> 

