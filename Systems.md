# Level Timer
## Key Functionalities:
* The timer starts when the level is loaded and an input from the player is detected (it does not start if the player is idling);
* It is built in the format MM:SS to maintain simplicity and adhere to the UI design;
* If the player is killed, the timer will restart automatically once the level is re-loaded and player input is received;
* If the player passes a checkpoint (in case we decide to have them), the timer will save the value at the moment of passing the checkpoint;
* If the player dies and re-spawns at the checkpoint, the timer will start from the saved value automatically, without needing player input;
* The final timer values are passed into Steam achievements and leaderboard.

# Saving System
## Values to be saved on local machine (non-exhaustive list):
* Player stats (points/coins/keys/lives);
* Level progression (nr of unlocked/completed levels)
* Timer value? - TBD in design meeting (My proposition is to not save timer values and levels that are not completed to maintain arcade-style gameplay)
* Player position? - same as above, no need to save player position on incomplete levels - this solution saves development time and effort, but also 
decreases the processing costs, time and risk of corrupted data;

# Steam
## Achievement Ideas (TBD with team in design meeting):
* Having played through all the levels we will be able to determine their difficulty level and will be able to come up with a time to beat for some levels
which could be made into Steam achievements;
* Beating your own record for a level;
* Not using a resource (grapple/key/etc) to pass a level;
* Dying for the first time;
* Completing all the levels;
* Killing first enemy;

## Leaderboard:
The leaderboard uses the Steam API to compile whatever data you feed into it into an online scoreboard. My proposition is to add the usernames and the respective times. 
Potential problems/questions:
* How do we build the leaderboard, per level or per total time to complete game? (My proposition is per total time taken to complete the game)
* What other useful data should the leaderboard contain?










