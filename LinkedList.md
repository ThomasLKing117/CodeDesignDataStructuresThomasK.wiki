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

|Templated`<Type>` class LinkedList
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

|Templated`<Type>` class Unordered Linked List
|-|
|+ bool search(const `Type`&) const override
|+ void insertFirst(const `Type`&) override
|+ void insertLast(const `Type`&) override
|+ void deleteNode(const `Type`&) override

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