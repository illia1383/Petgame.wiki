# Testing Documentation

<table>
<tr>
<td>

 **Version**
</td>
<td>

 **Date**
</td>
<td>

 **Author(s)**
</td>
<td>

 **Summary of Changes**
</td>
</tr>
<tr>
<td> 1.0</td>
<td> 12/2/2024</td>
<td> Celia Chan</td>
<td> Creating the Document</td>
</tr>
<tr>
<td>2.0</td>
<td>12/3/2024</td>
<td>Celia Chan</td>
<td>Adding tests cases, headers and the summary</td>
</tr>
</table>

[[_TOC_]]

## Introduction

### Overview

This project focuses on developing a virtual pet game. The game allows for users to care for a digital pet by performing various actions such as playing, feeding, exercising, sleeping, visiting the vet and gifting. Users can choose between three types of pets: a bear, a cat, or a dog, each with different attributes. The primary goal of the game is to maintain the pet's well-being. In addition, the game includes parental controls to manage playtime, enforce time limits and track play time. In case of the pet's dead, parental controls can also revive the pet.

### Objectives:

This project aims to apply the principles of software engineering towards a real-world problem. This will be done with the use of detailed models, such as UML and Activity diagrams, for our specific designs, a proper graphical user interface, using efficient Java code while making our design decision earlier as a team. Reflections of good or bad design decisions will be made over the course of this project.

Regarding the actual game, the main focus is responsibility. Players will be responsible for taking care of their virtual pet by meeting its needs, such as feeding, exercising, and providing emotional support. This will be done using various gaming mechanics such as rewards, levels, and progression to make learning and caretaking both fun and educational. Unlike other virtual pet games, the game’s complexity evolves as the player progresses, ensuring that children are constantly learning new skills related to caretaking responsibility. Overall the game will aim to create a strong bond between the player and the virtual pet, encouraging the development of compassion and understanding.

### References:

* Nintendogs
* Sims 4
* QQ pets
* Tamagochi

## Test Plan

#### Unit Tests

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_Pet Class Functional Test_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_This test will test the functionality of all the pet class methods._
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_Using JUnit, each method was tested to make sure they output and do what they were supposed to do._

_This was done by first creating an initial pet and giving it values. Then the getters for each value was tested along with the updateStats method to see if the attribute numbers had changed. In addition, the limits of each attribute was tested to check if the number could not exceed 0 and 100._

_The boolean checks for the pet were tested using given attribute numbers and assertFalse to check if the boolean gave correct output._

_Finally inventory was tested using the Items class to check if the pet held the correct amount of items and could remove them properly._

_Birthday was also tested to make sure it was not null._
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Must have Item and Pet classes to test this successfully. In addition, JUnit Jupiter was used to test the class_
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_Every assertEquals should equal, every assertFalse should be False, every assertTrue should be True and every assertNotNull should be not null._
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_Unit Test._
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisifies the Pet requirements of being able to have attribute values that can be manipulated._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_November 30, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_Everything satisified the asserts for JUnit._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No remarks, just note if the values of the pet get changed into different numbers, the test will not run correctly because the assertEquals's expected value is based on those specific numbers._
</td>
</tr>
</table>

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_Individual Animals Class Functional Test_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_These tests will be testing the dog, cat and bear individually. Just putting it in the same test case because the tests are identical except for the attribute value number of each pet_
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_Using JUnit and Javaswing, the intialization of each animal and the rendering of each animal was tested. Due to the attributes being default values on each animal, that was not set. However to test for rendering the animal's emotional states, the values were updated for each animal and the path was checked to see if the right sprite path is used._
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Must have Pet and each individual animal classes; Dog, Cat and Bear to test these successfully._
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_Every assertEquals should equal and every assertTrue should be True._
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_Unit Test. (DogTest, BearTest and CatTest)_
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisifies the Pet requirements of being able to have a sprite for the animal as well as different sprites when health, happiness, hunger and sleep goes down. It also satisifies the requirement to have different pet attribute values and names for each pet._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_November 30, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_Everything satisified the asserts for JUnit._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No remarks, just note if the values of the animals get changed into different numbers, the test will not run correctly because the assertEquals's expected value is based on those specific numbers._
</td>
</tr>
</table>

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**Item Functional Test**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_This test validates the functionality of the Items class methods and attributes._
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_Instantiate multiple Items objects with varying attributes. Validate getters (getName, getPrice, getQuantity, getFoodBoost, getHappyBoost) using assertions. Use the use method on a Pet object with different hunger and happiness states, verifying stat updates. Validate behavior of use method when food boost or happiness boost is applied, and when not applicable. Retrieve an Items object using getItemByName and validate it matches the correct instance. Test retrieval with both valid and invalid names. Confirm that the static list allItems contains all created Items objects._
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Pet class must be available with updateStats, isHungry, and isHappy methods implemented._
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_All getters return the correct values. use method updates Pet stats correctly based on the boosts provided and handles cases where boosts are not applicable gracefully. getItemByName returns the correct Items object for valid names and null for invalid names. The allItems list contains all created Items objects._
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Unit Test</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_Satisfies the Items class functionality requirements for creating, retrieving, and using items._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>December 1, 2024</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>All getters returned the expected values. use method updated Pet stats correctly and handled invalid cases appropriately. getItemByName successfully retrieved items or returned null when applicable. allItems contained all created Items objects.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_Note: Ensure that the Pet class stats match the values expected during testing._
</td>
</tr>
</table>

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**Shop Functional Test**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_This test validates the functionality of the Shop class, including its rendering, item purchase, and updates._
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>Use @BeforeEach to initialize a Pet object with attributes such as money, stats, and an inventory and initialize an Items object with attributes such as name, price, and boosts. Check if the Pet has enough money to buy the item, educt the item's price from the Pet's money, and add the item to the Pet's inventory. Validate that the Pet's money is correctly deducted after the purchase, then check the inventory reflects the correct quantity of the purchased item.</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Pet class with methods: getMoney, setMoney, addItem, and getInventory. Items class with methods: getPrice, getName._
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>The Pet's money is reduced by the item's price after the purchase. The item is added to the Pet's inventory. The inventory shows the correct quantity of the purchased item.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Unit Test</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_Ensures the Shop class can handle item purchases and update the Pet attributes and inventory correctly._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>December 1, 2024</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>The pet's money was correctly reduced from 50 to 40 after the purchase. The item "Food" was successfully added to the inventory. The inventory reflected the correct quantity of the purchased item.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Ensure inventory handling supports additional item purchases without overwriting existing quantities.</td>
</tr>
</table>

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_MainGame Class Functional Test_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_This test validates the functionality of the Pet class, ensuring accurate rendering of pet attributes, proper updates to hunger and happiness levels based on actions, and the correct application of care actions such as feeding or playing. It verifies that the class behaves as intended under various scenarios, maintaining logical consistency and reflecting changes accurately in the simulation._
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>Using JUnit and JavaSwing, the initialization of each pet and the rendering of their attributes were tested. Since the attributes such as hunger and happiness default to predetermined values, they were not initially set. However, to test the rendering of the pet's emotional states, these values were updated dynamically, and the corresponding sprite paths were verified to ensure the correct visual representation of each state was displayed accurately.</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Must have the Shop class and the associated item classes (e.g., Toy, Food, Accessory) to test the functionality of rendering, item purchase, and inventory updates successfully.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_All assertions using assertEquals should match the expected values, and all assertions using assertTrue should evaluate to true. The Shop class should render correctly, items should be purchasable, and inventory should update as expected after each transaction._
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_Unit Test_
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisfies the Pet requirements by ensuring that each animal has a sprite representation and displays different sprites based on changes to health, happiness, hunger, and sleep levels. Additionally, it meets the requirement of having unique pet attributes (such as names and values) for each individual pet. Each pet's sprite should update appropriately according to the pet's emotional or physical state, reflecting the changes in their attributes over time._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_December 4, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_All test cases successfully passed, with all assertions (assertEquals and assertTrue) validating as expected. The functionality for updating and rendering the pet attributes, including health, happiness, hunger, and sleep, was correctly implemented, and the appropriate sprites were displayed for each state. No errors or failures occurred during testing, confirming that the implementation meets the specified requirements._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No additional remarks. However, please note that if the values of the animals' attributes are changed to different numbers, the test may fail. This is because the assertEquals expected values are based on specific numbers set during the tests. Any modification to these values will require corresponding updates to the expected results in the test cases._
</td>
</tr>
</table>

Title: https://docs.google.com/document/d/1Va5j9gf3AFAOMq8tEWHIj0mS1ttVdn4SKbMDlgtSyxg/edit?usp=sharing

Choose Pet: https://docs.google.com/document/d/1PVoVihCh3DIkfs4c8Zkvhj12_5iZtXMjmRE0YyXq6UQ/edit?usp=sharing

Load Saves: https://docs.google.com/document/d/1BbHNFo-iFem8tKo27jzRvgC9e9lH5i3NwFXnbMME_Lc/edit?usp=sharing

Save Game: https://docs.google.com/document/d/1SwtKr44VJM1caqVeNH81C4X2TXH9gl2-tEsMHN8QB-Y/edit?usp=sharing

StateManager: https://docs.google.com/document/d/1Z57KjMqP_HM6_adbutNMRindOwLGTCCYLT14BhEGh5k/edit?usp=sharing

Tutorial and Parental: https://docs.google.com/document/d/18inLKm4g6regJTGvv5zhMGz-DzaO6dgFGq6fBKNtnnA/edit?usp=sharing

#### Integration Testing

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_Shop-Pet Interaction_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_These tests check to see if the items from the shop have successfully been added to the inventory of the pet_
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_Using JUnit, first the pet and item gets initialized with their attribute values. Then the item gets added to the inventory using addItem and, assertsEqual checks if the item is in the inventory. Then incremention of the item is checked. Next the removeItem method gets tested. assertsTrue makes sure that the function returns the correct and assertsEqual makes sure that the item is successfully removed._
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Must have Pet and Item classes for the test to work._
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_Every assertEquals should equal and every assertTrue should be True._
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_Integration Testing_
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisifies the Pet and Shop requirements of being able to buy an item from the shop and successfully keeping the item within the pet's inventory._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Using JUnit._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_November 30, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_Everything satisified the asserts for JUnit._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No remarks._
</td>
</tr>
</table>

https://docs.google.com/document/d/1FsWW7-JKKqb73nmnlbFcbqhqI4w9CPTjmVL8iisCUHI/edit?usp=sharing

#### Validation Testing

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_Pet attributes Management_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

_Checks to see if the pet attributes; Hunger, Health, Happiness and Sleep stay within the defined range of 0 to 100 and get manipulated successfully by the activities_
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_To test this:_

1. Feed the pet when the hunger attribute is at 0
2. Feed the pet when the hunger attribute is at 100
3. Perform the other activites to modify the pet
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Must have all the code for this to work_
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_The hunger remains within the 0 to 100 range and the activities of the pet; feed, sleep, play, go to vet, gift and exercise successfully increment/decrement the pet attributes_
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_Validation Testing_
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisifies the requirement of being able to interact with the pet with feed, sleep, play, go to the vet, gift and exercise activites._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Manually tested._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_December 1, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_The tests executed successfully with the outputs matching expected results._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No remarks._
</td>
</tr>
</table>

#### System Testing

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**_Full Game Functionality Test_**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>This tests verifies that the game functions work together as a whole and integrates all the components and system elements from the main game pet interactions to parental controls and the state changes like tutorial to the main screen.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

_To test this:_

 1. Launch the game from the method in StateManager
 2. Click start game
 3. Choose a pet from Car, Bear or Dog
 4. Click through the tutorial
 5. Use the buttons below and the keyboard buttons for the activities to interact with the pet
 6. Monitor the pet's attributes and check if they update correctly after each activity
 7. Then make sure the sprites change once the attributes reach a certain point. Around 40 or less, depending on the attribute.
 8. If user wants to exit press the save/load button
 9. If the pet dies the save/load button should automatically appear
10. Check if the load button doesn't work if the pet is dead
11. Go to the parental controls and test the password, if the password is wrong, it should not go in. Only when the password is right the controls can be accessed.
12. Click revive pet to revive the dead pet
13. Click the user statistics to check play time
14. Set a playtime limit
15. Try playing a game during that time
16. Load the pet to see if the pet is alive
17. Exit the game to check if the game closes smoothly
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

_Must have all the code for this to work_
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

_The pet attributes must update accurately after each action, Inventory contains what the user bought and are used properly, parental controls restrict gameplay, track time and revive pet as expected, the game exits smoothly_
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

_System Testing_
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>

_This satisifies the requirement of being able to interact with the pet with feed, sleep, play, go to the vet, gift and exercise activites. It also ensures parental controls work as needed and there are no major bugs or errors within the code._
</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

_Manually tested._
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>

_December 1, 2024_
</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>

_Passed._
</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

_The tests executed successfully with the outputs matching expected results._
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

_No remarks._
</td>
</tr>
</table>

## Summary

This Testing Documentation contains all of the tests used to validate the software. Each section outlines the specific test cases and expected outcomes of the tests to ensure the software meets al functional and non-functional requirements.