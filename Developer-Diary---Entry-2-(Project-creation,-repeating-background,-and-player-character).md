Welcome to the second development diary for "Get To Class". In this entry, we will take a look how a repeating background was achieved and the initial player character.

# Repeating Background
This was achieved using a short script that is attached to the main camera. 

We define two public variables; a game object array that contains the background levels and a choke that..
We define two private variables; a reference to the camera and a Vector2 that holds the screen bounds of the camera.

We have four functions; Start, LoadChildObjects, repositionChildObjects, and LateUpdate. 

In Start, we first define the main camera. Then we need to retrieve the dimensions of the camera in the world space using ScreenToWorldPoint and pass in a Vector3 of the screen width, height, and the z position of the camera. Finally, we iterate through the game objects contained in the list. In the foreach loop, gameObject creates a local reference which contains the value of the current row in the list. Doing this, we can call the function LoadChildObjects and pass gameObject in as a reference.

In LoadChildObjects, we pass in a reference to the levels game object. First, we get the object width (width of the background) and the childs needed. We then create a clone of the background and instantiate it. Inside a for loop, we instantiate game object clones of the clone we created earlier, set the parent and position of it for the the amount of child objects needed. At the end of LoadChildObjects, we destroy the clone.

In repositionChildObjects, we pass in the reference to the game object again. We create a transform array that will hold the positions of the child objects firstly. .....


# Follow Player
The script that allows the camera to follow the player is extremely short. We first set a reference to the player and Vector3 offset. 

In Start, we simply calculate the offset (the offset is ....).

In LateUpdate, we set the position of the camera's transform to be the same as the player's, but offset by the calculated offset distance in Start. 

# Player Movement
The script that allows the player to move is relatively simple as well. We first set and serialize a move speed for the player. 

In Update, we only call the Move method.

In Move, we get an input from the user first (deltaX). After that, we calculate the new position of the player by adding the player input to the current position of the player. These two lines of code will move the player along the X axis. This script does not move the player alongside the Y axis i.e jumping. To ensure the player doesn't move up or down, we simply create a deltaY variable, get the vertical axis and "add" it to the current Y position of the player (in reality, this doesn't change ever). Finally, we set the player's overall new position to a new Vector2 and pass in the calculated X position and transform.position.y.

That concludes the second development diary for "Get to Class". In the next entry, we will look at the pause menu, more player movement, player save data, and the save game.