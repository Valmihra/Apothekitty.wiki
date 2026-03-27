## Game Scene Breakdown
### Basic Information
Camera Mode/Perspective &nbsp;&nbsp;&nbsp;&nbsp; THIRD PERSON, 2D  
Primary Style of Play &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; EXPLORATION/INTERACTION

### Visuals
This is a side scrolling 2D environment like Night in the Woods or Little Misfortune. As this section of the game is the visual puzzle/riddle, it has more visual assets involved.

The character can move in this section, and while it’s important for the player to see the environment, there should also be some minimal UI elements that allow them to pull up the Herbalist’s Guide/Diagnosis sheet or check the contents of their inventory.

***

## Mechanic Explanation
This section of the game functions as a little eye-spy level that the player can move left/right in. All the plant sprites are hidden in the environment for the player to find and click on/press E to interact with. 

Clicking on a plant will bring up a separate screen that magnifies the sprite, allowing for closer inspection. In this screen, it gives the name of the plant, as well as a unique element that may or may not impact its efficacy in the treatment. Players will need to use what they know to find the correct plants for each section of the treatment.

They will have access to the Herbalist’s Guide and the information in the diagnosis sheet, and can take cuttings of any sprite in the scene – but should choose wisely, as their inventory (satchel) only has room for 5 ingredients (the maximum number of ingredients possible in a single treatment).

There is a crafting/brewing station near the start of the area that players can put their satchels on when they are finished foraging. Dragging the items into the correct slots at this station finalizes the treatment and sends the player into the summary/end of day phase.

## Riddle Example
In this example, the player is trying to identify the correct herb to use to achieve the most potent fortification effect.
 
### Information from the Diagnosis Sheet:
Treatment plan &emsp;&emsp;&nbsp; Fortify Mind   
Client &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; Pangolin  

### Information from the Herbalist's Guide:
"All herbs with a fortification property have fuzz on their stems."

### Method of Approach:
In this scenario, players have to look around the area for plants with fuzzy stems. Clicking on them magnifies the sprite and gives a brief description of its unique properties.

FLOWER 1
- Fuzzy stem ✅
- Only works for physical issues ❌ -- (target is mind)

FLOWER 2
- Fuzzy stem ✅
- Gives insectivores indigestion ❌ -- (pangolins are insectivores)

FLOWER 3
- Fuzzy stem ✅
- Effect nullified if the target is spirit ✅ -- (target is mind)