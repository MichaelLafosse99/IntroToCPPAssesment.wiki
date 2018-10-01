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

![alt text](https://media.giphy.com/media/X8aWlx5Hi86ZMQfixo/giphy.gif)

## II Design Documentation

1. System Architecture Description

![Images](https://i.imgur.com/201TTNC.png)

1. Information About The Objects

- Class Information
  - Name: Hero
  - Description: This class contains all of the contents that makes up each hero or "fighter".
  - Base Class: N/A
- Class Attributes
  - Name: mHealth;
    - Description: A variable that is the health of a hero.
    - Type: int
    - Range of Acceptable Values: Any integer value.
  - Name: mAttack
    - Description: A variable that is the power or attack of a hero.
    - Type: int
    - Range of Acceptable Values: Any integer value (1-100 for rand()).
  - Name: const char* mName
    - Description:
    - Type: cosnt
    - Range of Acceptable Values: