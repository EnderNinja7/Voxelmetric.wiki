Interacting with the terrain is done through the static Voxelmetric class. You can call Voxelmetric functions from any c# script in the same unity project.

Example destroying the block clicked on:
```c#
if (Input.GetMouseButtonDown(0))
{
    RaycastHit hit;
    var mousePos = Camera.main.ScreenToWorldPoint(new Vector3(
        Input.mousePosition.x,
        Input.mousePosition.y,
        10
    ));

    Vector3 direction = mousePos - transform.position;

    if (Physics.Raycast(transform.position, direction, out hit, 100))
    {
        Voxelmetric.SetBlock(hit, Block.Air);
    }
}
```

###### World parameter
Because this is a static class it has to reference to the World class so it needs to derive this from the function call. Functions that take a RaycastHit parameter assume the collider hit is a chunk object and fetch the World class from the Chunk's reference. Other functions need to be supplied with a World class to apply changes to.

###### Adjacent parameter
The adjacent parameter is used to decide if you should use the block you're hovering on or the block adjacent to the face you're pointing at. Normally this is set as false for replacing a block with air and true to place a new block where you're pointing.

Functions
------

###### Voxelmetric.GetBlockPos(RaycastHit hit, bool adjacent = false)
Returns the position of the block hit by a raycast.

###### Voxelmetric.SetBlock(RaycastHit hit, Block block, bool adjacent = false)
Replaces a block at the end of a raycast with a given block. Set adjacent to true for placing a block.

###### Voxelmetric.SetBlock(BlockPos pos, World world, Block block)
Replaces the block at the given coordinates with a given block.

###### Voxelmetric.GetBlock(RaycastHit hit)
Gets the block hit by a raycast.

###### Voxelmetric.GetBlock(BlockPos pos, World world)
Gets the block at the given coordinates.


Demo
------
The VoxelmetricEXample class uses some of these functions for a free moving camera that can place and destroy blocks. Have a look there to see how these functions are implemented.

Eventually we should have more examples with advanced features like bombs and building.