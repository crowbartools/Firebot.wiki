## How do I switch scenes?
This could get a bit confusing so stay with me. Essentially, you don't switch scenes. 

Each scene is associated with a user group. So, if someone wants to switch scenes they actually need to switch to the user group that has that scene associated with it.

For example, if a viewer is looking at the "default" scene and wants to see the "game controls" scene. They will need to change from the "default" user group to the "game controls" user group.

## Okay, how do I do that?
One of the effect types for buttons in Firebot is a group switch. When a user clicks this button they'll be switched into whatever group you specify.

So, for the example above, you'd create a custom group called "Game Controls" using the "Groups" tab of Firebot. You'd would not manually add anyone to this group.

Then for a button you'd add the "Change Group" effect and make it switch people to this new custom group. 

Finally, in Firebot you'd go to the settings tab for this board, and associate the scene with game controls to the new custom group you made.

Remember, you'll need to add a second change scene button so they can get back to where they were originally.