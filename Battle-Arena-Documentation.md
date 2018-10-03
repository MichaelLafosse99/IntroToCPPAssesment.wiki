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
- Name: mName
  - **Description:** This is the name of the hero.
  - **Type:** const char*
  - **Range of Acceptable Values:** Any character values.
- **Name:** mNameAttack
  - **Description:** This is the name of the hero's attack, depending on their power.
  - **Type:** const char*
  - **Range of Acceptable Values:** Any character values.

#### Class Operations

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
  - **Description:** This function prints out the value of the hero's attack.
  - **Preconditions:** The function ChangeAttackName is called, assigning mNameAttack.
  - **Postconditions:** PrintAttack() is called in the fight function, displaying the name of the attack.
  - **Visibility:**  Public