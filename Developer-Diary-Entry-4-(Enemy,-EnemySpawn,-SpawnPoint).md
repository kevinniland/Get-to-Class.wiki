In this developer diary, we will look at creating the enemy, and spawning the enemies at certain spawn points.

## Enemy
We first create an Enemy script. This script does nothing at the moment. For now, we will use it to allow us to perform other things with our enemy.

## EnemySpawner
In EnemySpawner, we spawn enemies at certain spawn points. Firstly, create a reference to the enemy script, and define a spawn delay and interval. We also create a list of spawn points and reference to the enemy parent.

In Start, we simply get the enemy parent and a list of the spawn points. We also call the "SpawnRepeating" method.

In SpawnRepeating, we simply use "InvokeRepeating" to call the Spawn function and pass in the spawn interval and delay.

In Spawn, we define a random index and pass this into the spawn points array, which we will call the current point of the enemy. We then instantiate the enemy and set the enemy position to the "currPoint" variable we defined earlier.

## SpawnPoint
This script simply creates gizmos that we can visually see. These gizmos are used to represent where each enemy will spawn.

That concludes the fourth developer diary. In the next developer diary, we will look at starting the jump mechanic for the player.