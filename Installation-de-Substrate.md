- Téléchargez l'entièrté de Substrate à ce [lien](https://github.com/minecraft-dotnet/Substrate)

- Dézipper l'archive et ouvrir le fichier solution avec Visual Studio (Substrate-master/SubstrateCS/Substrate.sln)

- Dans l'explorateur de solutions, clic droit sur Substrate (NET4) et sélectionnez "Définir en tant que projet de démarrage"

- Mettez le projet en mode Release

- Appuyez sur F5 pour compiler

- Un fichier Substrate.dll a normalement été créé (l'emplacement est normalement affiché juste au dessus de la ligne “========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========” dans la console de Visual Studio)

- Créez un nouveau projet de type "Application Console"

- Dans l'explorateur de solutions, clic droit sur le dossier de votre projet (correspond à l'endroit où il y a le nom de votre projet précédé de c#)

- Sélectionnez "Ajouter" puis "Référence de projet"

- Choisissez "Parcourir" puis sélectionnez le fichier Substrate.dll créé plus tôt

- Une fois le fichier choisi, il devrait apparaître dans la fenêtre du gestionnaire de références. Appuyez sur "OK"

using System;<br>
using Substrate;<br>
using Substrate.Nbt;<br>
using Substrate.Core;<br>
using System.IO;<br>

namespace ProjetMinecraft<br>
{<br>
    class Program<br>
    {<br>
        static void Main(string[] args)<br>
        {<br>
            if (args.Length < 2)<br>
            {<br>
                Console.WriteLine("Usage: flatmap <type> <target_dir>");<br>
                Console.WriteLine("Available Types: alpha, beta, anvil");<br>
                return;<br>
            }<br>

            string dest = args[1];
            int xmin = -20;
            int xmax = 20;
            int zmin = -20;
            int zmaz = 20;

            NbtVerifier.InvalidTagType += (e) =>
            {
                throw new Exception("Invalid Tag Type: " + e.TagName + " [" + e.Tag + "]");
            };
            NbtVerifier.InvalidTagValue += (e) =>
            {
                throw new Exception("Invalid Tag Value: " + e.TagName + " [" + e.Tag + "]");
            };
            NbtVerifier.MissingTag += (e) =>
            {
                throw new Exception("Missing Tag: " + e.TagName);
            };

            if (!Directory.Exists(dest))
                Directory.CreateDirectory(dest);

            // This will instantly create any necessary directory structure
            NbtWorld world;
            switch (args[0])
            {
                case "alpha": world = AlphaWorld.Create(dest); break;
                case "beta": world = BetaWorld.Create(dest); break;
                case "anvil": world = AnvilWorld.Create(dest); break;
                default: throw new Exception("Invalid world type specified.");
            }

            IChunkManager cm = world.GetChunkManager();

            // We can set different world parameters
            world.Level.LevelName = "Flatlands";
            world.Level.Spawn = new SpawnPoint(20, 70, 20);

            // world.Level.SetDefaultPlayer();
            // We'll let MC create the player for us, but you could use the above
            // line to create the SSP player entry in level.dat.

            // We'll create chunks at chunk coordinates xmin,zmin to xmax,zmax
            for (int xi = xmin; xi < xmax; xi++)
            {
                for (int zi = zmin; zi < zmaz; zi++)
                {
                    // This line will create a default empty chunk, and create a
                    // backing region file if necessary (which will immediately be
                    // written to disk)
                    ChunkRef chunk = cm.CreateChunk(xi, zi);

                    // This will suppress generating caves, ores, and all those
                    // other goodies.
                    chunk.IsTerrainPopulated = true;

                    // Auto light recalculation is horrifically bad for creating
                    // chunks from scratch, because we're placing thousands
                    // of blocks.  Turn it off.
                    chunk.Blocks.AutoLight = false;

                    // Set the blocks
                    FlatChunk(chunk, 64);

                    // Reset and rebuild the lighting for the entire chunk at once
                    chunk.Blocks.RebuildHeightMap();
                    chunk.Blocks.RebuildBlockLight();
                    chunk.Blocks.RebuildSkyLight();

                    Console.WriteLine("Built Chunk {0},{1}", chunk.X, chunk.Z);

                    // Save the chunk to disk so it doesn't hang around in RAM
                    cm.Save();
                }
            }

            // Save all remaining data (including a default level.dat)
            // If we didn't save chunks earlier, they would be saved here
            world.Save();
        }

        static void FlatChunk(ChunkRef chunk, int height)
        {
            // Create bedrock
            for (int y = 0; y < 2; y++)
            {
                for (int x = 0; x < 16; x++)
                {
                    for (int z = 0; z < 16; z++)
                    {
                        chunk.Blocks.SetID(x, y, z, (int)BlockType.BEDROCK);
                    }
                }
            }

            // Create stone
            for (int y = 2; y < height - 5; y++)
            {
                for (int x = 0; x < 16; x++)
                {
                    for (int z = 0; z < 16; z++)
                    {
                        chunk.Blocks.SetID(x, y, z, (int)BlockType.STONE);
                    }
                }
            }

            // Create dirt
            for (int y = height - 5; y < height - 1; y++)
            {
                for (int x = 0; x < 16; x++)
                {
                    for (int z = 0; z < 16; z++)
                    {
                        chunk.Blocks.SetID(x, y, z, (int)BlockType.DIRT);
                    }
                }
            }

            // Create grass
            for (int y = height - 1; y < height; y++)
            {
                for (int x = 0; x < 16; x++)
                {
                    for (int z = 0; z < 16; z++)
                    {
                        chunk.Blocks.SetID(x, y, z, (int)BlockType.GRASS);
                    }
                }
            }
        }
    }
}


- Copiez/Collez le programme ci-dessus à la place du main de l'application créée

- Dans l'onglet "Projet", sélectionnez "Propriété de [nom du projet]"

- Dans l'onglet Déboguer, modifiez les arguments d'application pour mettre : "anvil [chemin du dossier où créer les fichiers]"

- Appuyez sur F5 afin de compiler le projet. Le programme ci-dessus devrait afficher une suite de ligne indiquant les chunks créés

- Récupérez les fichiers créés et copiez/collez les dans un dossier de save minecraft créé préalablement. Si vous ouvrez la save dans minecraft, vous devriez atterir dans un monde plat (ne pas tenir compte du message d'avertissement sur la différence de version, Substrate créé visiblement des mondes dans la version 1.12 de minecraft, mais on peut tout à fait ouvrir la save dans des versions supérieures)
