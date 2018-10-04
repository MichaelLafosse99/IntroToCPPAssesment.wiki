# Battle Arena Documentation

Michael Lafosse

s188037

Intro To Cpp

## I.1 Requirements Documentation

1. Description of Problem

- **Name:** Battle Arena
- **Problem Statement:** Make a game or simulation that consists of two teams fighting each other. The teams represent two separate stacks that have the same material in each of them.
- **Problem Specification:** There are to be turns, where the teams fight each other every turn. Once a turn finishes, after they have taken damage, they are to be sorted by remaining health in their arrays. The game or simulation continues until all members within a team are dead, which results in a win for the team still living. This simulation requires three different classes, a hero class, a stack class, and a game class.

## I.2 Input Information

- **N/A**

## I.3 Output Information

- What is displayed is the heroes, their health, the damage they take, who wins and who is defeated during the round, which team completely wins, and some fancy organization.

## I.4 User Interface Information

- The user's only sort of interaction, is when they have to press enter to continue on with the program.

![alt text](https://mikesprograms.files.wordpress.com/2018/10/battlearena.gif)

## II Design Documentation

1. System Architecture Description

![Images](https://i.imgur.com/201TTNC.png)

1. Information About The Objects

### Class Information

- **Name:** Hero
  - **Description:** This class contains all of the contents that makes up each hero or "fighter".
  - **Base Class:** N/A

### Class Attributes

- **Name:** mHealth
  - **Description:** A variable that is the health of a hero.
  - **Type:** int
  - **Range of Acceptable Values:** Any integer value.
- **Name:** mAttack
  - **Description:** A variable that is the power or attack of a hero.
  - **Type:** int
  - Range of Acceptable Values: Any integer value (1-100 for rand()).
- **Name:** mName
  - **Description:** This is the name of the hero.
  - **Type:** const char*
  - **Range of Acceptable Values:** Any character values.
- **Name:** mNameAttack
  - **Description:** This is the name of the hero's attack, depending on their power.
  - **Type:** const char*
  - **Range of Acceptable Values:** Any character values.

### Class Operations

- **Prototype:** void Fight(Hero&)
  - **Description:** The fight function takes two heroes, and makes them fight by calling the take damage function.
  - **Preconditions:** There are two heroes that exists before the fight function is called.
  - **Postconditions:** The take damage function is called, having each hero's health decrement.
  - **Visibility:** Public
- **Prototype:** bool IsAlive();
  - **Description:** The is alive function returns the health of the hero if their health is greater than zero.
  - **Preconditions:** The hero's health has the be defined.
  - **Postconditions:** When the battle function is called, the is alive function is used as if statements and in a while loop, to say if both heroes are alive, make them fight, when someone dies, display the winner.
  - **Visibility:** Public
- **Prototype:** void TakeDamage(int amountD)
  - **Description:** the health is decremented by the amount of damage done to the hero, when the take damage function is called.
  - **Preconditions:** The fight and battle functions are called.
  - **Postconditions:** The hero's health is decremented by the value of the attack, or damage.
  - **Visibility:** Public
- **Prototype:** ChangeHeroName(const char* name)
  - **Description:** This function changes the mName, or hero's name, to the name given from the main.
  - **Preconditions:** An instance of a new hero is made.
  - **Postconditions:** When the function is called in the main, a new name is assigned to mName.
  - **Visibility:** Public
- **Prototype:** Hero()
  - **Description:** A default constructor
  - **Preconditions:** N/A
  - **Postconditions:** The hero's health is set to one hundred, mAttack is assigned the value of a new char[255], mName is also assigned the value of a new char[255], and the ChangeAttackName function is called, which changes the name of the hero's attack based on the damaged outputted.
  - **Visibility:** Public
- **Prototype:** Hero(const char* name)
  - **Description:** A constructor that takes in an argument of type const char*.
  - **Preconditions:** N/A
  - **Postconditions:** The hero's health is set to one hundred, mAttack is assigned the value of a new char[255], mName is assigned the value of name, and the ChangeAttackName function is called, which changes the name of the hero's attack based on the damaged outputted.
  - **Visibility:** Public
- **Prototype:** void ChangeAttackName()
  - **Description:** This function changes the attack name depending on the value of the damage, or mAttack.
  - **Preconditions:** An instance of a hero exists, setting their mAttack to a value.
  - **Postconditions:** The value of their attack is converted into a word or phrase, it is called in the fight function, and it is displayed in the console after the game function is called.
  - **Visibility:**  Public
- **Prototype:** void PrintName()
  - **Description:** This function prints out the name of the hero.
  - **Preconditions:** A hero exists and is assigned a name.
  - **Postconditions:** When fight is called, it calls on the PrintName function, displaying the hero's name.
  - **Visibility:**  Public
- **Prototype:** void PrintAttack()
  - **Description:** This function prints out the name of the current attack.
  - **Preconditions:** The function ChangeAttackName is called, assigning mNameAttack.
  - **Postconditions:** PrintAttack() is called in the fight function, displaying the name of the attack.
  - **Visibility:**  Public
- **Prototype:** void PrintDamage()
  - **Description:** This function prints out the value of the hero's attack, it's used to access the mAttack variable that is under private.
  - **Preconditions:** The functions ChangeAttackName() and PrintAttack() are called, giving an attack a value, a name, and displaying the name.
  - **Postconditions:** PrintDamage() is called in the fight function, displaying the value of the attack.
  - **Visibility:**  Public
- **Prototype:** void PrintCurrentHealth()
  - **Description:** Displays the current value of the hero, who just took damage.
  - **Preconditions:** In the fight function, the hero being attacked takes damage by calling on the TakeDamage() function.
  - **Postconditions:** PrintCurrentHealth() is called at the end of the fight function, displaying the current health of the hero who just took damage.
  - **Visibility:**  Public
- **Prototype:** void GetHealth();
  - **Description:** The function just returns the health of a hero.
  - **Preconditions:** A hero exists and either stays at one value for health, or it's decremented due to the fighting function.
  - **Postconditions:** The function OrganizeHeroes() calls on the GetHealth() function so it can sort the heroes in order of greatest to least in terms of health.
  - **Visibility:**  Public
- **Prototype:** void DisplayTeams()
  - **Description:** This function only displays the heroes and which team they are assigned to, all of it is predefined.
  - **Preconditions:** N/A
  - **Postconditions:** It is called in the fight and battle functions.
  - **Visibility:**  Public
- **Prototype:** void operator < (cosnt Hero& otherHero)
  - **Description:** This operator returns the current hero's health if it's less than the opposing hero's health.
  - **Preconditions:** Two hero's exist and have values for their health.
  - **Postconditions:** N/A
  - **Visibility:**  Public

- **_Name:_** Stack
  - **Description:** This class imitates a stack, and it contains the heroes for either team.
  - **Base Class:** N/A

- **Name:** mData[6]
  - **Description:** This is an array that stores the heroes, each index is a different hero.
  - **Type:** Hero
  - **Range of Acceptable Values:** Any assigned hero.
- **Name:** mCount
  - **Description:** A variable that is used to locate specific spots in the array.
  - **Type:** int
  - Range of Acceptable Values: Any integer value from 0 to 6.
- **Name:** numHeroes
  - **Description:** This is the number of heroes that are alive.
  - **Type:** int
  - **Range of Acceptable Values:** Any integer value that is between 0 and 6.

- **Prototype:** Stack()
  - **Description:** It is a default construction that accesses mCount and numHeroes, and assigns them values of 0.
  - **Preconditions:** N/A
  - **Postconditions:** A new stack is created and mCount and numHeroes is assigned the value of 0
  - **Visibility:** Public
- **Prototype:** Top()
  - **Description:** This function represents the hero that is on top of the stack.
  - **Preconditions:** A stack is created with mCount assigned a value.
  - **Postconditions:** Top is called when the stack is made, returning mData with the size of mCount - 1.
  - **Visibility:** Public
- **Prototype:** Pop()
  - **Description:** If a hero dies, the Pop() function decrements mCount. Getting rid of the top player, which is sorted from greatest to least, so the top player has the least amount of health, when looking at it from the perspective of a stack.
  - **Preconditions:** A stack is created with mCount assigned a value.
  - **Postconditions:** When Pop() executes, the size of mData decrements, popping of the top.
  - **Visibility:** Public
- **Prototype:** Push(Hero*)
  - **Description:** This function uses a pointer to push a new hero onto the stack if it is not full.
  - **Preconditions:** Both a stack and a new hero are created.
  - **Postconditions:** When a new hero is created, the Push() function is called, checking if the stack is full, if not, it pushes that hero onto the designated stack.
  - **Visibility:** Public
- **Prototype:** IsEmpty()
  - **Description:** This function returns (mCount == 0) if true.
  - **Preconditions:** A stack is created, heroes are created
  - **Postconditions:** 
  - **Visibility:** Public