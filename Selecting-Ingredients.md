# Game Scene Breakdown - The Herb Wall
### Basic Information
Camera Mode/Perspective &nbsp;&nbsp;&nbsp;&nbsp; FIRST PERSON, 2D  
Primary Style of Play &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; POINT AND CLICK, DRAG AND DROP

### Visuals
When selecting ingredients, players interact with the Herb Wall - an interface that is set up to look like a wall full of drawers situated beside the apothecary's desk. As this section of the game is a visual puzzle/riddle, it has more visual assets involved, and focus on their quality will be vital to the gameplay experience.

Since gameplay hinges on being able to interact with the drawers in the scene, any other required UI should not interfere with the drawers layout or block raycasts on them. As such, the inventory is located below the drawers, and the Herb Compendium icon is placed beside them to the left.

***

# Mechanic Explanation
In this section, the player's goal is to identify the correct ingredients to use in order to treat their client. They will have access to the Herb Compendium and the information in the Diagnosis Sheet, and can take cuttings of any herb in the scene – but should choose wisely, as their inventory only has room for 5 ingredients (the maximum number of ingredients possible in a single treatment), and anything present in it at time of submission will be included in the treatment.

Players should use the recipe from the Diagnosis Sheet and the riddle in the Herb Compendium to direct their search.

Herbs are stored in drawers that the player can click on to open up and inspect. When the drawer opens, the plant sprite is revealed, and upon dragging the mouse over the sprite, the Botanical Codex appears to inform the player about that specific plant. The Botanical Codex gives the name of the plant, as well as a unique element that may or may not impact its efficacy in the treatment. Players will need to use what they know to find the correct plants for each section of the treatment.

Once the player is happy with their ingredients, they submit the items in their inventory to the client. This finalises the treatment and sends the player into the summary/end of day screen.

**Target/Effect Key**

Fortify = Red <img width="20" height="20" alt="8922cc01" src="https://github.com/user-attachments/assets/d9232b9c-6e19-4dc1-8b9f-cc01bb3bad0c" />

Ease = Blue <img width="20" height="20" alt="c4cc987b" src="https://github.com/user-attachments/assets/c0ac660d-b74e-4511-ae52-99ea0c3d79cd" />

Heal = Green <img width="20" height="20" alt="b0cd256b" src="https://github.com/user-attachments/assets/4a28ffe0-a7ed-4dfd-89e2-3d3e69795aed" />

Mind = Soft, Delicate <img width="20" height="20" alt="91d166bb" src="https://github.com/user-attachments/assets/28f2e992-7208-4070-8789-0a3d9f528bfb" />

Body = Tough, Robust <img width="20" height="20" alt="85872082" src="https://github.com/user-attachments/assets/790baf6e-c3d5-476d-a3a7-31adcfdef4c7" />

***

# Riddle Example
In this example, the player is trying to identify the correct herb to use to achieve the most potent fortification effect.
 
### Information from the Diagnosis Sheet:
Treatment plan &emsp;&emsp;&nbsp; Fortify Mind   

Client &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; Pangolin  

Size &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; Medium

Diet &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; Omnivore 

### Information from the Herb Compendium:

"Fortify = red"

"Mind = delicate"

### Method of Approach:
In this scenario, players have to look around the area for plants that have red on them and plants that appear intricate, soft, and delicate. Players must also take the clients specific requirements into account - their size and their diet. Clicking on them magnifies the sprite and gives a brief description of its unique properties.

HERB 1
- Red stem ✅
- Only works for small animals ❌ 

HERB 2
- Red stem ✅
- Works for medium animals, however only carnivores can consume ❌

HERB 3
- Red stem ✅
- Works for medium animals and can be eaten by omnivores and herbivores ✅ 

***

[Home](https://github.com/Valmihra/Apothekitty/wiki)