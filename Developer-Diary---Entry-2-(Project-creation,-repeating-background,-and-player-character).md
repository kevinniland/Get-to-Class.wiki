Welcome to the second development diary for "Get To Class". In this entry, we will take a look how a repeating background was achieved and the initial player character.

# Repeating Background
This was achieved using a short script that is attached to the main camera. 

We define two public variables; a game object array that contains the background levels and a choke that..
We define two private variables; a reference to the camera and a Vector2 that holds the screen bounds of the camera.

We have four functions; Start, LoadChildObjects, repositionChildObjects, and LateUpdate. 

In Start, we first define the main camera. Then we need to retrieve the dimensions of the camera in the world space using ScreenToWorldPoint and pass in a Vector3 of the screen width, height, and the z position of the camera. Finally, we iterate through the game objects contained in the list. In the foreach loop, gameObject creates a local reference which contains the value of the current row in the list. Doing this, we can call the function LoadChildObjects and pass gameObject in as a reference.

In LoadChildObjects