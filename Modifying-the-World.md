# Modding Tutorial: Modifying the World

## How to change the world

1. Import `Eco.Gameplay.API`

2. Call any of the following functions:


        public static Block GetBlock(Vector3i position)
     
        public static void SetBlock<T>(Vector3i position, Player player)
     
        public static void SetBlock(Type blockType, Vector3i position, Player player)
     
        public static void DeleteBlock(Vector3i position, Player player)

   
You may set player to be null to skip authorization tests.
  
## Block Types

Eco's block types for generic parameter T are specified in [Blocks.cs](https://github.com/StrangeLoopGames/Eco/blob/master/Server/Eco.Shared/Voxel/Block/Blocks.cs).

