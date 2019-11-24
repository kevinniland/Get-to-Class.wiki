In this developer diary, we will look at the player jump mechanic.

# Jump
To get the player to jump, we use a number of variables to achieve this, most notably isGrounded to check if the player is in the air or not and jump velocity and height. We also create a LayerMask object. This is used to determine whether or not to test a certain object (in this case the player) against a layer (the ground) by using an integer value of 1 (true) or 0 (false).

## Update
In Update, we check if the player is grounded and if the player has pressed the jump button. If true, the player character will "jump". This is achieved by multiplying the value of Vector2.up by the jump velocity plus the height.

We also call the JumpAndMove() function.

## JumpAndMove
In this function, we simply move the player left or right in the air depending on the arrow key that has been pressed. If the the right arrow key is pressed, the Vector2 is updated by positively increasing the move speed. The opposite is done if the left arrow key is pressed.

## IsGrounded
In this function, we check if the player is grounded by creating a RaycastHit2D object and...