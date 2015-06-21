In Voxelmetric blocks are defined dynamically and added to an index of blocks on start up, this means you can define new blocks in the scene and see them in the game immediately. All blocks are defined by placing a script that inherits from BlockDefinition on the GameObject with the World script. Some block definitions are specific because they define a block with unique functionality while others are flexible and let you define the block's characteristics. All BlockDefinitions are found in Voxelmetric/Code/Blocks/Block Definitions/

Because blocks are loaded dynamically their type index is not guaranteed to stay the same so blocks should be created using their names:
```
Block newBlock = "stone";
```
These are cached in the block indexer so it is very fast however if you are want to get a block's index to use you can create a block with the name, then get that block's type with Block.type and use that as the block index onwards.

####CubeDefinition
This definition creates a solid cube. The name needs to be set to create the block in game, the textures array defines the texture position of each face of the block in order of top, bottom, north, east, south, west. "Block Is Solid" defines whether or not to render faces covered by this block. If this block uses a texture that has holes set this to false, otherwise set it to true for performance.

####CustomMeshDefinition
This uses a model file to decide the shape and texture of a block. Place a model file in Voxelmetric/BlockMeshes/ then set the CustomMeshDefinition's "Mesh Asset Name" parameter to the name of the model including the file ending, For example: "example_block.fbx". Use position offset to adjust the models position if needed. Click the build checkbox to save the model's vertices, triangles and UV coordinates. This will need to be done every time the model changes or else the changes will not be propagated into the scene.

####CrossMeshDefinition
This block creates a cross mesh as the block with its data2 parameter deciding its height. The texture is applied to all sides of the cross mesh.
