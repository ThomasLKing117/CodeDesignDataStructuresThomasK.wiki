# Dynamic Array

|Thomas King				|
|-----------				|
|Matthew Williamson			|
|s188036					|
|Code Design Data Structures|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Dynamic Array

- **Problem Statement:** Create a templated Dynamic Array

- **Problem Specifications:** The Dynamic Array should multiply in size once the user inserts something beyond the current size of the array

### I. 2 Input Information

N/A

### I. 3 Output Information

- Displays value of chosen index

### I. 4 User Interface Information

- Press Enter

## II. Design

### II. 1 System Architecture

|Templated`<T>` Class DynamicArray
|-|
|- `<T>` * data
|- allocatedSpace
|- usedSpace
|+ DynamicArray()
|+ void CreateArray(int initialSize)
|+ void InsertLast(`<T>`)
|+ void DeleteLast()
|+ `<T>` getData(`<T>`)

|int main()
|-|

### II. 2 User Interface

![User Interface](https://i.imgur.com/LVKZjKh.gif)

### II. 3 Object Information

- Templated`<T>` Class
	- **Name:** DynamicArray
	- **Description:** It is a templated class that stores values and is on run time expandable array
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** data
			- **Description:** The pointer is the array
			- **Type:** `<T>`*
			- **Range:** any value of the specified type
		- **Name:** allocatedSpace
			- **Description:**
			- **Type:** int
			- **Range:** any integer value
		- **Name:** usedSpace
			- **Description:**
			- **Type:** int
			- **Range:** any integer value
	- **Class Operations:**
		- **prototype:** DynamicArray()
			- **Description:** Default Constructor
			- **Pre-Conditions:**
				- DynamicArray created
			- **Post-Conditions:**
				- N/A
			- **Visibility:** Public
		- **prototype:** void CreateArray(int initialSize)
			- **Description:** This sets the starting size of the array
			- **Pre-Conditions:**
				- Dynamic Array created
			- **Post-Conditions:**
				- sets size
			- **Visibility:** Public
		- **prototype:** void InsertLast(`T`)
			- **Description:** inserts value last
			- **Pre-Conditions:**
				- Dynamic Array created
			- **Post-Conditions:**
				- inserts the value last in the array
			- **Visibility:** Public
		- **prototype:** void DeleteLast()
			- **Description:** Deletes the last value in the array
			- **Pre-Conditions:**
				- Dynamic Array with values inserted
			- **Post-Conditions:**
				- Deletes the last value
			- **Visibility:** Public
		- **prototype:** `T` getData(`T`)
			- **Description:** returnsthe value of the specified index
			- **Pre-Conditions:**
				- Dynamic Array created with values
			- **Post-Conditions:**
				- returns the value of the index
			- **Visibility:** Public



## III. Source Code

Array.h

```c++

#pragma once

//templated class to make dynamic array
template <typename T>
class DynamicArray
{
private:
	//pointer for dynamic array
	T* data;

	//size of the array
	int allocatedSpace;

	//the amount of indexs' being used
	int usedSpace;
public:
	//constructor for dynamic array
	DynamicArray();

	//creates an array and sets the length of the array
	void CreateArray(int initialSize);

	//inserts a type into the next index of last index used
	void InsertLast(T);

	//removes the last index
	void DeleteLast();

	//retrieves the data from the chosen index
	T getData(T);
};

template<typename T>
DynamicArray<T>::DynamicArray()
{
}

template<typename T>
void DynamicArray<T>::CreateArray(int initialSize)
{
	//sets the array size and initializes the array
	data = new T[initialSize];
	allocatedSpace = initialSize;
	usedSpace = 0;
}

template<typename T>
void DynamicArray<T>::InsertLast(T newdata)
{
	//checks to see if the array is full
	if (usedSpace == allocatedSpace)
	{
		//extends the amount of usable space by a multiple of 2
		allocatedSpace *= 2;

		//creates another temporary Dynamic Array and sets its length to the multiplied length
		DynamicArray<T>* test = new DynamicArray<T>[allocatedSpace];
		test->CreateArray(allocatedSpace);

		//copies the old array into the temporary array and delets the old
		for (int i = 0; i < usedSpace; i++)
		{
			test->data[i] = data[i];
		}
		delete data;

		//copies the temporary array into the new array then deltes the temporary array
		data = new T[allocatedSpace];

		for (int i = 0; i < usedSpace; i++)
		{
			data[i] = test->data[i];
		}
		delete test;

		//sets the next index to the inputed value and moves to the nex index
		data[usedSpace] = newdata;
		usedSpace += 1;

		return;
	}

	//sets the next index to the inputed value and moves to the nex index
	data[usedSpace] = newdata;
	usedSpace += 1;
}

template<typename T>
void DynamicArray<T>::DeleteLast()
{
	//removes the last spot used in the array
	usedSpace -= 1;
}

template<typename T>
inline T DynamicArray<T>::getData(T index)
{
	//returns the value in the specified index
	return data[index];
}

```

main.cpp

```c++

#include <iostream>
#include "Array.h"

int main()
{
	//makes dynamic array
	DynamicArray<int> MyArray;

	//creates the array with the specified space
	MyArray.CreateArray(5);

	//Insert a value in the back of the array
	MyArray.InsertLast(1);

	//Insert a value in the back of the array
	MyArray.InsertLast(2);

	//Insert a value in the back of the array
	MyArray.InsertLast(3);

	//Insert a value in the back of the array
	MyArray.InsertLast(4);

	//Insert a value in the back of the array
	MyArray.InsertLast(5);

	//Insert a value in the back of the array
	MyArray.InsertLast(6);	

	//Insert a value in the back of the array
	MyArray.InsertLast(7);

	//Insert a value in the back of the array
	MyArray.InsertLast(8);

	//Insert a value in the back of the array
	MyArray.InsertLast(9);

	//Insert a value in the back of the array
	MyArray.InsertLast(10);

	//Insert a value in the back of the array
	MyArray.InsertLast(11);

	//Insert a value in the back of the array
	MyArray.InsertLast(12);

	//deltes the value in the last used index of the array
	MyArray.DeleteLast();

	//print out the value in the 5th index of the array
	std::cout << MyArray.getData(5) << std::endl;

	system("pause");

	return 0;
}

```