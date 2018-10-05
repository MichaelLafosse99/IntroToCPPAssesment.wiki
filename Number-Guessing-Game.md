# Number Guessing Game Documentation

Michael Lafosse

s188037

Intro To Cpp

## I.1 Requirements Documentation

 1. **Description of Problem**
    - **Name:** Number Guessing Game
    - **Problem Statement:** Create a program that will correctly identify the number a user is thinking.
    - **Problem Specification:** The user thinks of a number, after that the user must tell the computer to begin guessing. The computer will begin to print out it's guesses to the console. After each guess, the user must tell the computer if the guessed number is less than, greater than, or equal to the number the user is thinking.

## I.2 Input Information

- **N/A**

## I.3 Output Information

- The computer displays the number that it guesses, the input the user give, and the outcome.

## I.4 User Interface Information

- In the console, the user can choose one of three options when the number the computer guessed is prompted. The user can either input 1 for less than, 2 for greater than, or 3 for that is the correct guess.

![alt text](https://media.giphy.com/media/27c3t7JkCxDUCGeFTL/giphy.gif)

## II Design Documentation

1. **System Architecture Description:** The main function is where all of the code executes.
2. **Information About The Objects**

### Class Information

N/A

## Implementation Documentation

### Main.cpp

```cpp
#include <iostream>
#include <cstdlib>
#include<time.h>

int main()
{
	srand(time(NULL));
	int rand();
	int randNum;
	int input = 0;
	const int min = 1;
	const int max = 100;
	int prevMinNum = 0;
	int prevMaxNum = 0;

	randNum = rand() % 100 + 1;
	

	std::cout << "Think of a number between 1-100.." << std::endl;
	std::cout << std::endl;
	system("pause");
	system("cls");

	while (true)
	{
		std::cout << randNum << std::endl;
		if (randNum > max || randNum < min)
		{
			std::cout << "Sorry I guessed a number that wasn't between " << min << " and " << max << std::endl;
		}
		std::cout << "Is this your number?" << std::endl;
		std::cout << "Enter 1 for less than, 2 for greater than," << std::endl;
		std::cout << "3 for the number is correct." << std::endl;
		std::cin >> input;

		{
			if (input == 1)
			{
				prevMaxNum = randNum;

				randNum = rand() % (prevMaxNum - prevMinNum) + prevMinNum;
				if (randNum == prevMinNum)
				{
					randNum++;
				}
			}
			else if (input == 2)
			{
				prevMinNum = randNum;
				
				randNum = rand() % (prevMaxNum - prevMinNum) + prevMinNum;
				if (randNum == prevMinNum)
				{
					randNum++;
				}
			}
			if (input == 3)
			{
				std::cout << "Thanks for playing" << std::endl;
				break;
			}
		}
	}
	
	system("pause");
}
```