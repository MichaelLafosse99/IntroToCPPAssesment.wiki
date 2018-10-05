# Battle Arena Documentation

Michael Lafosse

s188037

Intro To Cpp

## I.1 Requirements Documentation

1. **Description of Problem**

- **Name:** Battle Arena
- **Problem Statement:** Make a game or simulation that consists of two teams fighting each other. The teams represent two separate stacks that have the same material in each of them.
- **Problem Specification:** There are to be turns, where the teams fight each other every turn. Once a turn finishes, after they have taken damage, they are to be sorted by remaining health in their arrays. The game or simulation continues until all members within a team are dead, which results in a win for the team still living. This simulation requires three different classes, a hero class, a stack class, and a game class.

## I.2 Input Information

- **N/A**

## I.3 Output Information

- What is displayed is the heroes, their health, the damage they take, who wins and who is defeated during the round, which team completely wins, and some fancy organization.

## I.4 User Interface Information

- The user's only sort of interaction, is when they have to press enter to continue on with the program.

![alt text](https://media.giphy.com/media/QKTVnOjReVvMDNdInI/giphy.gif)

## II Design Documentation

1. **System Architecture Description:**

![Images](https://mikesprograms.files.wordpress.com/2018/10/charts.png)

1. **Information About The Objects**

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
- **Prototype:** void ChangeHeroName(const char* name)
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
  - **Preconditions:** A hero exists.
  - **Postconditions:** It is called in the fight and battle functions.
  - **Visibility:**  Public
- **Prototype:** bool operator != (const Hero& otherHero)
  - **Description:** This operator is just a test, it is defined and is called but it is commented out. It returns true if a hero's health and attack is the same as the opposing hero's health and attack.
  - **Preconditions:** Two hero's exist and have values for their health and attack.
  - **Postconditions:** when called in main, it prints out they are the same.
  - **Visibility:**  Public

### Class Information

- **Name:** Stack
  - **Description:** This class imitates a stack, and it contains the heroes for either team.
  - **Base Class:** N/A

### Class Attributes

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

### Class Operations

- **Prototype:** Stack()
  - **Description:** It is a default construction that accesses mCount and numHeroes, and assigns them values of 0.
  - **Preconditions:** N/A
  - **Postconditions:** A new stack is created and mCount and numHeroes is assigned the value of 0
  - **Visibility:** Public
- **Prototype:** Hero& Top()
  - **Description:** This function represents the hero that is on top of the stack.
  - **Preconditions:** A stack is created with mCount assigned a value.
  - **Postconditions:** Top is called when the stack is made, returning mData with the size of mCount - 1.
  - **Visibility:** Public
- **Prototype:** bool Pop()
  - **Description:** If a hero dies, the Pop() function decrements mCount. Getting rid of the top player, which is sorted from greatest to least, so the top player has the least amount of health, when looking at it from the perspective of a stack.
  - **Preconditions:** A stack is created with mCount assigned a value.
  - **Postconditions:** When Pop() executes, the size of mData decrements, popping of the top.
  - **Visibility:** Public
- **Prototype:** bool Push(Hero*)
  - **Description:** This function uses a pointer to push a new hero onto the stack if it is not full.
  - **Preconditions:** Both a stack and a new hero are created.
  - **Postconditions:** When a new hero is created, the Push() function is called, checking if the stack is full, if not, it pushes that hero onto the designated stack.
  - **Visibility:** Public
- **Prototype:** bool IsEmpty()
  - **Description:** This function returns true if (mCount == 0)
  - **Preconditions:** A stack is created, heroes are exist.
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** bool IsFull()
  - **Description:** This function returns true if (mCount == 6).
  - **Preconditions:** A stack is created, heroes are exist.
  - **Postconditions:** When the Push() function is called, it checks to see if the stack is not full, if not, it pushes a hero onto the stack.
  - **Visibility:** Public
- **Prototype:** Hero& RandHero(int num)
  - **Description:** This function returns the array mData[] at the index of num, which is the argument. It's purpose is to have one random hero from one team fight another random hero from the other team.
  - **Preconditions:** Two stacks exist, one for each team, the heroes on the teams exist, and two variables are made, assigning each of them a random number from 0 to 5, which represents the hero of that index in the mData[] array.
  - **Postconditions:** When it is called, it is being assigned to a random fighter variable from both teams, then the battle function is called.
  - **Visibility:** Public
- **Prototype:** bool TeamIsDead()
  - **Description:** This function checks to see if every hero on a team is dead, if so it returns true, if at least one hero is alive, it returns false.
  - **Preconditions:** Two team stacks and heroes exist.
  - **Postconditions:** When a team is dead, it returns true, until then, it returns false.
  - **Visibility:** Public
- **Prototype:** void OrganizeHeroes()
  - **Description:** The function OrganizeHeroes() sorts the heroes in a team in order of greatest to least in terms of health.
  - **Preconditions:** A stack exists, and heroes are pushed onto the stack.
  - **Postconditions:** The function swapped the hero's indexes if one is less than the other, in terms of health.
  - **Visibility:** Public
- **Prototype:** int& Count()
  - **Description:** The function accesses mCount, a private variable.
  - **Preconditions:** A stack is created.
  - **Postconditions:** mCount is returned and able to be used in other functions.
  - **Visibility:** Public

### Class Information

- **Name:** Game
  - **Description:** This class contains a battle function that allows two teams to fight.
  - **Base Class:** N/A

### Class Attributes

- **Prototype:** Hero Battle(Hero& hero1, Hero& hero2)
  - **Description:** This function checks to see if heroes are alive, if so they fight, if not the other hero wins that turn.
  - **Preconditions:** Two stacks exists, along with heroes.
  - **Postconditions:** Two heroes fought, one is the winner, and one is defeated.
  - **Visibility:** Public
- **Prototype:** void DisplayTeams();
  - **Description:** This function only displays the heroes and which team they are assigned to, all of it is predefined.
  - **Preconditions:** A hero exists.
  - **Postconditions:** When fight or battle is called, the function diplays the teams to the console.
  - **Visibility:** Public

## III. Implementation Documentation

### Hero.h

```cpp
#pragma once
#include <iostream>
#include <cstdlib>
#include <time.h>

class Hero
{
private:
	int mHealth;
	int mAttack;
	const char* mName;
	const char* mNameAttack;

public:
	//Required:
	void Fight(Hero&);
	bool IsAlive();
	void TakeDamage(int amountD);

	//Added:
	void ChangeHeroName(const char* name);
	Hero();
	Hero(const char* name);
	void ChangeAttackName();
	void PrintName();
	void PrintAttack();
	void PrintDamage();
	void PrintCurrentHealth();
	int GetHealth();
	void DisplayTeams();

	//Test Operator:
	bool operator < (const Hero& otherHero);
};
```

### Hero.cpp

```cpp
#include "Hero.h"

//function that makes a hero take damage with calling another functio
void Hero::Fight(Hero & hero)
{	
	DisplayTeams();

	std::cout << std::endl;
	std::cout << "+==================+==================+" << std::endl;
	std::cout << "	    The Battle:" << std::endl;
	std::cout << std::endl;

	//Chaning Attack Name & Attack Value:
	ChangeAttackName();

	//Printing Hero's Name:
	PrintName();
	std::cout << " ";

	//Prints Hero's Attack Name:
	PrintAttack();
	std::cout << " ";

	//Prints the hero being attacked:
	hero.PrintName();
	hero.TakeDamage(mAttack);
	std::cout << std::endl;
	std::cout << std::endl;

	//Prints amount of damage done:
	PrintDamage();
	std::cout << std::endl;
	std::cout << std::endl;

	//Prints hero taking the damage's health:
	hero.PrintCurrentHealth();
	std::cout << std::endl;
	std::cout << "+==================+==================+" << std::endl;
	std::cout << std::endl;
	
	system("pause");
	system("cls");
}

//Function to check if hero's health is greater than 0.
bool Hero::IsAlive()
{
	return (mHealth > 0);
}

//Deals damage to a hero.
void Hero::TakeDamage(int amountD)
{
	mHealth -= amountD;
}

//Prints out a hero's name.
void Hero::PrintName()
{
	std::cout << (char*) mName;
}

//Prints out a hero's attack name, depending on their attack number.
void Hero::PrintAttack()
{
	std::cout << (char*)mNameAttack;
}

//Displays the damage done to a hero.
void Hero::PrintDamage()
{
	std::cout << "Damage Done: " << " " << mAttack;
}

//Displays the hero's (who was just damaged) current health.
void Hero::PrintCurrentHealth()
{
	PrintName();
	std::cout << "'s Current Health: " << mHealth;
}

//This function returns the mHealth of a hero.
int Hero::GetHealth()
{
	return mHealth;
}


//Both of these contain what each hero has:
//They work together, one sets the name as a const char*
//The other is used in the main.cpp, as a collector.
Hero::Hero()
{
	mNameAttack = new char[255];
	mName = new char[255];
	mHealth = 100;
	ChangeAttackName();
}

Hero::Hero(const char * name)
{
	mNameAttack = new char[255];
	mName = new char[255];
	mHealth = 100;
	mName = name;
	ChangeAttackName();
}

//Changes the attack power, and name based on that power.
void Hero::ChangeAttackName()
{
	
	mAttack = rand() % 101;

	if (mAttack <= 10)
	{
		mNameAttack = "Grazed";
	}
	if (mAttack > 10 && mAttack <= 20)
	{
		mNameAttack = "Uppercut";
	}
	if (mAttack > 20 && mAttack <= 40)
	{
		mNameAttack = "Blasted";
	}
	if (mAttack > 40 && mAttack <= 60)
	{
		mNameAttack = "Spartan Kicked";
	}
	if (mAttack > 60 && mAttack <= 80)
	{
		mNameAttack = "Threw Debris At";
	}
	if (mAttack > 80 && mAttack <= 99)
	{
		mNameAttack = "Body Slammed";
	}
	if (mAttack == 100)
	{
		mNameAttack = "F@#*ED UP";
	}
}

//Changes Hero Name
void Hero::ChangeHeroName(const char* name)
{
	mName = name;
}

//This is what displays the two teams throught the game
void Hero::DisplayTeams()
{
	std::cout << "+==================+==================+" << std::endl;
	std::cout << "	    Teams:" << std::endl;
	std::cout << "Team 1:" << "			" << "Team 2:" << std::endl;
	std::cout << "-------" << "			" << "-------" << std::endl;
	std::cout << std::endl;
	std::cout << "Ironman" << "			" << "Captain America" << std::endl;
	std::cout << "Spider-Man" << "		" << "Deadpool" << std::endl;
	std::cout << "Thor" << "			" << "Luke Cage" << std::endl;
	std::cout << "Groot" << "			" << "The Punisher" << std::endl;
	std::cout << "Doctor Strange" << "		Daredevil" << std::endl;
	std::cout << "Black Widow" << "		Hulk" << std::endl;
	std::cout << "+==================+==================+" << std::endl;
	std::cout << std::endl;
}

//Test Operator:
bool Hero::operator < (const Hero & otherHero)
{
	return this->mHealth < otherHero.mHealth;
}
```

### Stack.h

```cpp
#pragma once
#include "Hero.h"

class Stack
{
private:
	//mData is all of the heros
	Hero mData[6];
	int mCount;
	int mNumHeroes;

public:
	//Constructor:
	Stack();

	//Required:
	Hero& Top();
	bool Pop();
	bool Push(Hero*);
	bool IsEmpty();
	bool IsFull();

	//Added:
	Hero& RandHero(int num);
	bool TeamIsDead();
	void OrganizeHeroes();
	int& Count();
};
```

### Stack.cpp

```cpp
#include "Stack.h"

//A constructor to access mCount and numHeroes.
Stack::Stack()
{
	mCount = 0;
	mNumHeroes = 0;
}

//The hero that's on the top of the stack.
Hero& Stack::Top()
{
	return mData[mCount - 1];
}

//If a hero dies, it decreases mCount in the mData array.
bool Stack::Pop()
{
	for (int i = 0; i < mCount; i++)
	{
		if (!mData[i].IsAlive())
		{
			mCount--;
		}		
	}
	return true;
}

//Pushes a hero on either team, if not full.
bool Stack::Push(Hero * ptr)
{
	if (IsFull() == false)
	{
		mData[mCount++] = *ptr;
		mNumHeroes++;
		return true;
	}
	else
	{
		return false;
	}
}

//When the stack is empty it returns count as 0
bool Stack::IsEmpty()
{
	return (mCount == 0);
}

//When the stack is full it returns count as 6
bool Stack::IsFull()
{
	return (mCount == 6);
}

//Puts a random hero's index in the mData array
Hero& Stack::RandHero(int num)
{
	return mData[num];
}

//Checks to see if a team is dead.
bool Stack::TeamIsDead()
{
	for (int i = 0; i < mNumHeroes; i++)
	{
		if (mData[i].IsAlive())
		{
			return false;
		}
	}
	return true;
}

//Organizes teams by health from greatest to least.

void Stack::OrganizeHeroes()
{
	Hero temp;

	for (int i = 0; i < mNumHeroes; i++)
	{
		for (int j = 0; j < mNumHeroes; j++)
		{
			if (mData[j].GetHealth() < mData[i].GetHealth())
			{
				temp = mData[i];
				mData[i] = mData[j];
				mData[j] = temp;
			}
		}
	}
}

int & Stack::Count()
{
	return mCount;
}
```

### Game.h

```cpp
#pragma once
#include "Stack.h"

class Game
{
public:
	//Required:
	Hero Battle(Hero& hero1, Hero& hero2);

	//Added:
	void DisplayTeams();
};
```

### Game.cpp

```cpp
#include "Game.h"
#include "Hero.h"

Hero Game::Battle(Hero & hero1, Hero & hero2)
{
	while (hero1.IsAlive() && hero2.IsAlive())
	{
		hero1.Fight(hero2);
		//If hero2 is alive it prints out the following:
		if (hero2.IsAlive() == false && hero1.IsAlive())
		{
			//A function to display both teams during the game
			DisplayTeams();

			std::cout << "+==================+==================+" << std::endl;
			hero2.PrintName();
			std::cout << " has been defeated!" << std::endl;
			std::cout << std::endl;
			hero1.PrintName();
			std::cout << " is the winner!" << std::endl;
			std::cout << "+==================+==================+" << std::endl;

			system("pause");
			system("cls");
			return hero1;
		}

		hero2.Fight(hero1);
		//If hero1 is alive it prints out the following:
		if (hero1.IsAlive() == false && hero2.IsAlive())
		{
			DisplayTeams();

			std::cout << "+==================+==================+" << std::endl;
			hero1.PrintName();
			std::cout << " has been defeated!" << std::endl;
			std::cout << std::endl;
			hero2.PrintName();
			std::cout << " is the winner!" << std::endl;
			std::cout << "+==================+==================+" << std::endl;

			system("pause");
			system("cls");
			return hero2;
		}
	}
		return Hero();
}

void Game::DisplayTeams()
{
	std::cout << "+==================+==================+" << std::endl;
	std::cout << "	    Teams:" << std::endl;
	std::cout << "Team 1:" << "			" << "Team 2:" << std::endl;
	std::cout << "-------" << "			" << "-------" << std::endl;
	std::cout << std::endl;
	std::cout << "Ironman" << "			" << "Captain America" << std::endl;
	std::cout << "Spider-Man" << "		" << "Deadpool" << std::endl;
	std::cout << "Thor" << "			" << "Luke Cage" << std::endl;
	std::cout << "Groot" << "			" << "The Punisher" << std::endl;
	std::cout << "Doctor Strange" << "		Daredevil" << std::endl;
	std::cout << "Black Widow" << "		Hulk" << std::endl;
	std::cout << "+==================+==================+" << std::endl;
	std::cout << std::endl;
}
```

### Main.cpp

```cpp
#include "Game.h" 

int main()
{
	srand(time(0));
	int numHeroes = 12;

	std::cout << "Incoming signal..." << "\a" << std::endl;
	std::cout << std::endl;
	std::cout << "A fight has broken out between the heroes of our nation...." << std::endl;
	std::cout << "To resolve their issues and save mankind, they must fight TO THE DEATH!" << std::endl;
	std::cout << "Press 'ENTER' to see them fight." << std::endl;
	std::cout << std::endl;
	system("pause");
	system("cls");

	//This is what makes the new heroes, assigning their names.
	//It is a pointer of everyHero pointing to a collector which is
	//new Hero[numHeroes]()
	Hero* everyHero = new Hero[numHeroes]();
	Hero* iterate = &everyHero[0];

	//Both teams.
	Stack Team1;
	Stack Team2;

	//Actually assigning the heroes their names, and which team they are apart of:

	//Team1
	iterate->ChangeHeroName("Ironman");
	Team1.Push(iterate++);
	iterate->ChangeHeroName("Spider-Man");
	Team1.Push(iterate++);
	iterate->ChangeHeroName("Thor");
	Team1.Push(iterate++);
	iterate->ChangeHeroName("Groot");
	Team1.Push(iterate++);
	iterate->ChangeHeroName("Doctor Strange");
	Team1.Push(iterate++);
	iterate->ChangeHeroName("Black Widow");
	Team1.Push(iterate++);

	//Team2
	iterate->ChangeHeroName("Captain America");
	Team2.Push(iterate++);
	iterate->ChangeHeroName("Deadpool");
	Team2.Push(iterate++);
	iterate->ChangeHeroName("Luke Cage");
	Team2.Push(iterate++);
	iterate->ChangeHeroName("The Punisher");
	Team2.Push(iterate++);
	iterate->ChangeHeroName("Daredevil");
	Team2.Push(iterate++);
	iterate->ChangeHeroName("Hulk");
	Team2.Push(iterate++);

	delete everyHero;

	Game CivilWar;

	while (Team1.TeamIsDead() == false && Team2.TeamIsDead() == false)
	{
		
		//The rand functions choose random hero from the
		//number of heroes on that particular team
		int randHeroA = rand() % Team1.Count();
		int randHeroB = rand() % Team2.Count();

		//Organizing the teams:
		Team1.OrganizeHeroes();
		Team2.OrganizeHeroes();

		//This is making a random hero from team1 fight a random hero from team 2.
		Hero& team1Fighter = Team1.RandHero(randHeroA);
		Hero& team2Fighter = Team2.RandHero(randHeroB);
		CivilWar.Battle(team1Fighter, team2Fighter);

		//Popping off any dead heroes.
		Team1.Pop();
		Team2.Pop();

		if (Team1.TeamIsDead() && Team2.TeamIsDead() == false)
		{
			std::cout << "+==================+==================+" << std::endl;
			std::cout << std::endl;
			std::cout << "Team 2 Is The Winning Team!" << std::endl;
			std::cout << std::endl;
			std::cout << "+==================+==================+" << std::endl;
		}
		if (Team1.TeamIsDead() == false && Team2.TeamIsDead())
		{
			std::cout << "+==================+==================+" << std::endl;
			std::cout << std::endl;
			std::cout << "Team 1 Is The Winning Team!" << std::endl;
			std::cout << std::endl;
			std::cout << "+==================+==================+" << std::endl;
		}
	}

	std::cout << std::endl;
	std::cout << "Waiting For Next Patch Release.." << std::endl;
	system("pause");
}
```