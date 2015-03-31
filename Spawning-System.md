Gilded Games Util includes a highly customizable entity spawning system. When using the default system included in vanilla, we had huge issues with controlling how many entities would in fact be spawned. This system can customize spawn rates of individual entities, groups of entities, and control under what conditions entities should spawn.

# How to use
## Creating a SpawnManager
To start with the spawning system, you have to create a `SpawnManager`. A `SpawnManager` is basically a group of entities that should be limited spawn on. 

```java
SpawnManager animals = SpawningCore.createAndRegisterSpawnManager(Aether.getDimensionID(), new AnimalChances());
```

Using the static method `createAndRegisterSpawnManager` you can get the `SpawnManager` to customize. The first argument is the dimension ID the entities should spawn in, and I'll get back to the second (`SpawnSettings`) in a bit.

## Adding entities
You can now add entities to the `SpawnManager` like this:

```java
animals.registerEntry(new SpawnEntry(EntityFlyingCow.class, minGroupSize, maxGroupSize, averageGroupsInArea, onGround);
```
The first argument of SpawnEntry is the `Entity` class it should spawn. The second and third arguments describe the group size entities spawn in. For example, cows can spawn in groups that are 1 to 4 cows in size. The next argument is a float describing the average amount of groups in an area. What an area is exactly I'll describe later. We chose an average of `0.65f` amount of groups. The fact that you can use floats here means you can customize the spawning rates to a big detail, and easily add very common or very rare entities. The `onGround` boolean is optional (defaults to `true`). You can put it on `false` for flying entities, like here:

```java
enemies.registerEntry(new SpawnEntry(EntityZephyr.class, 1, 4, 0.4f, false)
		{
			@Override
			public boolean shouldAttempt(World world, int x, int y, int z)
			{
				return world.isDaytime();
			}
		});
```
As you can see, you can override `shouldAttempt()` to stop certain entities from spawning under some conditions.

You can also add global conditions to a `SpawnManager`:
```java
animals.registerSpawnCondition(new SpawnCondition()
		{
			@Override
			public boolean canSpawn(int areaSize, ScheduledSpawn scheduledSpawn, Entity entity)
			{
                                 return entity.world.isDaytime();
			}
		});
```

As you may have noticed, we use two different `SpawnManagers` in the Aether, one for animals and one for enemies. This allows us to easily control the spawning between them all. 

## SpawnSettings
Let's lastly look at how to implement the `SpawnSettings` interface you have to pass along when creating the `SpawnManager`:

```java
public class EnemyChances implements SpawnSettings
{
	public int areaSize(){
		return 2;
	}
	public int groupScattering(){
		return 4;
	}
	public int maxSpawnAttempts(){
		return 25;
	}
	public int spawnDistanceFromPlayer(){
		return 6;
	}
	public int ticksBetweenUpdate(){
		return 40;
	}
	public int updatesBetweenRespawn(){
		return 70;
	}
	public float averageAmountOfEntitiesInArea(World world){
		switch (world.difficultySetting){
		case PEACEFUL:
			return 0;
		case EASY:
			return 3.6f;
		case NORMAL:
			return 4.4f;
		case HARD:
			return 5.2f;
		}
		return 4.3f;
	}
	public float amountOfEntitiesInAreaDeviation(World world){
		switch (world.difficultySetting){
		case PEACEFUL:
			return 0;
		case EASY:
			return 0.8f;
		case NORMAL:
			return 1;
		case HARD:
			return 1.3f;
		}
		return 1f;
	}
}

```
Basically, this is just a list of constants. `areaSize()` is the amount of chunks next to eachother that the system sees as an "area". So it represents an area of `areaSize() * 16` by `areaSize() * 16` blocks. We would recommend keeping it low, as it is easier to control and has much better performance. 

`groupScattering()`, next, is the amount of blocks entities in a group are apart from eachother at max. 

`maxSpawnAttempts()` gives the amount of times the system should try to spawn an `Entity` after it has failed for some reason.

`spawnDistanceFromPlayer()` is the amount of blocks around a player that entities should not spawn in. Higher is worse performance and can slightly break spawn controlling, but will decrease entities popping up in your field of view randomly.

`ticksBetweenUpdates()` is the amount of ticks between an update of the spawning system. Lower means slightly better results, but of course worsens performance. The results for 40 should easily suffice. Remember that there are usually 20 ticks in a second.

`updatesBetweenRespawn()` is the amount of updates (see last method) before the system should attempt to respawn entities in the area. Low means that killed entities are very quickly back in the area, and of course has much worse performance. We used 70 (140 seconds) for enemies, and 400 (1400 seconds = 23 minutes) for animals. 

`averageAmountOfEntities()` is the average amount of entities in the area defined with `areaSize()`. Remember that this is only for this `SpawnManager`. We for example have different results for the animals and the enemies `SpawnManager`. Like you can see in the code, you can also limit the amount of entities spawned in certain difficulties.

`amountOfAreaDeviation()` is the deviation of `averageAmountOfEntities()` in a Gaussian distribution. If you don't know what this means, a value of about 1/3 of `averageAmountOfEntities()` should be okay.

# Technicalities
How the system works. Not relevant if you just want to use it or don't understand the terms in here. 
## General algorithm
The system updates the areas around the players. When the area needs to respawn according to `updatesBetweenRespawn()`. 
* Create a new Random with seed: area coordinates + world seed. This ensures that an area always has the same distribution of enemies which can help immerse the player.
* Get the goal amount of entities for an area, by using a sample from a gaussian distribution using `averageAmountOfEntities()` as its average and `amountOfAreaDeviation` for the deviation. This ensures maximum control and (almost) no extremes.
* Get the current amount of entities in the area by doing a bounding box check. Only looks for the entities in the `SpawnManager` given.
* Keep scheduling spawns for entities until we're done with the list or until the goal amount of entities is reached. It's different for each area because the list is shuffled at the start. The amount of groups needed for a certain entity type is determined by another Gaussian sample, with the average given to the SpawnEntry for the average, and average / 2 for the deviation.
* Try to spawn the scheduled entities every update. Also checks if there are players too nearby according to `spawnDistanceFromPlayer()`. 

# Future work
We might make the interface for adding conditions to spawning easier, and add more parameters passed to the `SpawnSettings`. We will likely also make it easier to have certain entities only spawn in certain biome's. If the system is at all limiting for you, please mention it.
