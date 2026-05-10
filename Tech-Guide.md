# Coding Standard
To ensure that the code is readable and doesn't make anyone want to jump off a bridge, make sure that anything you push to the main project is aligned with the coding standard. 

### Letter Casing
This game uses PascalCase and camelCase, and utilises leading underscores in specific circumstances detailed below.

**camelCase** - The first word is written in lowercase, but following words are set apart by capitalising their first letters.
* Used for variables.

**PascalCase** - The first letter of each new word is capitalised.
* Used for class names and function names.

**Exceptions:**
* The public instance of a singleton script uses PascalCase
* The private instance of a singleton script uses camelCase with a leading underscore
* Variables declared in a nested class that share a name with their parent should use a leading underscore
> For clarity, a leading underscore looks like this: _exampleName

### Naming Conventions
When naming a variable or a function, use names that accurately reflect its purpose.
> A string that holds the client's name should be something like private string clientName;
> If you make it _private string kfjdshfdsk;_ I will shoot you with lasers.

**Exceptions:**
You can use a single letter instead of a full name when using loops. 

### Final Notes
Before each new function, add a comment that clearly describes its purpose.

To keep the code smooth and reusable, wherever possible, break it up into smaller scripts that only perform a single task/have a single responsibility.

Please see below for a good example of letter casing and naming.
<img width="552" height="607" alt="Coding Standard Example" src="https://github.com/user-attachments/assets/02154726-cbc2-4ff1-af1d-4fb792c559cb" />

***
# Issue Tracking
When encountering an issue with the code, take note of it and explain the steps you took before it occurred. Where possible, also take note of the specific code that seems to be causing the issue. If the console spits out an error relating to a specific line of code or script, include that.
When reporting the issue in the #tech-general channel on Discord, be sure to include this information. 

If anyone else hops on to this in the future, we will also use GitHub's issue tracking hub to report this information.

***
# File Formatting
* All cs scripts must use **PascalCase**.
* File names accurately describe what the asset will be used for (eg, MenuManager, DialogueRunner, ResultsCalculator, etc.).
* In the Unity project, code should be sorted into folders according to its purpose in the game.
* All art assets use **snake_case**.
* Art assets are sorted into folders according to their place in the game.
* File names accurately describe what the art asset will be used for (eg, barry_buff_cured, herb_wall_drawer_open_01, etc.).

*** 
[Home](https://github.com/Valmihra/Apothekitty/wiki)
