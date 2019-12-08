Welcome to the ninth development diary for "Get To Class". In this entry, we will take a look at how the player character moves on Android.

# Player Movement - Buttons (Left and Right)
To move the player on Android, this is accomplished by simply creating two buttons and using scripts to determine whether or not the button has been pressed or not. Initially, as layed out in the design document, a joystick was to be used for player movement on Android. However, I felt like this would have been too much work and mostly a waste to create a fully functioning joystick if the character can only move left and right.

The script to enable player movement on Android is relatively short:
It contains a reference to the player movement script and a boolean to determine if the player is moving or not. We then have two functions: KeyUp and KeyDown. If KeyUp is called i.e. the button is not pressed, then the player is not moving. If KeyDown is called i.e. the button is pressed, the player is moving. In the Update function, we then move the player left or right by adding on a movement speed to the player's x position. The player's y co-ordinate isn't affected by this. 

# Player Movement - Touch (Jumping)
To allow the player to jump on Android, the designer has decided that touching anywhere on the screen will jump the player. To implement this, all that needs to be added into the Jump script we previosly did was the following line of code:

`(Input.touchCount > 0 && Input.GetTouch(0).phase == TouchPhase.Began)`

This first checks if the touch count is greater than 0 and then gets the first touch, essentially and then enables...