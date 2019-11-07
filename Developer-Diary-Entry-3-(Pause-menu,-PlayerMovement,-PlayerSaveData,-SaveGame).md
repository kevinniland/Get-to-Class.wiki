Welcome to the third development diary for "Get To Class". In this entry, we will take a look at the pause menu, player movement, player save data, and the save game.

# PauseMenu
The pause menu UI displays a pause menu whenever the player presses a certain button. The pause system is implemented by freezing time when the key is pressed to pause and enabling the UI object and then unfreezing time and disabling the UI object when the key is pressed to unpause the game.

We have three public variables: a boolean to determine if the game is paused or not, a reference to the UI game object, and a reference to the PlayerMovement script.

The PauseMenu script contains four functions: Update, ResumeGame, PauseGame, and QuitGame.

In Update, we use an if statement to pause the game or resume the game depending on the context. If the game is paused i.e. the boolean variable isGamePaused is set to true, we resume the game if the player presses the pause button. Otherwise, we pause the game.

In ResumeGame, we disable the pause menu UI, set the time scale of the game to normal, and set isGamePaused to false.

In PauseGame, we enable the pause menu UI, set the time scale of the game to 0 (effectively pausing the game), and set isGamePaused to true.

In QuitGame, we simply call Application.Quit which will quit the game.

# PlayerMovement
In the PlayerMovement script, we add two functions: SaveGameState and LoadGameState.

In SaveGameState, we call the SavePlayerData function from the SaveGame script and pass in 'this' i.e the player's info.

In LoadGameState, we create a Vector3 that will contain the player's saved postion. From here, we retrieve the saved player's x, y, and z positions and store them in the Vector3. We then set the current position of the player to that of the saved position.

# Player save data
In this script, we save data related to the player, such as their position when the game was saved. We have one variable, a float array that will store the vector coordinates of the player.

We have one function, PlayerSaveData. We pass in a reference to the PlayerMovement script. Create a new float array of size 3. We then pass in the 3 different transform positions of the player (x, y, and z).

# Save Game
In the SaveGame script, we first mark the class as static. This is done to prevent multiple versions of the same save from being created. 

In SavePlayerData, we pass in a reference to the PlayerMovement script. We create construct a BinaryFormatter which will be used to serialize the player save data and a file stream. We specify a save file path using "Application.persistentDataPath". We then use "FileStream" create a new file at that location.

We then created a "PlayerSaveData" object and serialized the filestream and save data.

In LoadPlayerData, we load the save data by checking if a save file exists at the specified file path. If there is, open the file, deserialize it and return the data. 

That concludes the third developer diary. In the next one, we will take a look at creating the enemy characters.