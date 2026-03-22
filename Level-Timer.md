# Key Functionalities:
* The timer starts when the level is loaded and an input from the player is detected (it does not start if the player is idling);
* It is built in the format MM:SS to maintain simplicity and adhere to the UI design;
* If the player is killed, the timer will restart automatically once the level is re-loaded and player input is received;
* If the player passes a checkpoint (in case we decide to have them), the timer will save the value at the moment of passing the checkpoint;
* If the player dies and re-spawns at the checkpoint, the timer will start from the saved value automatically, without needing player input;
* The final timer values are passed into Steam achievements and leaderboard, along with username.