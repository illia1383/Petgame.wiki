# Design Documentation

The purpose of this documentation is to document the _functional and non-functional requirements_ for the pet game and to clearly illustrate it through UML diagrams and user interface mockups in order to create a better understanding of how this program will function as well as the modules that will be involved in it.

**Please note that all technical jargon will all be marked and explained in the table of terms section at the table of contents:**

[[_TOC_]]

## **Versions**

| Version | Date | Authors | Summary of Change |
|---------|------|---------|-------------------|
| 1.0 | Oct 23rd, 2024 | Celia Chan | Created the format for the documentation |
| 1.1 | Nov 2th, 2024 | Kevin Lam | Inserted rough draft of the documentation |
| 1.2 | Nov 4th, 2024 | Kevin Lam | Added some details |
| 1.3 | Nov 5th, 2024 | Kevin Lam | Added more details |
| 1.4 | Nov 6th, 2024 | Kevin Lam | Added final draft 1.0 |
| 1.5 | Nov 8th, 2024 | Team 48 | Inserted diagram/mockup |

## **Introduction**

It is important, whenever one wishes to create any program, to recognize the goals that must be achieved upon the completion of the software, the requirements/goals of our pet game are elaborated in detail on our [requirements documentation](Requirements%20Documentation) page. This design documentation will take the planning a step further and will provide some insights into how the program will work in certain scenarios, the necessary components of the software that will enable the program to function, and how they will interact with each other when facing different scenarios.

## **Class Diagrams**

UML_Diagrams-2.pdf

[UML_Diagrams.pdf](uploads/39d5573dd630d72785e2f3d7bd376f01/UML_Diagrams.pdf)

## **User Interface Mockup**

[Wireframe.pdf](uploads/ee31df05a0c7dde0cd700064d14836c2/Wireframe.pdf)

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

As stated in file formats, one of the external tools/libraries that we are surely going to use is JavaFX, another one will likely be the java.time library for the sake of its time-related functions. We will organize and post all our work using GitLab and any meetings or communications will mostly be conducted using Discord. We did not specify any IDE that everyone will use at this moment, henceforth we will all be using the IDE of our preference to create code for our project. We will be testing all our program components using JUnit, and JavaDoc will be used to document each part of our program.

## **Patterns**

This program will be created using **object-oriented architecture**, meaning that codes will be separated into different entities and they will communicate with each other only when needed. One pattern we are considering using is something called the prototype design, we will implement this in our state class to allow players to change to different menus (main menu, parental control menu, etc), and also use this design for our pets; one pet class, and the different varieties of pets will be a subclass of this class.

## **_Optional:_ Additional Diagrams**

## **Summary**

In summary, this documentation talks about the various strategies that our team plans to construct this software. We hope to create the program using object-oriented architecture and use design patterns developed from existing programs to help us create a strong and flexible game that can be easily maintained and updated. The user Interface mockup provides a rough draft of what our game will look like when it is finished, and our class diagrams provide a deeper insight into how our _architectural components_ will interact with each other when the program is complete. Please note that this is a rough draft of what we **plan** to construct our program, but the actual product may be subject to changes or elements different from what we have originally planned, this design documentation will be changed as we progress further into the project and recognize different libraries or strategies that might be more suitable.

## **Table of terms**

| Terms | Definitions |
|-------|-------------|
| Functional Requirements | Requirements that are necessary as a component of a program, or instance, a functional requirement for this game will be that there's a load game button to continue a saved game |
| Non-functional requirements | Requirements that are secondary to consider in a computer program, for instance, saving space on a computer will be a non-functional requirement as this is typically not the focus until later in the development or simply not considered at all (refer to Genshin Impact for its massive memory requirements) |
| Object-oriented architecture | Architecture in programming is the guideline in which programmers will when constructing a program, in the instance of Object-oriented architecture, this is the type of architecture most will associate with Java. Details are already addressed in the section this is mentioned. |
| JavaScript | A built-in document generator in Java, allows a quick and easy way to create documents of the different codes one will make in Java. |
| JUnit | A testing framework specifically for Java, used specifically to test code |

