There is currently no formal release structure but you can download and implement Voxelmetric by clicking the Download Zip button or here (https://github.com/AlexSTV/Voxelmetric/archive/master.zip). Then extract the /Assets/Voxelmetric folder into your own project's Assets folder. This will include a demo scene and all the scripts to create voxel terrain.

Config
------
Voxelmetric includes a config file for changing settings (here: https://github.com/AlexSTV/Voxelmetric/blob/master/Assets/Voxelmetric/Code/Utilities/Config.cs). Use these to change how terrain is generated and how your blocks are textured.

#### Textures
Config.Env.TileSize sets the size of the tiles in your tilesheet, set it to one divided by the number of tiles in the x and y direction in your tilesheet. For an 8/8 tilesheet set TileSize to the outcome of 1/8 so 0.125f.

Set the texture positions for your blocks in Config.Textures. Set the texture position to the x and y position of your tile in the tilesheet where the bottom left tile is (0,0).