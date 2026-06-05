Page housing design documents for the game's UI.

 # Main Menu

The main menu will be composed of a title, a few buttons with different functionality and a grappling hook that will interact when you hover or press any button.

Concept

<p align="center"><img width="772" height="615" alt="image" src="https://github.com/user-attachments/assets/8f0e8c3a-5500-4c68-b189-7d8a06187241" /></p>

This is a simple example of a first iteration menu screen. It will change throughout production due to more ideas and feedback.

Pseudo-Code

<p align="center"><img width="799" height="528" alt="image" src="https://github.com/user-attachments/assets/e269eda0-a7dc-46b8-9150-0016553668a9" /></p>

This is a quick pseudo-code for how the functionality of the hook may be implemented.

Changes: 
1) 'Start' button name changed to 'Play', which will open the level selector  
2) Grapple hook will interact with the mouse instead of other buttons.
3) Buttons are triggered when the hook collides with them (issue fixed)

 # Level Selector

This will be a separate screen accessible by pressing 'Play', which will allow the user to choose any level they have unlocked, allowing for replay or continued progression.

<img width="513" height="490" alt="image" src="https://github.com/user-attachments/assets/ff753767-583c-40dd-bb99-90fd8fcdd4bd" />

This is the first iteration of the Level Selector window. The components include a title, the level button with 3 checkmarks (completion trackers e.g. stars), a back button, a next and previous button used to navigate between levels after completion and a tooltip text to let the user know they must complete a level before advancing to the next.

 # Achievement List

This will be a window either in the main menu or in-game UI where you can track your acquired achievements and see which ones you still need to get. Its only purpose is guiding the player to complete the game or challenges. They could be made to add onto the player's score or offer other incentives (unlocking different things later on).

<img width="620" height="627" alt="image" src="https://github.com/user-attachments/assets/bee24684-4dc6-4591-90f6-005eb3a1895f" />

This first iteration only has the achievement list itself and a tracker at the top right corner which will update as the player acquires achievements. This can change to offer the player more reasons to hunt for achievements.
