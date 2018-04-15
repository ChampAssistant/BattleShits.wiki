DeploymentController.vb
Line 3: The DeploymentController controls the players actions during the deployment phase. (Useful)

Line 33: Handles user input for the Deployment phase of the game. (not Useful)

Line 36: Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment. (Useful)

Line 78: The user has clicked somewhere on the screen, check if it’s is a deployment and deploy
the current ship if that is the case. (Useful)

Line 82: If the click is in the grid it deploys to the selected location with the indicated direction. (not Useful)

Line 90: 'Calculate the row/col clicked. (Useful)

Line 109: Draws the deployment screen showing the field and the ships that the player can deploy. (Useful)

Line 115: 'Draw the Left/Right and Up/Down buttons. (Useful)

Line 118: 'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP) (not Useful)

Line 119: 'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP) (not Useful)

Line 122: 'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP) (not Useful)

Line 123: 'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP) (not Useful)

Line 126: 'DrawShips (Useful)

Line 133: '    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                    'Else
                    '    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) (Useful)

Line 156: Gets the ship that the mouse is currently over in the selection panel. (Useful)

Line 158: <returns>The ship selected or none</returns> (Useful)

DiscoveryController.vb

Line 4: The battle phase is handled by the DiscoveryController. (Useful)

Line 9: Handles input during the discovery phase of the game. (not Useful)

Line 12: Escape opens the game menu. Clicking the mouse will attack a location. (Useful)

Line 26: Attack the location that the mouse if over. (Useful)

Line 33: 'Calculate the row/col clicked (Useful)

Line 46: Draws the game during the attack phase. (Useful)

EndingGameController.vb

Line 4: The EndingGameController is responsible for managing the interactions at the end of a game. (Useful)

Line 11: Draw the end of the game screen, shows the win/lose state. (Useful)

Line 38: Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame. (Useful)

GameController.vb

Line 4: The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game. (Useful)

Line 19: Returns the current state of the game, indicating which screen is currently being used (not Useful)

Line 22: <value>The current state</value> <returns>The current state</returns> (Useful)

Line 31: Returns the human player. (not Useful)

Line 33: <value>the human player</value> <returns>the human player</returns> (Useful)

Line 42: Returns the computer player. (not Useful)

Line 44: <value>the computer player</value> <returns>the computer player</returns> (Useful)

Line 53: 'bottom state will be quitting. If player exits main menu then the game is over. (Useful)

Line 56: 'at the start the player is viewing the main menu (Useful)

Line 61: Starts a new game. (not Useful)

Line 64: Creates an AI player based upon the _aiSetting. (Useful)

Line 69: 'Create the game (Useful)

Line 72: 'create the players (Useful)

Line 84: 'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged (not Useful)

Line 92: Stops listening to the old game once a new game is started (Useful)

Line 96: 'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged (not Useful)

Line 102: Listens to the game grids for any changes and redraws the screen when the grids change. (Useful)

Line 105: <param name="sender">the grid that changed</param> <param name="args">not used</param> (Useful)

Line 133: <summary> Listens for attacks to be completed. </summary> <param name="sender">the game</param> <param name="result">the result of the attack</param> <remarks> Displays a message, plays sound and redraws the screen </remarks> (Useful)

Line 180: Completes the deployment phase of the game and switches to the battle mode (Discovering state) (not Useful)

Line 184: This adds the players to the game before switching state. (Useful)

Line 196: <summary> Gets the player to attack the indicated row and column. </summary> <param name="row">the row to attack</param> <param name="col">the column to attack</param> <remarks> Checks the attack result once the attack is complete </remarks> (Useful)

Line 210: <summary> Gets the AI to attack. </summary> <remarks>Checks the attack result once the
</remarks> (Useful)

Line 222: <summary>Checks the results of the attack and switches toEnding the Game if the result was game over.</summary><param name="result">the result of the lastattack</param><remarks>Gets the AI to attack if the result switchedto the AI player.</remarks>
(Useful)

Line 239: <summary>Handles the user SwinGame. </summary><remarks>Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game. </remarks> (Useful)

Line 247: 'Read incoming input events (Useful)

Line 271: <summary>Draws the current state of the game to the screen. </summary><remarks>What is drawn depends upon the state of the game.</remarks> (Useful)

Line 301: <summary>Move the game to a new state. The current state is maintained so that it can be returned to. </summary> <param name="state">the new game state</param> (Useful)

Line 312: <summary> End the current state and add in the new state.</summary> <param name="newState">the new state of the game</param> (Useful)

Line 321: <summary> Ends the current state, returning to the prior state </summary>

Line 328: <summary>Sets the difficulty for the next level of the game.</summary><param name="setting">the new difficulty level</param> (Useful)

GameLogic.vb

Line 3: 'Opens a new Graphics Window (Useful)

Line 6: 'Load Resources (Useful)

Line 11: 'Game Loop (Useful)

Line 19: 'Free Resources and Close Audio, to end the program. (Useful)

GameResources.vb

Line 14: 'Backgrounds (Useful)

Line 19: 'Deployment (Useful)

Line 26: 'Ships (Useful)

Line 33: 'Explosions (Useful)

Line 53: <summary> Gets a Font Loaded in the Resources </summary> <param name="font">Name of Font</param> <returns>The Font Loaded with this Name</returns> (Useful)

Line 63: <summary> Gets an Image loaded in the Resources </summary> <param name="image">Name of image</param> <returns>The image loaded with this name</returns> (Useful)

Line 73: <summary> Gets a sound loaded in the Resources </summary> <param name="sound">Name of sound</param> <returns>The sound with this name</returns> (Useful)

Line 83: <summary> Gets the music loaded in the Resources </summary> <param name="music">Name of music</param> <returns>The music with this name</returns> (Useful)

Line 105: <summary> The Resources Class stores all of the Games Media Resources, such as Images, Fonts Sounds, Music. </summary> (Useful)

GameState.vb

Line 2: The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player. (Useful)

Line 9: The player is viewing the main menu. (Useful)

Line 14: The player is viewing the game menu(Useful)

Line 19: The player is looking at the high scores (Useful)

Line 24: The player is altering the game settings (Useful)

Line 29: Players are deploying their ships (Useful)

Line 34: Players are attempting to locate each others ships (Useful)

Line 39: One player has won, showing the victory screen (Useful)

Line 44: The player has quit. Show ending credits and terminate the game (Useful)

HighScoreController.vb

Line 5: <summary> Controls displaying and collecting high score data  </summary> <remarks> Data is saved to a file. </remarks> (Useful)

Line 15: The score structure is used to keep the name and score of the top players together. (Useful)

Line 22: <summary> Allows scores to be compared to facilitate sorting </summary> <param name="obj">the object to compare to</param> <returns>a value that indicates the sort order</returns> (Useful)

Line 40: <summary>Loads the scores from the highscores text file.</summary><remarks>The format is# of scores NNNSSS	Where NNN is the name and SSS is the score </remarks> (Useful)

Line 78: <summary> Saves the scores back to the highscores text file. </summary> <remarks> The format is # of scores NNNSSS 	 Where NNN is the name and SSS is the score </remarks> (Useful)

Line 105: Draws the high scores to the screen. (Useful)

Line 133: Handles the user input during the top score screen. (Useful)

Line 142: <summary>Read the user's name for their highsSwinGame.</summary><param name="value">the player's sSwinGame.</param><remarks>This verifies if the score is a highsSwinGame.</remarks> (Useful)

MenuController.vb

Line 3: <summary>The menu controller handles the drawing and user interactionsfrom the menus in the game. These include the main menu, gamemenu and the settings menu.</summary> (Useful)

Line 11: <summary>The menu structure for the game.</summary><remarks>These are the text captions for the menu items.</remarks> (Useful)

Line 52: Handles the processing of user input when the main menu is showing (Useful)

Line 71: <summary> Handle input in the game menu. </summary> <remarks> Player can return to the game, surrender, or quit entirely </remarks>

Line 80: <summary>Handles input for the specified menu.</summary><param name="menu">the identifier of the menu being processed</param><param name="level">the vertical level of the menu</param><param name="xOffset">the xoffset of the menu</param><returns>false if a clicked missed the buttons. This can be used to check prior menus.</returns> (Useful)







