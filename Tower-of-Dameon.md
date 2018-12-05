# Tower of Dameon

|Thomas King				|
|-----------				|
|Matthew Williamson			|
|s188036					|
|Code Design Data Structures|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Tower of Dameon

- **Problem Statement:** Create your own game

- **Problem Specifications:** Make your own game and have it run with visuals

### I. 2 Input Information

N/A

### I. 3 Output Information

- The Game window will display a scene with dialouge and a character sprite on a background with a usable menu

- Next you will be placed in a battle to fight an enemy, there is an attack menu

- Once the enemy is defeated you will be asked to go to the shop where you can buy stuff with gold, or continue to the next battle

- If the user loses to an enemy they will be asked to play again or not to play again

### I. 4 User Interface Information

- The user must click on buttons using the mouse that will affect how your game plays

## II. Design

### II. 1 System Architecture

|Class Character
|-|
|# std::string name
|# float mHealth
|# float mDefense
|# float mStrength
|# Accuracy mAcuracy
|# Attack listofattacks[3]
|+ virtual void takeDamage(float) = 0
|+ float getHealth()
|+ virtual void fight(Character&, int) = 0
|+ bool isAlive()
|+ Character()

|Class Hero : public Character
|-|
|- int mGold
|- Armor mArmor
|- int healthLVL
|- int defenseLVL
|- int accLVL
|- int strengthLVL
|+ void takeDamage(float) override
|+ void fight(Character&, int) override
|+ void viewStats()
|+ Hero()
|+ void initializeHero()
|+ AssignStartingPoints(int)
|+ bool upgrade(int)
|+ int viewgold()

|Class Enemy : public Character
|-|
|+ void takeDamage(float) override
|+ void fight(Character&, int attack) override
|+ Enemy()

|Class newGameClass
|-|
|- int count
|+ newGameClass()
|+ void draw(aie::Renderer2D* renderer, int timer, aie::Font* font)
|+ void drawText(aie::Renderer2D* renderer, aie::Font* font)
|+ Hero StartGame(int&, Hero*&)

### II. 2 User Interface
![User Interface](https://i.imgur.com/AiXoMw1.png)

### II. 3 Object Information

- Class
	- **Name:** Character
	- **Description:** The base class for Hero and enemy
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** name
			- **Description:** Used for the users name
			- **Type:** string
			- **Range:** any character value
		- **Name:** mHealth
			- **Description:** The users health
			- **Type:** float
			- **Range:** any integer value
		- **Name:** mDefense
			- **Description:** The users defense
			- **Type:** float
			- **Range:** any integer value
		- **Name:** mStrength
			- **Description:** The users strength
			- **Type:** float
			- **Range:** any integer value
		- **Name:** mAcuracy
			- **Description:** The users Accuracy
			- **Type:** Accuracy
			- **Range:** any integer value between specified values
		- **Name:** listofattacks[3]
			- **Description:** The users usable Attacks
			- **Type:** Attack
			- **Range:** any Attacks
	- **Class Operations:**
		- **prototype:** virtual void takeDamage(float) = 0
			- **Description:** How the Character loses health
			- **Pre-Conditions:**
				- Character class is made
			- **Post-Conditions:**
				- Character loses specified health
			- **Visibility:** Public
		- **prototype:** float getHealth()
			- **Description:** returns the Characters current health
			- **Pre-Conditions:**
				- Character created
			- **Post-Conditions:**
				- Shows Characters health
			- **Visibility:** Public
		- **prototype:** virtual void fight(Character&, int) = 0
			- **Description:** How characters fight
			- **Pre-Conditions:**
				- Two Charcters created
			- **Post-Conditions:**
				- The two cahracters fight
			- **Visibility:** Public
		- **prototype:** bool isAlive()
			- **Description:** Checks if the Character Health is greater than 0
			- **Pre-Conditions:**
				- Character created
			- **Post-Conditions:**
				- returns true or false depending on characters state
			- **Visibility:** Public
		- **prototype:** Character()
			- **Description:** Default constructor
			- **Pre-Conditions:**
				- Character created
			- **Post-Conditions:**
				- N/A
			- **Visibility:** Public

- Class
	- **Name:** Hero
	- **Description:** The character the user plays as
	- **Base Class:** Character
	- **Class Attributes:**
		- **Name:** mGold
			- **Descrition:** Currencey for Hero
			- **Type:** int
			- **Range:** any integer value
		- **Name:** mArmor
			- **Description:** Gives Hero Armor
			- **Type:** Armor
			- **Range:** any Armor specified
		- **Name:** healthLVL
			- **Description:** Increase Hero health
			- **Type:** int
			- **Range:** any integer value
		- **Name:** defenseLVL
			- **Description:** increase damage absorbtion
			- **Type:** int
			- **Range:** any integer value
		- **Name:** accLVL
			- **Description:** Increse chance to hit
			- **Type:** int
			- **Range:** any integer value
		- **Name:** strengthLVL
			- **Description:** Buffs the Heros damage
			- **Type:** int
			- **Range:** any integer value
	- **Class Operations:**
		- **prototype:** void takeDamage(float) override
			- **Description:** How the Hero loses health
			- **Pre-Conditions:**
				- Hero class is made
			- **Post-Conditions:**
				- Hero loses specified health
			- **Visibility:** Public
		- **prototype:** void fight(Character&, int) override
			- **Description:** How characters fight
			- **Pre-Conditions:**
				- Hero and Enemy created
			- **Post-Conditions:**
				- The Hero and Enemy fight
			- **Visibility:** Public
		- **prototype:** void viewStats()
			- **Description:** Shows Heros Stats
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Shows Heros stats on screen
			- **Visibility:** Public
		- **prototype:** Hero()
			- **Description:** Default constructor
			- **Pre-Conditions:**
				- Hero created
			- **Post-Conditions:**
				- N/A
			- **Visibility:** Public
		- **prototype:** void initializeHero()
			- **Description:** Sets Heros starting points
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Hero has starting points
			- **Visibility:** Public
		- **prototype:** AssignStartingPoints(int)
			- **Description:** Assigns points where they are selected
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Hero has new starting stats
			- **Visibility:** Public
		- **prototype:** bool upgrade(int)
			- **Description:** How the Hero upgrade later in the game
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Hero is given new stats
			- **Visibility:** Public
		- **prototype:** int viewgold()
			- **Description:** Show the Heros gold
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Displays Heros current gold
			- **Visibility:** Public


- Class
	- **Name:** Enemy
	- **Description:** The character the user fights
	- **Base Class:** Character
	- **Class Operations:**
		- **prototype:** void takeDamage(float) override
			- **Description:** How the Enemy loses health
			- **Pre-Conditions:**
				- Enemy is created
			- **Post-Conditions:**
				- Decreases the Enemys Health
			- **Visibility:** Public
		- **prototype:** void fight(Character&, int attack) override
			- **Description:**  How Enemys fight
			- **Pre-Conditions:**
				- Hero and Enemy is created
			- **Post-Conditions:**
				- The Hero and Enemy fight
			- **Visibility:** Public
		- **prototype:** Enemy()
			- **Description:** Default constructor
			- **Pre-Conditions:**
				- Enemy is created
			- **Post-Conditions:**
				- N/A
			- **Visibility:** Public

- Class
	- **Name:** newGameClass
	- **Description:** The state the game starts in
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** count
			- **Description:** Keeps track o fhow many choices the user makes
			- **Type:** int
			- **Range:** any integer value
	- **Class Operations:**
		- **prototype:** newGameClass()
			- **Description:** Default constructor
			- **Pre-Conditions:**
				- newGameClas is created
			- **Post-Conditions:**
				- N/A
			- **Visibility:** Public
		- **prototype:** void draw(aie::Renderer2D* renderer, int timer, aie::Font* font)
			- **Description:** Draws sprites
			- **Pre-Conditions:**
				- newGameClas is created
			- **Post-Conditions:**
				- Sprite on screen
			- **Visibility:** Public
		- **prototype:** void drawText(aie::Renderer2D* renderer, aie::Font* font)
			- **Description:** Draws text on screen
			- **Pre-Conditions:**
				- newGameClas is created
			- **Post-Conditions:**
				- Text on screen
			- **Visibility:** Public
		- **prototype:** Hero StartGame(int&, Hero*&)
			- **Description:** How the game starts
			- **Pre-Conditions:**
				- newGameClas is created
			- **Post-Conditions:**
				- Game is started
			- **Visibility:** Public

## III. Source Code

Character.h

```c++

#pragma once
#include "Attack.h"
#include <string>
#include "Accuracy.h"
#include "Texture.h"

//Character is an abstract class that both hero an enemy inherit from
class Character
{
protected:
	std::string name;
	float mHealth;
	float mDefense;
	float mStrength;
	Accuracy mAccuracy;
	Attack listofattacks[3];
public:
	//The takeDamage function is called in the fight function and is only used to 
	//decrement the hero/enemy's health
	virtual void takeDamage(float) = 0;
	float getHealth()
	{
		return mHealth;
	}
	//The fight function calculates the total damage output of the hero/enemy that is about to attack and then calls the take damage function with that value as its argument
	virtual void fight(Character&,int attack) = 0;
	aie::Texture* charTexture;
	//checks the hero/enemy's health and returns true if health is greater than zero
	bool isAlive();
	Character();
};

```

Character.cpp

```c++

#include "Character.h"


bool Character::isAlive()
{
	return mHealth > 0;
}

Character::Character()
{
}


```

Enemy.cpp

```c++

#include "Enemy.h"
#include<iostream>
#include <time.h>

void Enemy::takeDamage(float damageTaken)
{
	damageTaken = damageTaken - mDefense;

	//checks if the total damage output is less than or equal to zero if so enemy recieves no damage
	if (damageTaken <= 0)
	{

		enemystate = blocked;
	}

	else if (mHealth > 0 && damageTaken >= 0)
	{
		mHealth = mHealth - damageTaken;
	}
}


void Enemy::fight(Character& foe, int attack)
{
	float damageTaken;

	srand(time(NULL));

	//Creates a random value used to measure accuracy
	int Accuracy_Value = rand() % 100;

	//if the random accuracy value is less than the min required to land a hit no damage is dealt
	if (Accuracy_Value < mAccuracy.min)
	{
		std::cout << "You missed!" << std::endl;
	}

	//if the random accuracy value is more than the min required to land a hit and less than the maximum value required base damage is dealt
	else if (Accuracy_Value > mAccuracy.min && Accuracy_Value < mAccuracy.max)
	{
		damageTaken = listofattacks[attack].mDamage + (listofattacks[attack].mDamage * mStrength);

		foe.takeDamage(damageTaken);
	}

	//if the random accuracy value is more than the max value required to land a hit the enemy's damage is doubled
	else if (Accuracy_Value > mAccuracy.max)
	{
		damageTaken = (listofattacks[attack].mDamage + (listofattacks[attack].mDamage * mStrength) * 2);

		foe.takeDamage(damageTaken);
	}
}


void Enemy::defend()
{
	int protection = 20;
	mDefense = mDefense + protection;
}


Enemy::Enemy()
{
}



Enemy::Enemy(const char* name, Attack otherlistofattacks[3], aie::Texture*othertexture, float health, float def, float str, int minAcc, int maxAcc)
{
	//(Stats:.. Can be changed later)
	mHealth = health;
	mDefense = def;
	mStrength = str;
	mAccuracy.min = minAcc;
	mAccuracy.max = maxAcc;
	charTexture = othertexture;
	this->name = name;
	for (int i = 0; i <= 2; i++)
	{
		listofattacks[i] = otherlistofattacks[i];
	}

}

bool Enemy::operator!=(Enemy rhs)
{
	return this->name != rhs.name;
}

bool Enemy::operator==(Enemy rhs)
{
	return this->name == rhs.name;
}

void Enemy::draw(aie::Renderer2D*renderer,int timer,aie::Font*font,int choice)
{
	renderer->drawSprite(charTexture, 650, 350, 116, 106);
	drawtext(renderer, font,choice);
}

void Enemy::drawtext(aie::Renderer2D*renderer,aie::Font*font,int choice)
{
	switch (enemystate)
	{
	case attacking:
	{
		renderer->drawText(font, "The monster used", 300, 50, 50);
		renderer->drawText(font, listofattacks[choice].name, 600, 50, 50);
		break;
	}
	case defending:
	{
		renderer->drawText(font, "The monster raised its gaurd!", 300, 50, 50);
		break;
	}
	case blocked:
	{
		renderer->drawText(font, "It blocked your attack!", 300, 50, 50);
		break;
	}

	}
}


```

Enemy.h

```c++

#pragma once
#include "Hero.h"
#include "Renderer2D.h"

class Enemy : public Character
{
public:
	//The takeDamage function is called in the fight function and is only used to 
	//decrement the hero's health
	void takeDamage(float) override;

	//The fight function calculates the total damage output of the enemy that is about to attack and then calls the take damage function with that value as its argument
	void fight(Character&, int attack) override;

	//Raises the enemy's defense by 20
	void defend();

	Enemy();

	Enemy(const char* name, Attack otherlistofattacks[3],aie::Texture*, float health, float def, float str, int minAcc, int maxAcc);
	bool operator <= (Enemy rhs);
	bool operator != (Enemy rhs);
	bool operator == (Enemy rhs);
	aie::Texture* enemyTexture;
	enum current{idle,attacking,hurt,defending,blocked};
	current enemystate;
	void draw(aie::Renderer2D*, int timer, aie::Font*font,int choice);
	void drawtext(aie::Renderer2D*,aie::Font*,int choice);
	const Enemy & Enemy::operator=(Character & otherenemy)
	{
		this->mHealth = otherenemy.getHealth();
		return *this;
	}
};

```

Hero.cpp

```c++

#include "Hero.h"
#include<iostream>
#include <time.h>

void Hero::takeDamage(float damageTaken)
{
	if (playerstate == Defending)
	{
		mDefense = mDefense + 30;
		damageTaken = damageTaken - mDefense;
		mDefense -= 30;
	}
	else
	{
		damageTaken = damageTaken - mDefense;
	}
	

	//checks if the total damage output is less than or equal to zero if so hero recieves no damage
	if (damageTaken <= 0)
	{

		playerstate = blocked;
	}

	if (mHealth > 0)
	{
		mHealth = mHealth - damageTaken;
	}
}

void Hero::fight(Character&foe, int attack)
{
	float damageTaken;

	srand(time(NULL));

	//Creates a random value used to measure accuracy
	int Accuracy_Value = 40;//rand() % 100;

	//if the random accuracy value is less than the min required to land a hit no damage is dealt
	if (Accuracy_Value < mAccuracy.min)
	{
		playerstate = missed;
		listofattacks[attack].usage--;
	}

	//if the random accuracy value is more than the min required to land a hit and less than the maximum value required base damage is dealt
	else if (Accuracy_Value > mAccuracy.min && Accuracy_Value < mAccuracy.max)
	{
		damageTaken = listofattacks[attack].mDamage + (listofattacks[attack].mDamage * mStrength);
		listofattacks[attack].usage--;
		foe.takeDamage(damageTaken);
	}

	//if the random accuracy value is more than the max value required to land a hit the player's damage is doubled
	else if (Accuracy_Value > mAccuracy.max)
	{
		damageTaken = (listofattacks[attack].mDamage + (listofattacks[attack].mDamage * mStrength) * 2);
		listofattacks[attack].usage--;
		foe.takeDamage(damageTaken);
	}
}

void Hero::viewStats()
{
	std::cout << name << "'s stats" << std::endl;
	std::cout << "Health: " << mHealth << std::endl;
	std::cout << "Defense: " << mDefense << std::endl;
	std::cout << "Strength: " << mStrength << std::endl;
	std::cout << "Accuracy: " << mAccuracy.min << " - " << mAccuracy.max << std::endl;
}

void Hero::defend()
{
	int protection = 20;
	mDefense = mDefense + protection;
}

Hero::Hero()
{
}

//Takes the choice variable and uses it to access an index in the armorbag and then add the stats to the current stats
void Hero::equipArmor(int choice)
{
	mArmor = armorBag.at(choice);
	mDefense = mDefense + mArmor.defenseBoost;
	mHealth = mHealth + mArmor.health_Value;
	mStrength = mStrength + mArmor.strength_Value;
}

//removes current armor stats by subtracting the values
void Hero::unequipArmor()
{
	mDefense = mDefense - mArmor.defenseBoost;
	mHealth = mHealth - mArmor.health_Value;
	mStrength = mStrength - mArmor.strength_Value;
}

void Hero::buy_Attack(Shop& store, int choice)
{
	AttackItem item_Bought = store.sellattack(choice);
	mGold = mGold - item_Bought.mCost;
	attackBag.push_back(item_Bought.newattack);
}
//choice 1 is the item they want to equip choice two is what item are they replacing
void Hero::equipAttack(int choice1, int choice2)
{
	Attack* temp = new Attack;
	*temp = listofattacks[choice2];
	listofattacks[choice2] = attackBag.at(choice1);
	attackBag.at(choice1) = *temp;
	delete temp;
}

void Hero::unequipAttack(int choice)
{
	attackBag.push_back(listofattacks[choice]);
	Attack*ptr = new Attack;
	listofattacks[choice] = *ptr;
	delete ptr;
}

//needs to be looked at
void Hero::initalizeHero()
{
	mGold = 0;
	mHealth = 100;
	mDefense = 5;
	mStrength = .05f;
	mAccuracy.min = 30;
	mAccuracy.max = 90;
	mArmor.defenseBoost = 0;
	mArmor.health_Value = 0;
	mArmor.strength_Value = 0;
	mArmor.name = "none";
	Attack starter1("Flail -5hp", 5, 10);
	Attack starter2("Quick Attack -10hp", 10, 5);
	Attack starter3("Fury Rush -30hp", 30, 2);
	listofattacks[0] = starter1;
	listofattacks[1] = starter2;
	listofattacks[2] = starter3;
	charTexture = corruptedhero;
}

void Hero::AssignStartingPoints(int op)

{

	switch (op)

	{

	case (0):

	{

		return;

	}



	case (1):

	{

		healthLVL++;



		if (healthLVL == 1)

		{

			mHealth = 150;

		}



		if (healthLVL == 2)

		{

			mHealth = 200;

		}



		break;

	}



	case (2):

	{

		defenseLVL++;



		if (defenseLVL == 1)

		{

			mDefense = 10;

		}



		if (defenseLVL == 2)

		{

			mDefense = 15;

		}



		break;

	}



	case (3):

	{



		accLVL++;



		if (accLVL == 1)

		{

			mAccuracy.min = 26;

			mAccuracy.max = 88;

		}



		if (accLVL == 2)

		{

			mAccuracy.min = 22;

			mAccuracy.max = 86;

		}



		break;





	}



	case (4):

	{

		strengthLVL++;



		if (strengthLVL == 1)

		{

			mStrength = .10f;

		}



		if (strengthLVL == 2)

		{

			mStrength = .15f;

		}



		break;

	}

	}

}
bool Hero::upgrade(int pchoice)
{
	switch (pchoice)
	{
		case(1):
		{
			if (healthLVL == 5)
				return false;
			else
			mHealth += 100;
			mGold -= 500;
		}
		case (2):
		{
			if (defenseLVL == 5)
				return false;
			else
			mDefense += 5;
			mGold -= 500;
		}
		case(3):
		{
			if (strengthLVL == 5)
				return false;
			else
			mStrength += .05;
			mGold -= 500;
		}
		case(4):
		{
			if (accLVL == 5)
				return false;
			else
			mAccuracy.max -= 2;
			mAccuracy.min -= 4;
			mGold -= 500;
		}
	}
	return true;
}

int Hero::viewgold()
{
	return mGold;
}

const char * Hero::getAttackName(int num)
{
	const char* ptr;
	switch(num)
	{
		case 0:
		{
			return ptr = listofattacks[0].name; 
		}
		case 1:
		{
			return ptr = listofattacks[1].name;
		}
		case 2:
		{
			return ptr = listofattacks[2].name;
		}
	}
}

std::string Hero::getName()
{
	return name;
}

//Can't initialize values in constructor. A possible solution would be to copy the argument list into initialize hero function and ask for name in assign skill point function
//Hero::Hero()
//{
//	//mHealth = 100;
//	//mDefense = 5;
//	//mStrength = .05f;
//	//mAccuracy.min = 30;
//	//mAccuracy.max = 90;
//}

//calls the sell function for the store to remove the item from its inventory and then adds it to to the players inventory
void Hero::buy_Armor(Shop& store, int choice)
{
	DefenseItem item_Bought = store.selldefense(choice);
	mGold = mGold - item_Bought.mCost;
	armorBag.push_back(item_Bought.suit);
}

void Hero::drawtext(aie::Renderer2D *renderer, aie::Font*font,int choice)
{
	switch (playerstate)
	{
	case Attacking:
	{
		renderer->drawText(font, "You used", 300, 100, 100);
		renderer->drawText(font, listofattacks[choice].name, 400, 100, 100);
		break;
	}
	case Defending:
	{
		renderer->drawText(font, "You raised your gaurd!", 300, 100, 100);
		break;
	}
	case blocked:
	{
		renderer->drawText(font, "You blocked their attack!", 300, 100, 100);
		break;
	}
	case victory:
	{
		renderer->drawText(font, "You destroyed them!", 300, 100, 100);
		break;
	}
	case missed:
	{
		renderer->drawText(font, "You missed!", 300, 100, 100);
		break;
	}

	}
}

void Hero::drawsprite(aie::Renderer2D * renderer, int timer, aie::Font * font)
{
}

void Hero::draw(aie::Renderer2D*renderer, int timer, aie::Font* font,int choice)
{
	renderer->setUVRect(0.f, 0.f, 1, 1);
	renderer->drawSprite(tower, 600, 450, 727, 474);

	renderer->drawSprite(hero, 500, 300, 114, 165);


	drawtext(renderer, font,choice);
	drawsprite(renderer, timer, font);
	//, 300, 100, 100);

}

void Hero::revive()
{
	mHealth += 150;
}

void Hero::reward()
{
	mGold += 500;
}

Attack Hero::getAttacks(int choice)
{
	return listofattacks[choice];
}


```

Hero.h

```c++

#pragma once
#include "Character.h"
#include "Enemy.h"
#include"item.h"
#include "defenseitem.h"
#include "attackitem.h"
#include <vector>
#include "armor.h"
#include "Shop.h"
#include "list.h"

class Hero : public Character
{
private:
	//mGold is the total amount of money the player has accumulated 
	int mGold;
	Armor mArmor;
	int healthLVL = 0;
	int defenseLVL = 0;
	int accLVL = 0;
	int strengthLVL = 0;
public:
	//The player has two lists that store their previously bought attacks and armor for later use
	std::vector<Armor> armorBag;
	std::vector<Attack> attackBag;
	//Used to switch the state of the player to update the options in the user interface
	enum current {Attacking,Defending,stats,blocked,victory,missed};
	current playerstate;

	//Used to draw text and sprites to the screen.
	void drawtext(aie::Renderer2D*,aie::Font*,int);
	void drawsprite(aie::Renderer2D*renderer,int timer,aie::Font* font);
	void draw(aie::Renderer2D*renderer, int timer, aie::Font* font,int choice = 0);
	//If the player has died, this function is used to decrement their gold by 500 and allow them to play again.
	void revive();
	//If the player has won a battle, this function is used to add to their gold by 500 and allow them to play again.
	void reward();
	Attack getAttacks(int i);

	//The takeDamage function is called in the fight function and is only used to 
	//decrement the enemy's health
	void takeDamage(float) override;

	//The fight function calculates the total damage output of the enemy that is about to attack and then calls the take damage function with that value as its argument
	void fight(Character&, int attack) override;

	//Prints the player's current statistics (accuracy, health, strength, defense) to the window
	void viewStats();
	
	//Increases the player's defense by 20
	void defend();

	Hero();

	//Takes a defense item from the shop, removes it, places it in the players armorbag list, and decrements their gold value by the cost of the item 
	void buy_Armor(Shop& store, int choice);

	//Allows the player to choose which armor to use or remove
	void equipArmor(int);
	void unequipArmor();

	//Takes an attack item from the shop, removes it, places it in the players attackbag list, and decrements their gold value by the cost of the item 
	void buy_Attack(Shop& store, int choice);

	//Allows the player to choose which attack to use or remove
	void equipAttack(int choice1, int choice2);
	void unequipAttack(int);
	
	//Initializes hero with base stats
	void initalizeHero();
	void AssignStartingPoints(int op);

	bool upgrade(int pchoice);

	int viewgold();
	const char* getAttackName(int num);
	
	aie::Texture*       tower = new aie::Texture("./textures/tower.png");
	aie::Texture*       hero = new aie::Texture("./textures/HeroSprites/Hero1Back.png");
	aie::Texture*       corruptedhero = new aie::Texture("./textures/HeroSprites/Hero1Front.png");

	std::string getName();
};

```

newGame.cpp

```c++

#include "newGame.h"

newGameClass::newGameClass()
{
}

void newGameClass::draw(aie::Renderer2D* renderer, int timer, aie::Font* font)
{
	renderer->drawSprite(startTexture, 600, 400, 736, 336);
	renderer->drawSprite(spriteTexture, 600, 295, 97, 129);
	drawText(renderer, font);
}

void newGameClass::drawText(aie::Renderer2D* renderer, aie::Font* font)
{
	renderer->drawText(font, speak(talknum), 220, 200, 0);

	if (count == 0)
	{
		renderer->drawText(font, "2 Items left to take.", 220, 100, 0);
	}

	if (count == 1)
	{
		renderer->drawText(font, "1 item left to take.", 220, 100, 0);
	}
}

void newGameClass::refresh()
{
	count = 0;
	startstate = talk;
	talknum = 1;
}

const char * newGameClass::speak(int num)
{
	const char*say;
	switch (num)
	{
	case 1:
	{
		return say = "Algernon: Looks like we've finally made it to the tower captain!";
	}
	case 2:
	{
		return say = "Algernon: Aargh! I guess I may have taken more damage than I thought huh?";
	}
	case 3:
	{
		return say = "Algernon: I don't think I'll be able to make it up the tower with you captain. Not in this condition.";
	}
	case 4:
	{
		return say = "Algernon: Here, take something of mine to aid you on your journey. Just leave something for me okay?";
	}
	case 5:
	{
		return say = "Algernon: There you go. Ill keep the rest to defend myself. Good luck captain!";
	}
	}
}

Hero newGameClass::StartGame(int& state,Hero*&Player)
{
	switch (startstate)
	{

		case talk:
		{
			if (ImGui::Button("Continue", ImVec2(200, 100)))
			{
				talknum++;
				break;
			}
			if (talknum == 4)
			{
				startstate = assignpoints;
				break;
			}
			break;
		}
		case assignpoints:
		{
			if (count != 2)
			{
				if (ImGui::Button("Take Nothing", ImVec2(200, 100)))
				{
					Player->AssignStartingPoints(0);
					count++;
				}

				if (ImGui::Button("Take Health Potion", ImVec2(200, 100)))
				{
					Player->AssignStartingPoints(1);
					count++;
				}

				if (ImGui::Button("Take Armor Piece", ImVec2(200, 100)))
				{
					Player->AssignStartingPoints(2);
					count++;
				}

				if (ImGui::Button("Take Accuracy Elixer", ImVec2(200, 100)))
				{
					Player->AssignStartingPoints(3);
					count++;
				}

				if (ImGui::Button("Take Strength Elixer", ImVec2(200, 100)))
				{
					Player->AssignStartingPoints(4);
					count++;
				}
				break;
			}
			else if(count == 2)
			{
				state = 2;
			}
		}
	}
	
	return *Player;
}


```

newGame.h

```c++

#pragma once
#include <imgui.h>
#include "Hero.h"

class newGameClass
{
private:
	int count = 0;
public:
	newGameClass();

	void draw(aie::Renderer2D* renderer, int timer, aie::Font* font);

	void drawText(aie::Renderer2D* renderer, aie::Font* font);
	void refresh();
	enum current{talk,assignpoints,end};
	current startstate = talk;
	int talknum=1;
	const char* speak(int);
	aie::Texture* startTexture = new aie::Texture("./textures/newgame.png");
	aie::Texture* spriteTexture = new aie::Texture("./textures/newgamesprite.png");
	Hero StartGame(int&,Hero*&);
};

```