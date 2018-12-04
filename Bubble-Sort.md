# Documentation Name

|Thomas King				|
|-----------				|
|Matthew Williamson			|
|s188036					|
|Code Design Data Structures|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Bubble Sort

- **Problem Statement:** Make some sort of sorting algorithim to compare custom data types

- **Problem Specifications:** It should sort through a custom data type and put them in a specific order you desire

### I. 2 Input Information

N/A

### I. 3 Output Information

N/A

### I. 4 User Interface Information

N/A

## II. Design

### II. 1 System Architecture

|Struct Player
|-|
|bool operator > (const Player&)
|int m_Health

|int main()
|-|

### II. 2 User Interface

N/A

### II. 3 Object Information

- Struct
	- **Name:** Player
	- **Description:** This is the custom type im using to sort
	- **Class Attributes:**
		- **Name:** m_Health
			- **Description:** The health of the player
			- **Type:** integer
			- **Range:** any integer value from 0 to 100
	- **Class Operations:**
		- **prototype:** bool operator > (const Player&)
			- **Description:** greater than overload
			- **Pre-Conditions:** 
				- Players are created
			- **Post-Conditions:**
				- compares two Players

	- **prototype** void Largest2Smallest(Player arr[], int size)
		- **Description** Sorts Players into order largest to smallest according to Health
		- **Pre-Conditions** 
			- Players are created
		- **Post-Conditions**
			- compares players

## III. Source Code

main.cpp

```c++

#include <cstdlib>
#include <time.h>

struct Player
{
	bool operator > (const Player&);
	int m_Health = rand() % 100 + 1;
};

bool Player::operator > (const Player& otherPlayer)
{
	return otherPlayer.m_Health > this->m_Health;
}

void Largest2Smallest(Player arr[], int size)
{
	Player temp;

	for (int i = 0; i < size; i++)
	{
		for (int j = 0; j < size; j++)
		{
			if (arr[i] > arr[j])
			{
				continue;
			}
			else
			{
				temp = arr[i];
				arr[i] = arr[j];
				arr[j] = temp;
			}
		}
	}
}

int main()
{
	srand(time(NULL));

	Player P1;
	Player P2;
	Player P3;
	Player P4;
	Player P5;

	Player myArray[5] = { P1, P2, P3, P4, P5 };

	Largest2Smallest(myArray, 5);

	return 0;
}

```