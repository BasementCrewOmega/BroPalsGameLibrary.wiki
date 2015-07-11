This page describes the entity package and how to use it.

### Classes

* GameWorld - the world that contains all the entities and updates them
* BaseEntity - the base entity for all entities being kept in a GameWorld object

Additionally, there is another package in `entity` called `block`, which contains a few more classes

* BlockEntity - a subclass of BaseEntity. It's a rectangle object with velocity, acceleration, and can collide with other BlockEntity objects
* VertexShape - a subclass of BaseEntity. It's an object that is made up of vertices.

### Using the GameWorld
The GameWorld class is a holder for one more specific type of entity. The idea is to make it so it's general for the library but have it easily extendable to work with other types of entities.

    // a GameWorld containing DerpEntities
    GameWorld<DerpEntity> derpWorld = new GameWorld<>();
    // a GameWorld containing SheepEntities
    GameWorld<SheepEntity> sheepWorld = new GameWorld<>();

To add an entity you call `addEntity()` on the GameWorld, and to remove an entity from a game world call the `removeParent()` method on an entity

    SheepEntity mark = new SheepEntity(sheepWorld, Color.WHITE);
    sheepWorld.addEntity(mark); // add an entity to the game world

    mark.removeParent(); // remove the entity from its parent

`removeParent()` can be called on the object anywhere in the code, so it's useful for when you have a projectile disappear or when you have an enemy die.

Inside of the update section of the game loop, the entities inside of a GameWorld are easily updated by called the `updateEntities()` method on GameWorld.

    sheepWorld.updateEntities(); // update all of sheepWorld's SheepEntities

### Using BlockEntity
BlockEntity is a simple rectangle object that can collide with other BlockEntities; they are useful for games that involve collision like platforming games.

To make a BlockEntity move, you must change it's velocity vector. If its `anchored` property is true, it won't be able to move.

     // unanchored block
    BlockEntity block = new BlockEntity(world, 0, 0, 40, 40, false);
     // have it move towards the right
    block.getVelocity().setValues(2, 0);

Calling `update()` on the BlockEntity will cause it to update it's position, velocity, and handle any collision that happened with any other BlockEntities that are inside of its parent GameWorld.

When BlockEntities collide with one another the `collideWith()` method is called. You can make blocks do things when they collide together by overriding this method in a subclass, such as a spike that kills a player when they collide.

    public class SpikeBlock extends BlockEntity {
    
        @Override
        public void collideWith(BlockEntity other) {
            if (other instanceof Player) { 
                 other.removeParent(); 
            }
        }

    }

If you have a block that you don't want to collide with to other blocks, calling `setCollidable()` will change whether or not the block can collide with other blocks. This is useful for detecting collision with the `collideWith()` method while still letting other blocks pass through.