## Fichier d’un monde minecraft : https://minecraft.gamepedia.com/Java_Edition_level_format

Fichier de données minecraft utilise le format NBT (Named Binary Tag) <br>

Windows10 : Les fichiers se trouvent dans le dossier .minecraft dans %appdata%<br>

Linux (Ubuntu) : Les fichiers se trouvent dans le dossier .minecraft dans le Home<br>

## Region file : https://minecraft.gamepedia.com/Region_file_format <br>
→format de stockage des chunks de Minecraft <br>
→ groupe de 32x32 chunks (plus de 67 millions de blocks) <br>
→ dans le répertoire region <br>

## Chunk format : https://minecraft.gamepedia.com/Chunk_format
→ utilise la structure NBT <br>
→ structure de 16x16x256 blocs <br>
→ divisé en section de 16x16x16 blocs, notée de 0 à 15, 0 la plus basse, 15 la plus haute <br>

## Block format : (section sur la page dédiée au chunk)

coordonnées : <br>
X augmente Est, décrémente Ouest <br>
Y augmente vers le haut, décrémente vers le bas <br>
Z augmente Sud, décrémente Nord <br>

pseudo code permettant d’accéder aux infos d’un bloc : <br>

byte Nibble4(byte[] arr, int index){ return index%2 == 0 ? arr[index/2]&0x0F : (arr[index/2]>>4)&0x0F; } <br>
int BlockPos = y*16*16 + z*16 + x; <br>
compound Block = Palette[change_array_element_size(BlockStates,Log2(length(Palette)))[BlockPos]] <br>
string BlockName = Block.Name; <br>
compound BlockState = Block.Properties; <br>
byte Blocklight = Nibble4(BlockLight, BlockPos); <br>
byte Skylight = Nibble4(SkyLight, BlockPos); <br>

(Jeter un œil à McEdit, logiciel de modification de map minecraft, et à NBTExplorer (permet d’ouvrir les fichier au format NBT sous forme d’arbre)) <br>

[McEdit](https://www.mcedit.net/) (projet plus mis à jour, mais peut donner une idée de comment faire)<br>

[NBTExplorer](https://github.com/jaquadro/NBTExplorer/releases/tag/v2.8.0-win ) :<br>
-> NBTExplorer se base sur [Substrate](https://github.com/minecraft-dotnet/Substrate), SDK en C#. C'est Substrate qui gère l'accès aux données du monde Minecraft. Bien documenté, des exemples d'utilisation sont disponibles [ici](https://github.com/minecraft-dotnet/Substrate/tree/master/SubstrateCS/Examples) . L'exemple [FlatMap](https://github.com/minecraft-dotnet/Substrate/tree/master/SubstrateCS/Examples/FlatMap) est particulièrement intéressant car il montre la création d'un monde minecraft à partir de zéro.

Alternative possible : Accès aux données visiblement possible directement en utilisant [Forge](https://mcforge.readthedocs.io/en/latest/)
-> Cela reviendrait à créer un mod Minecraft (en Java donc) pour modifier la génération et non plus un programme indépendant qui créerait un monde de lui même
