# Game Scene Breakdown
### Basic Information
Camera Mode/Perspective &nbsp;&nbsp;&nbsp;&nbsp; FIRST PERSON, 2D  
Primary Style of Play &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; NAVIGATING UI INTERFACES

### Visuals
Visually, the screen in this section is like Papers, Please. UI elements are designed to look like books and sheets of paper that the player can sift through for information. The character is static in this mode and would not even actually need to be present in the scene.

***

# Mechanic Explanation
In this section, the player’s goal is to fill in a diagnosis sheet for their client(s). To do this, they must read the client’s letter and flip through the Grimoire to find a description that matches the client’s symptoms. Once they’ve found a match, they can select that entry by clicking on it, which then brings out the diagnosis sheet to fill in.

The Diagnosis Sheet automatically fills out with the basic client information and ailment selected by the player. Below this section is the treatment plan, which is what must be filled in. Here, the player comes up with a “recipe” for a treatment that would logically help with the client’s ailment. Hints in the ailment’s grimoire entry will give players everything they need to fill it in. 

### Filling in the Sheet
All treatments need at least two ingredients; one to determine the treatment’s **PRIMARY EFFECT**, and one to determine the effect’s **TARGET**. 
In later days, more complicated treatments can include a secondary ingredient effect and its associated target AND/OR an ingredient that modifies the effect of the primary ingredient, but the method is always the same.

There are only three primary ingredient effects to choose from, and three targets. In the UI, these are selected via separate dropdown menus, and the modifiers can be chosen by checking their corresponding boxes.

Once filled in, the proposed effect of the recipe will be written out at the bottom of the sheet, and the player will be allowed to move into phase two.

# Ingredient Effects in More Detail
There are only three primary ingredient effects:
- Fortify &emsp;&emsp;&nbsp; (builds resilience, strengthens immunity)
- Heal &emsp;&emsp;&emsp; (fixes something harmed, regeneration)
- Ease &emsp;&emsp;&emsp; (calms mind, dulls/soothes pain)

There are three targets:
- Mind &emsp;&emsp;&emsp; (mental ailment)
- Body &emsp;&emsp;&emsp; (physical ailment)
- Spirit &emsp;&emsp;&emsp; (possession event)

Secondary ingredients and effects use these same ingredients in their dropdowns.

Selecting “Enhancer” just boosts the treatment’s strength.  
Selecting “Invertor” changes the primary effect to its inverted state

The inverted ingredient effects are as follows:
- Fortify &emsp;&emsp;&nbsp; > &emsp;&emsp;&emsp; Weaken
- Heal &emsp;&emsp;&emsp; > &emsp;&emsp;&emsp; Damage
- Ease &emsp;&emsp;&emsp; > &emsp;&emsp;&emsp; Frenzy

These would be necessary in certain situations, such as with dangerous possessions or clients.

### Example Recipes
- Fortify Body &nbsp;&nbsp;&nbsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; (mandatory dropdowns only)
- Ease Mind &nbsp;&nbsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; (mandatory dropdowns only)
- Enhanced Heal Mind &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; (mandatory dropdowns + enhance)
- Weaken Spirit, Heal Body &nbsp;&emsp;&emsp;&emsp;&emsp;(mandatory dropdowns, invert, secondary dropdowns)

***

[Home](https://github.com/Valmihra/Apothekitty/wiki)
