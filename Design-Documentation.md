# Design Documentation

The purpose of this documentation is to document the _functional and non-functional requirements_ for the pet game and to clearly illustrate it through UML diagrams and user interface mockups in order to create a better understanding of how this program will function as well as the modules that will be involved in it.

**Please note that all technical jargon will all be marked and explained in the table of terms section at the table of contents:**

[[_TOC_]]

## **Versions**

| Version | Date | Authors | Summary of Change |
|---------|------|---------|-------------------|
| 1.0 | Oct 23rd, 2023 | Cecilia Chan | Created the format for the documentation |
| 1.1 | Nov 2th, 2023 | Kevin Lam | Inserted rough draft of the documentation |
| 1.2 | Nov 4th, 2023 | Kevin Lam | Added some details |
| 1.3 | Nov 5th, 2023 | Kevin Lam | Added more details |

## **Introduction**

It is important, whenever one wishes to create any program, to recognize the goals that must be achieved upon the completion of the software, the requirements/goals of our pet game are elaborated in detail on our [requirements documentation](Requirements%20Documentation) page. This design documentation will take the planning a step further and will provide some insights into how the program will work in certain scenarios, the necessary components of the software that will enable the program to function, and how they will interact with each other when facing different scenarios.

## **Class Diagrams**

## **User Interface Mockup**

## **File Formats**

This game will be made in Java, and _JavaScript_ will be used to create documentation of each class. To allow mouse-based interactions, we will use JavaFX as an extension. In addition to this, we must choose a format to encapsulate all the data that needs to be saved in our game, and among the options to use CSV, TSV, JSON or XML files, we ultimately choose to use _CSV_ for its easy formatting that happens to fit the base requirements of this game; we will be saving:

* Pet information whenever a new game file is created or updated via a player playing the game
  * Pet statistics (including name)
  * Coins
  * Inventory
* Information necessary for parental control
  * Time played
  * Time restrictions

 All tests for our programs will also be conducted using JUnit.

## **Development Environment**

As stated in file formats, one of the external tools/libraries that we are surely going to use is JavaFX, another one will likely be the java.time library for the sake of it's time related functions. We will organize and post all our work using gitlab and any meetings or communications will mostly be conducted using discord. We did not specify any IDE that everyone will use at this moment, henceforth we will all be using the IDE of our preference to create code for our project.

## **Patterns**

This program will be created using **object-oriented architecture**, meaning that codes will be separated into different entities and they will communicate with each other only when needed. One pattern we are considering using is something called the prototype design, we will implement this in our state class  to allow players to change to different menus (main menu, parental control menu, etc), and also use this design for our pets; one pet class, and the different varieties of pets will be a subclass of this class. 

## **_Optional:_ Additional Diagrams**

## **Summary**

## **Table of terms**