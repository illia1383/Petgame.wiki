# Main Page

#### **Project title: Pet simulator**

**Team 48 members:**

King Ting Lam

James Wong

Jonathan Peters

Illia Lotfalian

Celia Chan

**This is the required documentation for this project.**

# Version table

| Version | Date | Authors | Summary of changes |
|---------|------|---------|--------------------|
| 1.0 | Oct 9. 2024 | All | All has been added to wiki |

# **Introduction**

**Overview**.  This section provides an overview of the problem being solved by this software and the requirements of the system.  This should describe not only the overview from the project specification but also your specific game ideas and mechanics.

In today's digital age, children have limited exposure to real-world responsibilities. Through the nurturing of a virtual pet, we aim to teach kids the value of responsibility, empathy, and the importance of taking care of another being. We aim to add Health, Happiness, Hunger, and Exercise to help teach children what needs to be done to take proper care of their pet. On top of having a normal and hungry state, we also wish to teach children about patience, kindness and consideration by adding a sleeping, angry and dead state. 

#### **Requirements for our project include:**

* Creating models of requirements and design from such a specification.
* Using Java to implement the design and having to deal with decisions made earlier in the design process.
* Creating graphical, user-facing content and applications.
* Writing robust and efficient code.
* Write good, clean, well-documented Java code that adheres to best practices.
* Reflecting on good/bad design decisions made over the course of the project.
* Specific game ideas and mechanics ? - Discuss with team next meeting

**Objectives**.  This section outlines the general objectives of the project and your specific game. This should include both the objectives of the project and the objectives of the game.

This project aims to apply the principles of software engineering towards a real-world problem. This will be done with the use of detailed models, such as UML and Activity diagrams, for our specific designs, a proper graphical user interface, using efficient Java code while making our design decision earlier as a team. Reflections of good or bad design decisions will be made over the course of this project.

Regarding the actual game, the main focus is responsibility. Players will be responsible for taking care of their virtual pet by meeting its needs, such as feeding, exercising, and providing emotional support. This will be done using various gaming mechanics such as rewards, levels, and progression to make learning and caretaking both fun and educational. Unlike other virtual pet games, the game’s complexity evolves as the player progresses, ensuring that children are constantly learning new skills related to caretaking responsibility. Overall the game will aim to create a strong bond between the player and the virtual pet, encouraging the development of compassion and understanding.

**References.**  A list of references to other documents that might provide context or otherwise assist in the understanding of this document. Any referencing style can be used so long as it is used consistently in your documents.

* Nintendogs
* Sims 4
* QQ pets

# **Domain Analysis**

The software domain for our project is the domain of all video games and in specific other pet type games like Tamagotchi or Nintendogs. All of these games have similar target demographics of both male and female between the ages of 10-40, with a slight emphasis towards girls between the ages of 10-25. This project does fall in a subdomain, with the larger domain being all video games and the subdomain being social simulation games. Some common issues found in other games in this subdomain are an over obsession with taking care of your pet or people or whatever the core mechanic of the game may be, to the point of losing out on real life experiences. Many people, especially those of a younger demographic, may also feel a parasocial bond to their characters leading to increased stress, anxiety and even depression. A third issue is less user related and is being able to carve your own niche in the oversaturated industry. Life simulation games have been around for years and many classics such as Sims 4 are near impossible to compete with. Some possible solutions to the first two include no penalty for death and making it hard for a pet to die in the first place, giving users the ability to take time away from the game without losing their pet. The solution to the last issue is harder and requires the developers to come up with a feature that gives them a distinct edge over the more well established games. With a better understanding of the domain of our game we can look at other established games in the industry to take inspiration from and can find features missing from these games that could give us a competitive edge allowing for the creation of a more complete and satisfying game. 

# **Functional Requirements(King Lam)**

## **Functionality**

#### **GUI (Graphical User Interface)**

At least 5 screens in the applications, the mandatory which:

1. Main menu
   * Must contain the following
     * Start new game
     * Load saved game
     * Tutorial
     * Parental control
     * Exit
   * Must have also
     * Some graphics
     * Dev names
     * Team number#
     * Term(“Fall 2024”)
     * CS2212 Western (Made from this course)
2. Gameplay
   * The pets must be displayed by images
   * At least 3 choices for pets 
     * Pet must be displayed and basic info must be shown to player
   * Each pet must have a different attribute(One gets hungry faster(foodie), one maybe die more easily?)
   * Inventory (IMPORTANT, has requirements later)
   * Commands (IMPORTANT, has requirements)
     * Bed — Go to sleep until sleep is maxed
     * Feed — Increase fullness, food is based on inventory. Some are better than others for specific types of pets. They have their own properties
     * Gifts – Increase happiness, uses stuff from inventory. Some gifts are better depending on the pet type.
     * Take to vet — increase pet health, has cooldown
     * Play — Increase happiness, has cooldown
     * Exercise — sleepiness and hunger values but increases their health points
   * Stats displayed by numeral or bars, must let players know
     * Health — does not deprive by time
     * Sleep — deprive as time goes by
     * Fullness(Hunger) — deprive as time goes by
     * Happiness — deprive as time goes by
   * When stats are below 25%, warning must show to indicate the stats are too low
   * When stats are at 0:
     * Health — pet dies, game over. sprite of the pet should change to one that indicates it is dead. U can load or start new file.
     * Sleep — decrease health by a set amount, pet sleeps and no longer can be interacted with until it wakes up at max value. In sleep state, corresponding sprite must be used
     * Fullness — Happiness will decrease faster, health point will gradually decrease until fullness is no longer 0 or the pet dies. 
     * Happiness — Enter angry state, Pet will refuse any commands/instruction except for ones that increase happiness. When Happiness is above ½ of max, it will exit the state and become normal. Angry state should be represented by sprite.
   * States
     * **Dead State:** No commands.
     * **Sleeping State**: No commands.
     * **Angry State**: Give Gift and Play
     * **Hungry State:** All commands
     * **Normal State**: All commands.
     * Precedence in above order, so dead is above sleeping in precedence and should be presented first when both states exist at the same time.
   * Player Inventory
     * Should have at least 2 qualities
       * Food items
       * Gift items
     * Must have at least 3 in each category
     * Inventory must display the items, how much the player has of said items, and must decrease item amount as player uses items
     * How the players obtain these items are up to us
   * Score
     * Some actions increase score and some decreases
     * Score should start at 0 in a new game
     * Score must be displayed on screen
   * Pet Sprite
     * Sprite should be based on current state(dead, angry, sleeping, etc.)
     * Sprite should flip or do something periodically when you are AFK
   * Shortcuts/Commands
     * Like ‘esc’ for main menu or ‘f’ to feed food
     * Must have these commands and shortcuts to ease the gameplay
     * Must exist indication that command is successful (music, movement, etc.)
3. Instructions
   * Must show how this game works, style is of our choosing, just need to be functional and readable for the average Joe
   * Must have at least one screen
4. Load/New Game
   * Create/save game file
     * Must have vital statistics of the pet
       * Inventory, pet type, pet name, pet stats, etc
   * Load game file
     * Load the saved file
   * Clear confirmation must be shown every time the game file is saved
   * Save/Load system must be designed in such as way that a player can have multiple pets that they can switch between by saving and then loading a new pet.
   * At least 3 slots for saving

#### **Parental screen control**

* The game should provide a separate area accessible via the main menu (requirement 3.1.2 Main Menu) that provides controls and statistics for the parent of the player. This screen should be password protected to prevent the player from accessing it. Can have a hardcoded password or pin; user accounts are **not** required.
* Parental Limitations
  * The parent should be able to set certain times of the day the player is allowed to play the game as well as enable or disable this feature. If the feature is enabled and the time is not in the allowed range, the player should get a message about not currently being allowed to play the game when they attempt to load a game or start a new game.
  * The time setting and if this feature is enabled or disabled should be saved and persist when the application is restarted.
* Parental Statistics
  * The game should keep track of the players total play time as well as their average play time per gaming session and display this in the parental controls screen. These statistics should be saved and persist if the application is closed and reloaded. Any time the application is running should count towards the total play time.
  * A session is considered the time between the application is started and exited. You can assume the game is always safely exited (e.g. by clicking the exit button in the main menu) and not terminated in a way that would not allow you to save this data.
  * The parent should have the option of resetting the total and average play times back to zero.
* Revive pet
  * Parent should be able to select a save file or save slot (depending on how you implemented requirement 3.1.5) and revive the pet back to a normal state and with maximum values for each statistic.
* Housekeeping & Error Handling
  * Basic housekeeping things must exist
  * the user must be able to exit your application cleanly and data must be saved correctly on exit such that it is available the next time the application is started
  * If the user is allowed to minimize or maximize the window, UI elements should scale correctly, but it’s okay to just force the user to not maximize the window and stuff
  * Any errors that could be raised by your application should be handled and clear messages in simple English should be shown to the user
  * There must always be a way to navigate between the screens of the application. The user should never get stuck on a screen with no way back to the main menu.
  * We can add our own
* Mouse based interaction
  * Recommended JavaSwing or JavaFX (I personally like JavaFX better)
  * Must have mouse-based interactions
* One extra functional requirement
  * We choose anything for ourselves, some suggestions
    * Add a minigame when issuing a certain command (e.g. have a minigame when you play with the pet).
    * Add sound to the game including background music and sound effects.
    * Add more states, vital statistics, and commands for the pet that have their own rules and\
      effects.
    * Make the animations more advance and have the pet wander around the screen and\
      interact with objects.
    * Have additional unlockable pets to pick from. Unlockable pets should have new\
      properties and set goals that need to be accomplished to be unlocked.
    * Add more items, currency, and an item store.
    * Add additional parental controls and statistics such as an overall play time limit, a play\
      time per day limit, more advanced controls for when the player can play (e.g. only one week ends).
    * Add different rooms the pet can be in with different properties (e.g. pet gains sleep faster when sleeping in the bedroom) and objects to interact with.

## **Scenario Model**

### Actors

<table>
<tr>
<td>Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Description</td>
<td>Players will be the ones interacting with the game, they will typically be children or young players. They will be able to engage in various activities such as pet selection, managing its needs and monitoring its vitals to care for their pet. Players will also be able to access tutorials, manage their inventory and save or load their game progress.</td>
</tr>
<tr>
<td>Aliases</td>
<td>Children, Users</td>
</tr>
<tr>
<td>Inherits</td>
<td>None</td>
</tr>
<tr>
<td>Actor Type</td>
<td>Person</td>
</tr>
<tr>
<td>Status</td>
<td>Active</td>
</tr>
</table>

<table>
<tr>
<td>Actor</td>
<td>Parent</td>
</tr>
<tr>
<td>Description</td>
<td>Parents will oversee the gameplay experience of their children in the virtual pet game. They will be able to use parental controls to manage the virtual pet game’s features. This will include the length of gametime and the statistics of their child’s game sessions. They will also be able to revive the pet when it dies.</td>
</tr>
<tr>
<td>Aliases</td>
<td>Caretakers, Adult Supervisor</td>
</tr>
<tr>
<td>Inherits</td>
<td>Player</td>
</tr>
<tr>
<td>Actor Type</td>
<td>Person</td>
</tr>
<tr>
<td>Status</td>
<td>Active</td>
</tr>
</table>

### Use Cases

<table>
<tr>
<td>

**Use case**
</td>
<td>Start a new game </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To start a new game </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>Not timed out(works with parental controls) </td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The player decides to start a new game </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1.Player is on the mainscreen 

2.Player starts a new game 

3\. chooses tutorial 

4.Player picks a pet

5.game starts
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>Chooses tutorial or not </td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>No time left to play(Parental Controls)</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Highest</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Not often</td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>How many new saves can a player have</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Load Game</td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To load the previous save </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Not timed out(works with parental controls)

Have a previous save to load 
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The player decides to load a save</td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1.Player is on the mainscreen 

2.Player loads a save

3.Game resumes
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>

No time left to play(Parental Controls)

No previous saves
</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Highest</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Multiple times a day</td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>How many new saves can a player have</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Open tutorial</td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To teach the player the game </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Not timed out(works with parental controls)

Choose to play tutorial 
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The player decides to open tutorial </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1.Player is on the mainscreen 

2.Player opens tutorial 
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>No time left to play(Parental Controls)</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Rare </td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>How long, and how many things to display in the tutorial </td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Interact with pet </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>Interact with pet </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Not timed out(works with parental controls) 

Not dead(Applies to all). While one task is being done no other tasks can be done at the same time

1. Bed — Sleep must not be maxed
2. Feed — Food in inventory, food not maxed
3. Gifts – Have in inventory
4. Take to vet — Not on cool down
5. Play — Not on cool down
6. Exercise — sleepiness and hunger values but increases their health points
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The player decides to interact with pet </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1\. player is an active game 

2\. The player chooses to interact with the pet 

3\. If all preconditions are met and there are no exceptions the command goes through 
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>

No time left to play(Parental Controls)

**Dead State**: No commands.

**Sleeping State**: No commands.

**Angry State:** Give Gift and Play

**Hungry State**: All commands

**Normal State**: All commands.
</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Highest</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Most used </td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>

Will new commands/features be added?

How will the new commands work with previous 
</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Access Inventory </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To open and interact with inventory items </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Not timed out(works with parental controls)

In an active game 
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The player decides to open an inventory </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>1.Player opens inventory </td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>

No time left to play(Parental Controls)

Not in an active game 
</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Highest</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Several times a day</td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>How to get new items, limit of the inventory</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Set time settings </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>parent</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>Configure time settings</td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>Must enter a valid password </td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The parent decides to configure time settings</td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1\. The parent is on parental controls 

2.Enters password 

3\. Sets time settings 
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>Incorrect password </td>
</tr>
<tr>
<td>

**priority**
</td>
<td>low</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Not often </td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>The specific time constraints</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>View player statistics </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>parent</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To view the player's statistics </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>There must be a player with statistics </td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The parent decides to view player statistics </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1\. The parent is on parental controls 

2\. Enters password 

3\. Views player's statistics 
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>Incorrect password </td>
</tr>
<tr>
<td>

**priority**
</td>
<td>low</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Not often </td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>What statistics to display </td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Revive pets </td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>parent</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To revive dead pets </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Must enter a valid password 

There must be a pet to revive 
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The parent decides to Revive a player's pet </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1\. The parent is on parental controls 

2\. Enters password 

3\. Selects which pet to revive(if there are several)

4\. Reives the chosen pet 
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>Incorrect password </td>
</tr>
<tr>
<td>

**priority**
</td>
<td>low</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Not often </td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>The specific time constraints</td>
</tr>
</table>

<table>
<tr>
<td>

**Use case**
</td>
<td>Visit Shop</td>
</tr>
<tr>
<td>

**Primary actor**
</td>
<td>Player</td>
</tr>
<tr>
<td>

**Secondary actor** 
</td>
<td>None</td>
</tr>
<tr>
<td>

**Goal in context** 
</td>
<td>To buy items </td>
</tr>
<tr>
<td>

**Preconditions** 
</td>
<td>

Must enter a valid password 

User must be in an active game 
</td>
</tr>
<tr>
<td>

**trigger**
</td>
<td>The user decides to visit the shop </td>
</tr>
<tr>
<td>

**scenario**
</td>
<td>

1\. The player is in game

2\. The user clicks on the shop 

3\. Once in the shop the user can optionally buy items if they have enough points
</td>
</tr>
<tr>
<td>

**alternatives**
</td>
<td>No alternatives</td>
</tr>
<tr>
<td>

**exceptions**
</td>
<td>Not in game</td>
</tr>
<tr>
<td>

**priority**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Frequency of use**
</td>
<td>Semi-frequently</td>
</tr>
<tr>
<td>

**Open issues**
</td>
<td>

How you get points

How much the points are worth
</td>
</tr>
</table>

### Activity Diagrams

### Use Case Diagram (King Ting Lam)

![Use Case Diagram-1.jpg](uploads/bdfaced169aba3036f6dc3c69a9fa6d0/Use_Case_Diagram-1.jpg)

# **Non-Functional Requirements**

 1. The game must work with **Java 23** or newer.
 2. Needs to use an **object-oriented approach** and **design patterns**. The team will need to explain which design patterns are used and why.
 3. There **cannot be offensive content** in the game and must be directed at players of **age 7 and up.**
 4. A **GUI is necessary** and it must be **user-friendly**. The implementation itself must be intuitive and easy to navigate. This means a cohesive design with clear labs and consistency throughout. The **effectiveness of the GUI will be graded.**
 5. The application has to store all the data locally. **File format is up to the team** (Some examples are JSON, XML, CSV, TSV). A database can only be used if the data is stored locally and no internet connection is needed. However, it is strongly discouraged.
 6. The game must use **freely available third party libraries** which are easy to install, as the TA needs to be able to run it to test it. The team will be responsible for providing instructions on how to compile and run the application, including which libraries to download.
 7. All the code and files for the project must be **stored on the GitLab repository**. The team has to actively use the repository. Therefore, the team must be putting in files and updating as they progress in the project.
 8. All the diagrams and design work for the project must be **developed and put on the Wiki on the GitLab.**
 9. Any issues or tasks related to the project must be **tracked using GitLab** and it must be updated throughout the project.
10. The code must be **commented with Javadoc.** Every function/method should have a comment and every file should have a comment at the top explaining its function, author and other necessary information. Code that is generated using a tool does not need a comment, but should have a comment citing the tool used to generate it. Any code that is not created by the team needs to be cited.
11. Most of your code should be **unit tested with JUnit5 tests.** JUnit5 is a testing framework for Java and the JVM. Code that can only be tested with GUI actions and events do not need to be unit tested.
12. The team should be **consistent** in applying the **same coding conventions and styles.** This refers to naming things, indentations, and other stylistic choices.
13. The game must be **executable on Windows 11 with a standard Java installation**. Each member of the team must be able to compile and run it with no complications. All members also must use the same IDE and tools as agreed in the team contract.
14. The application must be **self-contained** and cannot create, modify or delete files that do not belong to it.
15. The application must have a **visible response to every user action**. User actions that cannot work for some reason must have a useful, professional error message following it.
16. The game file size as a whole must be **under 500 megabytes**.
17. The game should not use unnecessary computing resources and **should run efficiently.** So there should not be any lags/freezes while the user is playing the game.
18. The app must **take accessibility into account** when designing the user interface. This refers to being able to use both a mouse and keyboard and making sure the UI elements have a logical tab order. The colour for the UI should also consider colour blind players.
19. The code should be **maintainable, reusable and structured** for easy updates.
20. All content in the game must be **written in understandable English**. Unclear, not easily decipherable work will be given a zero grade. Grammar and spelling will not be graded directly.
21. The application must be **designed with software engineering principles in mind**.

# **Summary**

**Technical Jargons:**

**Functional requirements**: Requirements that must exist in the game, the main objectives of the project

**Non-functional requirements:** Requirements that are important to note about, but not necessarily the object

**JavaFX**: A software in Java that is primarily used for mouse-based interacts in software

In summary, we are trying to create a virtual pet game. The main objective of the game is to keep your pet alive as long as you can while trying to accumulate as much score possible. In the game, players can interact with their pets to earn points that they can use to buy items in the store. These items are separated into food items and utility items that all vary in price and effect. Pets all have different attributes that differentiate them from each other, for instance, some may react to pets better than other pets, thus giving the player more points if they give them a pet. In order to allow mouse-based interaction, we will be using JavaFX. For more details in functional and non-functional requirements, please see the table of content and redirect yourself into the corresponding sections:

[[_TOC_]]