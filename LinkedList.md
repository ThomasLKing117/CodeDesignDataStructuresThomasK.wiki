# Linked List

|Thomas King                |
|-----------                |
|Matthew Williamson         |
|s188036                    |
|Code Design Data Structures|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Linked List

- **Problem Statement:** You are tasked with creating a Linked List class, complete with Iterators.

- **Problem Specifications:** The class must implement a Linked List and support the following methods. 

    -  pushfront(value) - add a new value to the front of the list
    - pushBack(value) - add a new value to the end of the list
    - insert(iterator, value) - add a new value one-past the specified iterator   location
    - begin() - return an iterator to the first element
    - end() - return an iterator to a null element
    - first() - return the first elements by value, assert if no elements
    - last() - return the last elements by value, asset if no elements
    - count() - return how many elements exists in the list
    - erase(iterator) - remove an element by its iterator
    - remove(value) - remove all elements with matching value
    - popBack() - remove the last element
    - popFront() - remove the first element
    - empty() - return a Boolean, true if the list is empty, false otherwise
    - clear() - remove all elements from the list

### I. 2 Input Information

N/A

### I. 3 Output Information

- The console will display 7 numbers, those numbers being 0, 5, 3, 1, 2, 4, 117.

- Next the console will remove the 117, after that it will place the 117 at the start of the numbers.

### I. 4 User Interface Information

- The user only has to press enter.

## II. Design

### II. 1 System Architecture

|Templated`<Type>` struct nodeType
|-|
|`Type` info;
|nodeType`<Type>` *

|Templated`<Type>` Class Iterator
|-|
|- nodeType `<Type>`
|+ Iterator()
|+ Iterator(nodeType`<Type>` *)
|+ Type operator *()
|+ Iterator`<Type>` operator ++()
|+ bool operator ==(const Iterator`<Type>`&) const
|+ bool operator !=(const Iterator`<Type>`&) const

|Templated`<Type>` Class LinkedList
|-|
|- void copyList(const LinkedList`<Type>`&)
|# int mCount
|# nodeType`<Type>` *
|# nodeType`<Type>` *
|+ const LinkedList`<Type>`& operator =(const LinkedList`<Type>`&)
|+ void initalizeList()
|+ bool isEmptyList() const
|+ void print() const
|+ int length() const
|+ void destroyList()
|+ Type front() const
|+ Type back() const
|+ virtual bool search(const `Type`&) const = 0
|+ virtual void insertFirst(const `Type`&) = 0
|+ virtual void insertLast(const `Type`&) = 0
|+ virtual void deleteNode(const `Type`&) = 0
|+ Iterator`<Type>` begin()
|+ Iterator`<Type>` end()
|+ LinkedList()
|+ LinkedList(const LinkedList`<Type>`&)
|+ ~LinkedList()

|Templated`<Type>` Class Unordered Linked List : LinkedList
|-|
|+ bool search(const `Type`&) const override
|+ void insertFirst(const `Type`&) override
|+ void insertLast(const `Type`&) override
|+ void deleteNode(const `Type`&) override

|int main()
|-|

### II. 2 User Interface

![User Interface](https://media.giphy.com/media/39mapF1SmzkOr8fNKS/giphy.gif)

### II. 3 Object Information

- Struct Templated
	- **Name:** nodeType
	- **Description:** Templated Node
	- **Struct Attributes:**
		- **Name:** info
			- **Description:** Holds the data of a node
			- **Type:** Template
			- **Range:** Any Template value
			
		- **Name:** nodeType<Type> *next
			- **Description:** Is the current nodes next
			- **Type:** Template
			- **Range:** Its self +1

- Class Templated
	- **Name:** Iterator
	- **Description:** This is the Linked List Iterator
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** nodeType`<Type>` *current
			- **Description:** The current node
			- **Type:** nodeType
			- **Range:** The chosen node
	- **Class Operations:**
		- **prototype:** Iterator()
			- **Description:** Default constructor
			- **Pre-Conditions:**
                - Iterator is created
			- **Post-Conditions:**
                - The Iterator is pointing at a node
			- **Visibility:** Public
		- **prototype:** Iterator(nodeType`<Type>`*)
			- **Description:** Default constructor taking argument of nodeType
			- **Pre-Conditions:**
                - Iterator is created
			- **Post-Conditions:**
                - The Iterator is pointing at a specific node 
			- **Visibility:** Public
        - **prototype:** `Type` operator *();
			- **Description:** Pointer overload
			- **Pre-Conditions:**
                - Iterator created
			- **Post-Conditions:**
                - Points at Iterator
			- **Visibility:** Public
		- **prototype:** Iterator`<Type>` operator ++()
			- **Description:** Incrementaion overload
			- **Pre-Conditions:**
                - Iterator created
			- **Post-Conditions:**
                - Increments Iterator
			- **Visibility:** Public
			
		- **prototype:** bool operator ==(const Iterator`<Type>`&) const
			- **Description:** equal overload
			- **Pre-Conditions:**
                - Iterator created
			- **Post-Conditions:**
                - compares Iterator for eqaulity
			- **Visibility:** Public
		- **prototype:** bool operator !=(const Iterator`<Type>`&) const;
			- **Description:** not equal overload
			- **Pre-Conditions:**
                - Iterator created
			- **Post-Conditions:**
                - compares Iterator for ineqaulity
			- **Visibility:** Public
- Class Templated
	- **Name:** Linked List
	- **Description:** A templated list
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** int mCount
			- **Description** tell how many nodes are in the list
			- **Type:** integer
			- **Range:** Any interger value
        - - **Name:** nodeType`<Type>` *first
			- **Description** The first node in the list
			- **Type:** nodeType
			- **Range:** Any nodeType
        - **Name:** nodeType`<Type>` *last
			- **Description** The last node in the list
			- **Type:** nodeType
			- **Range:** Any nodeType
	- **Class Operations:**
		- **prototype:** void copyList(const LinkedList`<Type>`&)
			- **Description:**copies list to another list
			- **Pre-Conditions:**
                - other list exist
			- **Post-Conditions:**
                - other list now has copyed lists' nodes
			- **Visibility:** Private
        - **prototype:** const LinkedList`<Type>`& operator = (const LinkedList`<Type>`&)
			- **Description:** assigns list values to another list **(used for copy method)**
			- **Pre-Conditions:**
                - other list exist
			- **Post-Conditions:**
                - list is now assigned the other list
			- **Visibility:** Public
        - **prototype:** void initializeList()
			- **Description:** Initilalizes the list
			- **Pre-Conditions:**
                - list is created
			- **Post-Conditions:**
                - first and last are set to null and mCount to 0
			- **Visibility:** Public
        - **prototype:** bool isEmptyList() const
			- **Description:** checks to see if the list is empty
			- **Pre-Conditions:**
                - List is created
			- **Post-Conditions:**
                - returns true id the list is empty
			- **Visibility:** Public
        - **prototype:** void print() const
			- **Description:** prints list nodes info to console
			- **Pre-Conditions:**
                - List is created with nodes
			- **Post-Conditions:**
                - values on console
			- **Visibility:** Public
        - **prototype:** int length() const
			- **Description:** check the length of the list
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - returns integer value of number of list nodes
			- **Visibility:** Public
        - **prototype:** void destroyList()
			- **Description:** deletes the list
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - List deleted
			- **Visibility:** Public
        - **prototype:** `Type` front() const
			- **Description:** returns the first node
			- **Pre-Conditions:**
                - List is created
			- **Post-Conditions:**
                - returns the first node
			- **Visibility:** Public
        - **prototype:** `Type` back() const
			- **Description:** returns the last node
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - returns last node
			- **Visibility:** Public
        - **prototype:** virtual bool search(const `Type`&) const = 0
			- **Description:** searches for a specific node
			- **Pre-Conditions:**
                - Nodes in a unorderedLinkedList created
			- **Post-Conditions:**
                - returns true if node is found
			- **Visibility:** Public
        - **prototype:** virtual void insertFirst(const `Type`&) = 0
			- **Description:** puts a node in first position of list
			- **Pre-Conditions:**
                - unorderedLinkedList created
			- **Post-Conditions:**
                - puts node in first position
			- **Visibility:** Public
        - **prototype:** virtual void insertLast(const `Type`&) = 0
			- **Description:** puts a node in last position of list
			- **Pre-Conditions:**
			- unorderedLinkedList created
			- **Post-Conditions:**
                - puts node in last position
			- **Visibility:** Public
		 
        - **prototype:** virtual void deleteNode(const `Type`&) = 0
			- **Description:** deletes chosen node
			- **Pre-Conditions:**
                - Nodes in a unorderedLinkedList created
			- **Post-Conditions:**
                - delets selected node
			- **Visibility:** Public
        - **prototype:** Iterator`<Type>` begin()
			- **Description:** shows start to end of the list
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - shows full list
			- **Visibility:** Public
        - **prototype:** Iterator`<Type>` end()
			- **Description:** only shows the end of the list
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - show end of list
			- **Visibility:** Public
        - **prototype:** LinkedList()
			- **Description:** Default constructor
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - N/A
			- **Visibility:** Public
        - **prototype:** LinkedList(const LinkedList`<Type>`&)
			- **Description:** Constructor with argument
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
			- List created with other list values
			- **Visibility:** Public
        - **prototype:** ~LinkedList()
			- **Description:** Destructor
			- **Pre-Conditions:**
                - List created
			- **Post-Conditions:**
                - N/A
			- **Visibility:** Public
- Class Templated
	- **Name:** Unordered Linked List
	- **Description:** Defines virtual methods but still a templated list
	- **Base Class:** LinkedList
	- **Class Operations:**
		- **prototype:** bool search(const `Type`&) const override
			- **Description:** searches for a specific node
			- **Pre-Conditions:**
                - Nodes in a unorderedLinkedList created
			- **Post-Conditions:**
                - returns true if node is found
			- **Visibility:**  Public
        - **prototype:** virtual void insertFirst(const `Type`&) override
			- **Description:** puts a node in first position of list
			- **Pre-Conditions:**
                - unorderedLinkedList created
			- **Post-Conditions:**
                - puts node in first position
			- **Visibility:**  Public
			
        - **prototype:** virtual void insertLast(const `Type`&) override
			- **Description:** puts a node in last position of list
			- **Pre-Conditions:**
                - unorderedLinkedList created
			- **Post-Conditions:**
                - puts node in last position
			- **Visibility:**  Public
        - **prototype:** virtual void deleteNode(const `Type`&) override
			- **Description:** deletes chosen node
			- **Pre-Conditions:**
                - Nodes in a unorderedLinkedList created
			- **Post-Conditions:**
                - delets selected node
			- **Visibility:**  Public

## III. Source Code

NodeType.h

```c++

#pragma once

template <typename Type>
struct nodeType
{
	Type info;
	nodeType<Type> *next;
};

```

Iterator.h

```c++

#pragma once
#include "NodeType.h"

template <typename Type>
class Iterator
{
private:
	nodeType<Type> *current;
public:
	Iterator();
	Iterator(nodeType<Type>*);
	Type operator *();
	Iterator<Type> operator ++();
	bool operator ==(const Iterator<Type>&) const;
	bool operator !=(const Iterator<Type>&) const;
};

template<typename Type>
Iterator<Type>::Iterator()
{
	current = nullptr;
}

template<typename Type>
Iterator<Type>::Iterator(nodeType<Type>* reference)
{
	current = reference;
}

template<typename Type>
Type Iterator<Type>::operator*()
{
	return this->current->info;
}

template<typename Type>
Iterator<Type> Iterator<Type>::operator++()
{
	current = current->next;
	return *this;
}

template<typename Type>
bool Iterator<Type>::operator==(const Iterator<Type>& other) const
{
	return this->current == other.current;
}

template<typename Type>
bool Iterator<Type>::operator!=(const Iterator<Type>& other) const
{
	return this->current != other.current;
}

```

LinkedListType.h

```c++

#pragma once
#include <iostream>
#include "Iterator.h"

template <typename Type>
class LinkedList
{
private:
	void copyList(const LinkedList<Type>&);
protected:
	int mCount;
	nodeType<Type> *first;
	nodeType<Type> *last;
public:
	const LinkedList<Type>& operator =(const LinkedList<Type>&);
	void initalizeList();
	bool isEmptyList() const;
	void print() const;
	int length() const;
	void destroyList();
	Type front() const;
	Type back() const;
	virtual	bool search(const Type&) const = 0;
	virtual void insertFirst(const Type&) = 0;
	virtual void insertLast(const Type&) = 0;
	virtual void deleteNode(const Type&) = 0;
	Iterator<Type> begin();
	Iterator<Type> end();
	LinkedList();
	LinkedList(const LinkedList<Type>&);
	~LinkedList();
};

template<typename Type>
void LinkedList<Type>::copyList(const LinkedList<Type>& copy)
{
	this->destroyList();
	nodeType<Type>* test = (copy.first);
	for (int i = 0; i < copy.mCount; i++)
	{
		this->insertLast(test->info);
		test = test->next;
	}
}

template<typename Type>
const LinkedList<Type>& LinkedList<Type>::operator=(const LinkedList<Type>& assign)
{
	this->copyList(assign);
	return *this;
}

template<typename Type>
void LinkedList<Type>::initalizeList()
{
	mCount = 0;
	first = nullptr;
	last = nullptr;
}

template<typename Type>
bool LinkedList<Type>::isEmptyList() const
{
	if (first == nullptr)
	{
		return true;
	}
	return false;
}

template<typename Type>
void LinkedList<Type>::print() const
{
	nodeType<Type>* Iterate;
	Iterate = this->first;
	for (int i = 0; i < mCount; i++)
	{
		std::cout << Iterate->info << " ";
		Iterate = Iterate->next;
	}
	std::cout << "\n";
	system("pause");
	system("cls");
}

template<typename Type>
int LinkedList<Type>::length() const
{
	return mCount;
}

template<typename Type>
void LinkedList<Type>::destroyList()
{
	nodeType<Type>* test = new nodeType<Type>;
	int temp = mCount;
	for (int i = 0; i < temp; i++)
	{
		test = this->first;
		if (mCount == 1)
		{
			delete first;
			initalizeList();
			return;
		}
		else
		{
			first = first->next;
			delete test;
			mCount--;
		}
	}
}

template<typename Type>
Type LinkedList<Type>::front() const
{
	return first->info;
}

template<typename Type>
Type LinkedList<Type>::back() const
{
	return last->info;
}

template<typename Type>
Iterator<Type> LinkedList<Type>::begin()
{
	return Iterator<Type>(first);
}

template<typename Type>
Iterator<Type> LinkedList<Type>::end()
{
	return Iterator<Type>(nullptr);
}

template<typename Type>
LinkedList<Type>::LinkedList()
{
	initalizeList();
}

template<typename Type>
LinkedList<Type>::LinkedList(const LinkedList<Type>& item)
{
	this->first = new nodeType<Type>;
	nodeType<Type>* test = (item.first);
	nodeType<Type>* copy = (this->first);

	for (int i = 0; i < item.mCount; i++)
	{
		copy->info = test->info;
		this->mCount++;
		if (i == (item.mCount - 1))
		{
			break;
		}
		copy->next = new nodeType<Type>;
		copy = copy->next;
		test = test->next;
	}
	last = test;
	test->next = nullptr;
}

template<typename Type>
LinkedList<Type>::~LinkedList()
{
	destroyList();
}

```

UnorderedLinkedList.h

```c++

#pragma once
#include "LinkedListType.h"

template <typename Type>
class UnorderedLinkedList : public LinkedList<Type>
{
public:
	bool search(const Type&) const override;
	void insertFirst(const Type&) override;
	void insertLast(const Type&) override;
	void deleteNode(const Type&) override;
};

template <typename Type>
bool UnorderedLinkedList<Type>::search(const Type& item) const
{
	nodeType<Type>* test;
	test = this->first;
	for (int i = 0; i < this->mCount; i++)
	{
		if (test->info == item)
		{
			return true;
		}
		if (test->info != item)
		{
			test = test->next;
		}
	}
	return false;
}

template <typename Type>
void UnorderedLinkedList<Type>::insertFirst(const Type& item)
{
	nodeType<Type>* test = new nodeType<Type>;
	test->info = item;

	if (this->isEmptyList())
	{
		this->first = test;
		this->last = test;
		test->next = nullptr;
		this->mCount++;
	}
	else
	{
		test->next = this->first;
		this->first = test;
		this->mCount++;
	}
}

template <typename Type>
void UnorderedLinkedList<Type>::insertLast(const Type& item)
{
	nodeType<Type>* test = new nodeType<Type>;
	test->info = item;

	if (this->isEmptyList())
	{
		this->first = test;
		this->last = test;
		this->mCount++;
	}
	else
	{
		this->last->next = test;
		this->last = test;
		test->next = nullptr;
		this->mCount++;
	}
}

template <typename Type>
void UnorderedLinkedList<Type>::deleteNode(const Type& item)
{
	nodeType<Type>* ptr;
	nodeType<Type>* trailptr;

	if (this->mCount == 1)
	{
		delete this->first;
		this->initalizeList();
		return;
	}

	ptr = this->first;
	trailptr = this->first;

	for (int i = 0; i < this->mCount; i++)
	{
		if (ptr->info == item)
		{
			this->first = this->first->next;
			delete ptr;
			this->mCount--;
			return;
		}

		if (ptr->info != item)
		{
			ptr = ptr->next;

			if (ptr == this->last)
			{
				this->last = trailptr;
				trailptr->next = nullptr;
				delete ptr;
				this->mCount--;
				return;
			}

			if (ptr->info == item)
			{
				trailptr->next = ptr->next;
				delete ptr;
				this->mCount--;
				return;
			}

			trailptr = trailptr->next;
		}
	}
}

```

main.cpp

```c++

#include "UnorderedLinkedList.h"

int main()
{
	//Start of Test Cases

	//Test Case 1
	{
		//Expected: Create new nodetType of type called N1
		//Result: A new nodeType of type is created
		nodeType<int>* N1 = new nodeType<int>;

		//Expected: Create new nodetType of type called N2
		//Result: A new nodeType of type is created
		nodeType<int>* N2 = new nodeType<int>;

		//Expected: Create new nodetType of type called N3
		//Result: A new nodeType of type is created called N1
		nodeType<int>* N3 = new nodeType<int>;

		//Expected: Give N1->info the value of 1
		//Result: N1->info is assigned the value of 1
		N1->info = 1;

		//Expected: Give N2->info the value of 2
		//Result: N2->info is assigned the value of 2
		N2->info = 2;

		//Expected: Give N3->info the value of 3
		//Result: N3->info is assigned the value of 3
		N3->info = 3;

		//Expected: Connect N1 to N2
		//Result: N1 is connected to N2
		N1->next = N2;

		//Expected: Connect N2 to N3
		//Result: N2 is connected to N3
		N2->next = N3;

		//Expected: Connect N3 to nullptr
		//Result: N3 is connected to nullptr
		N3->next = nullptr;

		//Expected: Create a Iterator of type called Iterate
		//Result: A new Iterator of type is created
		Iterator<int> Iterate(N1);

		//Expected: Create a for loop to increment the Iterator type for each node created
		//Result:  The for loop should run through 3 times for each nodeType
		for (int i = 0; i < 3; i++)
		{
			//Expected: Increment the Iterator Type
			//Result: The Iterator should go through each node
			++Iterate;
		}
	}

	//Test Case 2
	{
		//Expected: Create a new UnorderedLinkedList type called FirstList
		//Result: A new UnorderedLinkedList of type is created
		UnorderedLinkedList<int> FirstList;

		//Expected: insert 1 in the first position in the list
		//Result: 1 is now in the first position of the FirstList
		FirstList.insertFirst(1);

		//Expected: insert 2 in the last position in the list
		//Result: 2 is now in the last position of the FirstList
		FirstList.insertLast(2);

		//Expected: insert 3 in the first position in the list
		//Result: 3 is now in the first position of the FirstList
		FirstList.insertFirst(3);

		//Expected: insert 4 in the Last position in the list
		//Result: 4 is now in the Last position of the FirstList
		FirstList.insertLast(4);

		//Expected: insert 5 in the first position in the list
		//Result: 5 is now in the first position of the Firstlist
		FirstList.insertFirst(5);

		//Expected: Create a new UnorderedLinkedList type called SecondList
		//Result: A new UnorderedLinkedList of type is created
		UnorderedLinkedList<int> SecondList;

		//Expected: insert 6 in the Last position in the list
		//Result: 6 is now in the Last position of the Secondlist
		SecondList.insertLast(6);

		//Expected: insert a 7 in the first position in the list
		//Result: 7 is now in the first position of the SecondList
		SecondList.insertFirst(7);

		//Expected: insert 8 in the Last position in the list
		//Result: 8 is now in the Last position of the SecondList
		SecondList.insertLast(8);

		//Expected: insert a 9 in the first position in the list
		//Result: 9 is now in the first position of the SecondList
		SecondList.insertFirst(9);

		//Expected: insert 10 in the Last position in the list
		//Result: 10 is now in the Last position of the SecondList
		SecondList.insertLast(10);

		//Expected: Have the SecondList copy the FirstList
		//Result: The SecondList and FirstList are identical and can be changed seperatly
		SecondList = FirstList;

		//Expected: insert 6 in the Last position in the list
		//Result: 6 is now in the Last position of the SecondList
		SecondList.insertLast(6);

		//Expected: insert a 7 in the first position in the list
		//Result: 7 is now in the first position of the SecondList
		SecondList.insertFirst(7);

		//Expected: insert 8 in the Last position in the list
		//Result: 8 is now in the Last position of the SecondList
		SecondList.insertLast(8);

		//Expected: insert a 9 in the first position in the list
		//Result: 9 is now in the first position of the SecondList
		SecondList.insertFirst(9);

		//Expected: insert 10 in the Last position in the list
		//Result: 10 is now in the Last position of the SecondList
		SecondList.insertLast(10);

		//Expected: The isEmptyList method checks to see if the list is empty
		//Result: In this case it should return false
		SecondList.isEmptyList();

		//Expected: The destroyList method deletes all the nodes in a list
		//Result: Clears out the list
		SecondList.destroyList();

		//Expected: The isEmptyList method checks to see if the list is empty
		//Result: In this case it should return true
		SecondList.isEmptyList();

		//Expected: Create a new UnorderedLinkedList type called ThirdList
		//Result: A new UnorderedLinkedList of type is created
		UnorderedLinkedList<int> ThirdList;

		//Expected: Have the ThirdList copy the FirstList
		//Result: The ThirdList and FirstList are identical and can be changed seperatly
		ThirdList = FirstList;

		//Expected: insert a 0 in the first position in the list 
		//Result: 0 is now in the first position of the ThirdList
		ThirdList.insertFirst(0);

		//Expected: insert 117 in the Last position in the list 
		//Result: 117 is now in the Last position of the ThirdList
		ThirdList.insertLast(117);

		//Expected: The search method looks through the list for the argument passed through
		//Result: In this case it returns true
		ThirdList.search(117);

		//Expected: The print method prints the values of all the nodes in the lsit to the console
		//Result: All the node values are visible on the console
		ThirdList.print();

		//Expected: The deleteNode method seaches throught the list for the node its trying to delete then deletes that node
		//Result: The nodeType with the value 117 is now deleted
		ThirdList.deleteNode(117);

		//Expected: The search method looks through the list for the argument passed through
		//Result: In this case it returns false
		ThirdList.search(117);

		//Expected: The print method prints the values of all the nodes in the lsit to the console
		//Result: All the node values are visible on the console
		ThirdList.print();

		//Expected: insert a 117 in the first position in the list 
		//Result: 117 is now in the first position of the ThirdList
		ThirdList.insertFirst(117);

		//Expected: The search method looks through the List for the argument passed through
		//Result: In this case it returns true
		ThirdList.search(117);

		//Expected: The print method prints the values of all the nodes in the lsit to the console
		//Result: All the node values are visible on the console
		ThirdList.print();

		//Expected: The begin method retruns the Iterator
		//Result: In this case it returns the Iterator
		ThirdList.begin();

		//Expected: The front method returns the info of the first node in the list
		//Result: In this case it returns the value 117
		ThirdList.front();

		//Expected: The end method retruns the nullptr
		//Result: In this case it returns nullptr
		ThirdList.end();

		//Expected: The back method returns the info of the last node in the list
		//Result: In this case it returns the value 4
		ThirdList.back();

		//Expected: The length method tells you how many nodes are in the list by returning mCount
		//Result: In this case it returns 7
		ThirdList.length();

		//Expected: Create a new UnorderedLinkedList type called FourthList that takes in an argument of ThirdList
		//Result: A new UnorderedLinkedList of type is created that is a copy of the ThirdList
		UnorderedLinkedList<int> FourthList(ThirdList);
		
		//Expected: The search method looks through the list for the argument passed through
		//Result: In this case it returns True
		FourthList.search(117);

		//Expected: The destroyList method deletes all the nodes in a list
		//Result: Clears out the list
		FourthList.destroyList();

		//Expected: The search method looks through the list for the argument passed through
		//Result: In this case it returns false
		FourthList.search(117);

		//Expected: The initializelist method sets the first and last ptr to nullptr and mCount to 0
		//Result: Sets the FourthList to have first and last pointing to nullptr and mCount to 0
		FourthList.initalizeList();

		//Expected: insert a 117 in the first position in the list 
		//Result: 117 is now in the first position of the FourthList
		FourthList.insertFirst(117);

		//Expected: The search method looks through the list for the argument passed through
		//Result: In this case it returns True
		FourthList.search(117);

		//Expected: The destroyList method deletes all the nodes in a list
		//Result: Clears out the list
		FirstList.destroyList();

		//Expected: The destroyList method deletes all the nodes in a list
		//Result: Clears out the list
		ThirdList.destroyList();

		//Expected: The destroyList method deletes all the nodes in a list
		//Result: Clears out the list
		FourthList.destroyList();

		//Expected: The isEmptyList method checks to see if the list is empty
		//Result: In this case it should return true
		FirstList.isEmptyList();

		//Expected: The isEmptyList method checks to see if the list is empty
		//Result: In this case it should return true
		ThirdList.isEmptyList();

		//Expected: The isEmptyList method checks to see if the list is empty
		//Result: In this case it should return true
		FourthList.isEmptyList();
	}

	//End of Test Cases
	return 0;
}

```