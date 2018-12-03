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

- Class
	- **Name:**
	- **Description:**
	- **Base Class:**
	- **Class Attributes:**
		- **Name:**
			- **Description:**
			- **Type:**
			- **Range:**
		- **Name:**
			- **Description:**
			- **Type:**
			- **Range:**
		- **Name:**
			- **Description:**
			- **Type:**
			- **Range:**
	- **Class Operations:**
		- **prototype:**
			- **Description:**
			- **Pre-Conditions:**
			- **Post-Conditions:**
			- **Visibility:**

## III. Source Code