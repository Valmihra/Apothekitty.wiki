# Game Scene Breakdown - The Herb Wall
### Basic Information
Camera Mode/Perspective &nbsp;&nbsp;&nbsp;&nbsp; FIRST PERSON, 2D  
Primary Style of Play &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; POINT AND CLICK, DRAG AND DROP

### Visuals
When selecting ingredients, players interact with the Herb Wall - an interface that is set up to look like a wall full of drawers situated beside the apothecary's desk. As this section of the game is a visual puzzle/riddle, it has more visual assets involved, and focus on their quality will be vital to the gameplay experience.

Since gameplay hinges on being able to interact with the drawers in the scene, any other required UI should not interfere with the drawers layout or block raycasts on them. As such, the inventory is located below the drawers, and the Herbalist's Guide icon is placed beside them.

***

# Mechanic Explanation
In this section, the player's goal is to identify the correct ingredients to use in order to treat their client. They will have access to the Herbalist’s Guide and the information in the Diagnosis Sheet, and can take cuttings of any herb in the scene – but should choose wisely, as their inventory only has room for 5 ingredients (the maximum number of ingredients possible in a single treatment), and anything present in it at time of submission will be included in the treatment.

Players should use the recipe from the Diagnosis Sheet and the riddle in the Herbalist's Guide to direct their search.

Herbs are stored in drawers that the player can click on to open up and inspect. When the drawer opens, the plant sprite is revealed, and upon dragging the mouse over the sprite, the Herbalist's Note appears to inform the player about that specific plant. The Herbalist's Note gives the name of the plant, as well as a unique element that may or may not impact its efficacy in the treatment. Players will need to use what they know to find the correct plants for each section of the treatment.

Once the player is happy with their ingredients, they submit the items in their inventory to the client. This finalises the treatment and sends the player into the summary/end of day screen.

***

# Riddle Example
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

***

[Home](https://github.com/Valmihra/Apothekitty/wiki)