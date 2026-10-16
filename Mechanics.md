# Core Mechanics
Gameplay occurs between three main screens - the Client Window, the Desk, and the Herb Wall. These screens correspond to different aspects of treatment. The Client Window is where each day begins and ends. Here, players greet their clients, submit their treatments, and receive their results at the end of each day. The Desk is where the player manages papers on the screen and tries to diagnose the client with a specific ailment. Finally, the Herb Wall is where the player figures out which ingredients to use for their treatments. 

### The Diagnosis Sheet
In this section, the player’s goal is to fill in a Diagnosis Sheet for their client(s). They must read through their client’s form and flip through the Grimoire to find a description that matches the client’s symptoms. They select a matching entry by clicking on it, which 'unlocks' the Diagnosis Sheet to fill in.

The Diagnosis Sheet automatically contains the basic client information and ailment selected by the player. Players need to fill in the section below this, which details the plan for treatment. The player comes up with a “recipe” for a treatment that would logically help with the client’s ailment. Hints in the ailment’s associated Grimoire entry will give players everything they need to fill it in. 

> For more information about the Diagnosis Sheet, click [[here|The-Diagnosis-Sheet]]. <img width="20" height="20" alt="37ffb81e" src="https://github.com/user-attachments/assets/04095f58-49b1-4506-8d92-9bcc5f534301" />


### Selecting Ingredients

Once the player has filled out the Diagnosis Sheet, they must figure out which herbs to prescribe to their client. Following submission, they gain access to the Herb Wall, a separate screen with drawers containing different herbs. Referring to the Diagnosis sheet's recipe, they will use the Herb Compendium to identify plants with the required property (target or effect), and the Botanical Codex to discern whether individual plants are a valid match for the client's specific needs. This section of the game is a visual puzzle that relies on the player's understanding of the Herbalist's Guide.

The Herb Compendium is 5 individual slips of paper, each slip uniquely linked to a different property in the game; each slip describes a physical trait shared by all plants that can be used for that specific purpose. Herbs are stored in drawers that can be opened and closed with a click. Likewise, the Herb Compendium can be opened and closed by clicking on its icon on the screen. When the drawers are open, hovering the mouse over a herb will bring up its associated Botanical Codex page. These entries give more detailed information about the selected herb. Players must use these descriptions to locate the herbs that make sense for the treatment, dragging and dropping them into their inventory. When they are satisfied with their combination, they can return to the client window and submit it to their client. Submitting their combination ends their time with that client, and once all clients for that day have been served, they proceed to the results screen.

> For more information about Selecting Ingredients, click [[here|Selecting-Ingredients]]. <img width="20" height="20" alt="86be4139" src="https://github.com/user-attachments/assets/270b8f14-577e-4df5-a753-63c865810082" />


***
# Interactions
Players make progress in the game by interacting with UI elements. This is made possible through a combination of the following:
* Point and Click
* Drag and Drop
* Hovering the Mouse over an element

> [!NOTE]
> Aside from the escape button, which is used to open up menus currently, the game is entirely playable using mouse only.
> Could easily switch the escape button for a UI element in the scene if preferred!

***
# UI/UX
### Client Forms
This UI is designed to look like a 'new client form' that the client has filled out. As a rule, this UI includes dedicated spaces for:
* The client's name
* Their species
* A character portrait
* Any relevant allergies/requirements they may have
* A paragraph detailing their symptoms and from the client's perspective  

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

The player compares the client's description with the information in these entries, and selects the one they believe best matches what their client is experiencing. These two UI elements are therefore present on the screen at the same time, and are crucial in determining how to fill out the Diagnosis Sheet.

> [!NOTE]
> ON ORGANISATION:  
> Currently undecided on the method of organisation for the entries (eg. alphabetical? ordered by severity? something else?)  
>  
> ON VISUAL LAYOUT:  
> From a design perspective, perhaps we have several different "layouts" for the entries? All with the same information/text boxes, etc. just ordered slightly differently to keep a bit of visual interest?


### Diagnosis Sheet
This UI is designed to look like another formal sheet of paper, collating all relevant information in an organised manner.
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

### Herb Compendium
The Herb Compendium is a collection of individual slips of paper inside a shelving cabinet to the left of the Herb Wall screen. In conjunction with the finished Diagnosis Sheet from phase one, the Herb Compendium functions as a riddle that helps the player figure out which specific plants to use in their treatment.

Each slip is a draggable object, which enlarges itself upon being taken out of the shelving cabinet. Each slip is dedicated to its own game property. These properties are the same as the ones in the Diagnosis Sheet; ingredients that create an effect, ones that determine where to focus that effect, ones that enhance a treatment, and ones that invert an effect. It describes universal features shared by all plants in each category, which allows the player to seek out plants with those features and compare them to find the ideal ingredient.

### Botanical Codex
This UI looks like a small scrap of paper that contains the information about individual plants when interacted with.
When opening a drawer on the Herb Wall and hovering over the plant inside, it updates with the information related to that specific herb, including brief flavour text describing the plant, followed by information that can tell the player about its potential efficacy in certain treatment types.

This information should enhance this section's riddle, some examples are: 
* Whether the herb affects creatures with a certain diet
* Whether the herb is safe to be consumed depending on the size of the creature

### Inventory
Unlocking at the Herb Wall, this UI keeps track of the cuttings taken by the player. It has five slots that are updated when the player drags a cutting from the herb drawer and drops it with their mouse over the inventory section. When this happens, the cutting's icon will be added to the first empty slot in the inventory, and the inventory script will update its contents to match.

For better quality, the inventory should also include the following:
* A button that allows players to remove an ingredient from their inventory
* A button that automatically navigates to the client window and submits their selection to the client -- separate from the others, or calls a popup to double check with the player first!!

### Submission Button
Once the player is happy with their chosen ingredients, they may submit their configuration by clicking on the submission button. Upon submission, their choices are compared to the requirements for treating the actual ailment suffered by the client, and saved. If they have served all customers for the day, the player is sent into the end of day summary section, where they can see their results.

### Miscellaneous UI Interactions
**Herb Drawers and Navigation Arrows**

These UI elements update visually when clicked on. An open herb drawer gives access to the child objects (herb and herb cutting), and navigation arrows are used to update either the current screen (client window, desk, herb wall) or the content on a page to simulate a page turn.

**Herbs and Herb Cuttings**

The standard herb images hold a sensor to detect when to activate the herbalist's note, and also have an altered draggable script attached to them. This version of the script enables and moves the child object rather than the gameobject the component is attached to, giving the impression that the player is taking a cutting from the herb and dragging that around instead.

**Menu/Tutorial Popups and Dialogue**

Currently, when these UI elements appear, the player must click on them in order to progress. This prevents accidentally interacting with UI before the player understands what they are supposed to do. We are in the middle of switching our tutorials from popups to dialogue, so there is a combination at present, but later versions will be primarily (if not entirely) dialogue-based, in order to ensure an experience that ties in with the game world more closely.

**Grimoire Stamp**

Alongside the Grimoire is a small red stamp. This stamp is used to mark and confirm an ailment in the Grimoire. It is not a drag and drop, but rather the player is to click once on the stamp to grab hold of it, and then once the stamp is hovering over the desired ailment, clicking the page stamps down the stamp and confirms the ailment. 

***

[Home](https://github.com/Valmihra/Apothekitty/wiki)