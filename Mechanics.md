## Core Mechanics
(Primary mechanics to focus on)

### The Diagnosis Sheet
In this section, the player’s goal is to fill in a Diagnosis Sheet for their client(s). They must read the client’s letter and flip through the Grimoire to find a description that matches the client’s symptoms. They select a matching entry by clicking on it, which 'unlocks' the Diagnosis Sheet to fill in.

The Diagnosis Sheet automatically contains the basic client information and ailment selected by the player. Players need to fill in the section below this, which details the plan for treatment. The player comes up with a “recipe” for a treatment that would logically help with the client’s ailment. Hints in the ailment’s associated Grimoire entry will give players everything they need to fill it in. 

> For more information about the Diagnosis Sheet, click [here](https://github.com/Valmihra/Apothekitty/wiki/Mechanics-The-Diagnosis-Sheet). 

### Foraging for Ingredients

This section of the game functions as an eye-spy level that the player can navigate through. Plant sprites are hidden in the environment for the player to find and interact with. Clicking on a plant will bring up a separate screen that magnifies the sprite, allowing for closer inspection. This screen gives the name of the plant, along with some information about its unique properties, which may impact its efficacy in the treatment. 

Players will need to use what they know to find the correct plants for each section of the treatment. They will have access to the Herbalist’s Guide and the information in the Diagnosis Sheet, and can take cuttings of any sprite in the scene – but should choose wisely, as their inventory (satchel) only has room for 5 ingredients (the maximum number of ingredients possible in a single treatment).
There is a crafting/brewing station near the start of the area that players can put their satchels on when they are finished foraging. Dragging the items into the correct slots at this station finalizes the treatment and sends the player into the summary/end of day phase. 

> For more information about Foraging for Ingredients, click [here | LINKS TO SEPARATE PAGE](url). 

***
## Movement
(of player, of items (if applicable), of npcs, etc.)
***
## Interactions
(that player can make with items, UI, etc.)
***
## UI/UX
(functions of UI displayed)

### Client Letters
This UI is designed to look like a letter from a client. As a rule, this UI includes dedicated spaces for:
* The client's name
* Their species
* A character portrait
* Any relevant allergies/requirements they may have
* A paragraph detailing what's wrong with them from the client's perspective  

This letter is static, and primarily exists to feed the player information about the client that may be relevant to the Diagnosis Sheet, along with some potentially misleading information for them to sift through.

### Grimoire
This UI is designed to look like a thick tome, and functions as a compendium of ailments for the player to read through.
Each ailment has its own separate "page" in the Grimoire, which contains dedicated spaces for:
* The name of the ailment
* A description of the ailment's symptoms and effects
* An image that depicts the ailment/the ailment's impact

In terms of navigation/interaction, it should also include:
* An area in the bottom corner that allows players to move to the next page
* An area on the page that lets the player "select" the entry as the relevant ailment
* (possibly?) Tabs on the side of the book for quick navigation

The player compares the client's description with the information in these entries, and selects the one they believe best matches what their client is experiencing. These two UI elements are therefore present on the screen at the same time, and are crucial in determining how to fill out the Diagnosis Sheet.

> [!NOTE]
> ON ORGANISATION:  
> Currently undecided on the method of organisation for the entries (eg. alphabetical? ordered by severity? something else?)  
>  
> ON VISUAL LAYOUT:  
> From a design perspective, perhaps we have several different "layouts" for the entries? All with the same information/text boxes, etc. just ordered slightly differently to keep a bit of visual interest?


### Diagnosis Sheet
This UI is designed to look like another sheet of paper, this time more formal, collating all relevant information in an organised manner.
It has two main sections; one which is static and one which the player must fill out.
The static section contains the key client information, as well as the ailment as selected by the player.

The interactable section contains two elements that must be selected from:
* A dropdown dedicated to the primary ingredient's effect
* A dropdown dedicated to the what this effect is targeting

As well as several optional elements, depending on difficulty:
* A dropdown for a secondary ingredient's effect
* A dropdown for what this effect is targeting
* A box to opt in to enhancing the strength of the first effect
* A box to opt in to inverting the first effect

This is how players lock in their "answer" for the first phase of each day. It is the most complex UI in the game, but even so, it is only realistically made up of 6 elements, and it is impossible for them all to be in effect at once. Both types of dropdown only contain three possible choices each, and the enhancer and invertor cannot be used simultaneously. This prevents the process from being too intimidating, and feeds nicely into the second phase of the day, which uses the completed version of this UI as a static reference sheet while foraging.

### Herbalist's Guide
Similar to the Grimoire, the Herbalist's Guide is set up to look like a book. In conjunction with the finished Diagnosis Sheet from phase one, the Herbalist's Guide functions as a riddle that helps the player figure out which specific plants to use in their treatment.

It is primarily static, and ordered by category. These categories are the same as the ones in the Diagnosis Sheet; ingredients that create an effect, ones that determine where to focus that effect, ones that enhance a treatment, and ones that invert an effect. It describes universal features shared by all plants in each category, which allows the player to seek out plants with those features and compare them to find the ideal ingredient.

> [!NOTE]
> This UI could either be a single sheet with all the information on it, or perhaps a smaller sized book with entries for each category on separate pages. That way, it could be kept onscreen and flipped through while the plant is being inspected, allowing it to be visible at the same time as the Herbalist's Note.

### Herbalist's Note
This UI looks like a small scrap of paper that contains the information about individual plants when interacted with.

### Crafting Interface
This UI is designed to look like an alchemy lab of sorts. Once interacted with in the game world, a screen should open up with several elements for the player to interact with:
* A spot for their opened satchel to sit in, with all the cuttings present
* 5 slots corresponding to the function of each ingredient
* An element functioning as a "button" that submits the current configuration as the treatment to be used
> * (potentially also different interfaces to alter an ingredient depending on time limit?)

This interface is how the player submits their "answer" for the second phase of each day. Once the player has put the ingredients into their slots and submitted their configuration, the player is sent into the end of day summary section.

> ### Satchel (?)
> This functions as a visualisation of the player's inventory, with five slots that are updated when the player takes cuttings.