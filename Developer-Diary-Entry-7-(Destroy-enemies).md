Welcome to the seventh development diary for "Get To Class". In this entry, we will take a look at how the player character can destroy enemies.

# Enemy
To achieve this, we simply add an OnTriggerEnter2D funciton inside our empty Enemy script which is attached to our Enemy sprite. 

First, we create a private variable - a reference to the RigidBody on our Enemy sprite. We then just use one function - OnTriggerEnter2D and pass in a Collider2D. Using this collider, we will determine if the tag of the collider's tag is equal to that of the player's tag. If it is, we call Destroy and pass in this.gameObject (in this case, the game object is the Enemy itself).