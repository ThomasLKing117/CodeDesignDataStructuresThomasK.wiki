# Documentation Name

|Thomas King				|
|-----------				|
|Matthew Williamson			|
|s188036					|
|Code Design Data Structures|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Binary Tree

- **Problem Statement:** For this exercise you must create a binary tree class, plus a small application to test your implementation.

- **Problem Specifications:** Your Binary Tree class must include functions for inserting a new value, finding a value, and removing a value from the tree. The Binary Tree class should be contained in its own source files (i.e., it is not appropriate to write your entire program within main.cpp) You will also need to create a program to visualize and test your binary tree. The program must allow the user to insert and remove values from the tree, and display all values in the tree.

### I. 2 Input Information

N/A

### I. 3 Output Information

- The console will display any and all nodes you insert and will remove any nodes you choose to remove

### I. 4 User Interface Information

- The user must use the button menu to insert chosen values

- The user must use the button menu to delete chosen values

- The user must use the button menu to find chosen values

## II. Design

### II. 1 System Architecture

### II. 2 User Interface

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

TreeNode.cpp

```c++

TreeNode::TreeNode(int value)
{
	m_left = nullptr;
	m_right = nullptr;
	m_value = value;
}

```

BinaryTree.cpp

```c++

void BinaryTree::insert(int a_nValue)
{
	//created two nodes that are set to the root
	TreeNode* currentNode = m_pRoot;
	TreeNode* ParentNode = m_pRoot;

	//checks to see if the tree is empty
	if (isEmpty() == true)
	{
		//sets the first node inserted to be the root of the tree
		TreeNode* first = new TreeNode(a_nValue);
		m_pRoot = first;
		return;
	}

	//runs while the current node is not pointing to null
	while (currentNode != nullptr)
	{
		//checks if the value inserted is less than the current node
		if (a_nValue < currentNode->getData())
		{
			//creates a new node and points current node to its left null to be inserted later
			//while making parent point to current node
			TreeNode* newNode = new TreeNode(a_nValue);
			ParentNode = currentNode;
			currentNode = currentNode->getLeft();
			continue;
		}

		//checks if the value inserted is greater than the current node
		if (a_nValue > currentNode->getData())
		{
			//creates a new node and points current node to its right null to be inserted later
			//while making parent point to current node
			TreeNode* newNode = new TreeNode(a_nValue);
			ParentNode = currentNode;
			currentNode = currentNode->getRight();
			continue;
		}

		//checks if the value inserted is equal than the current node
		if (a_nValue == currentNode->getData())
		{
			return;
		}
	}

	//checks if the value to be inserted is less than the parent node
	if (a_nValue < ParentNode->getData())
	{
		//sets the parents node left to the inserted value
		//which will make current become the inserted value
		TreeNode* test = new TreeNode(a_nValue);
		ParentNode->setLeft(test);
	}

	//checks if the value to be inserted is greater than the parent node
	if (a_nValue > ParentNode->getData())
	{
		//sets the parents node right to the inserted value
		//which will make current become the inserted value
		TreeNode* test = new TreeNode(a_nValue);
		ParentNode->setRight(test);
	}
}

void BinaryTree::remove(int a_nValue)
{
	//created two nodes that are set to the root
	TreeNode* currentNode = m_pRoot;
	TreeNode* parentNode = m_pRoot;

	//created two node pointers that are set to the nodes we just created
	TreeNode** ptrCurrentNode = &currentNode;
	TreeNode** ptrParentNode = &parentNode;

	//checks to see if the node you are finding exist
	if (findNode(a_nValue, ptrCurrentNode, ptrParentNode))
	{
		//checks if the current node has a right node
		if (currentNode->hasRight())
		{
			//creates two Iterating nodes set to the node pointers
			TreeNode* IterCurrent = (*ptrCurrentNode);
			TreeNode* IterParent = (*ptrParentNode);

			//checks if the Iterating currents node has a right node
			if (IterCurrent->hasRight())
			{
				//points Iterator currents node to its right
				//while making Iterator parents node point to Iterator currents node
				IterParent = IterCurrent;
				IterCurrent = IterCurrent->getRight();
			}

			//runs while the Iterator currents node has a left node
			while (IterCurrent->hasLeft())
			{
				//points Iterator currents node to its left
				//while making Iterator parents node point to Iterator currents node
				IterParent = IterCurrent;
				IterCurrent = IterCurrent->getLeft();
			}

			//sets the current nodes data to the iterating currents node data
			currentNode->setData(IterCurrent->getData());

			//checks if the Iterating parents nodes left eqauls the Iterator currents node
			if (IterParent->getLeft() == IterCurrent)
			{
				//sets Iterator parents left node is set to Iterator currents right node 
				IterParent->setLeft(IterCurrent->getRight());
			}

			//checks if the Iterating parents nodes right eqauls the Iterator currents node
			else if (IterParent->getRight() == IterCurrent)
			{
				//sets Iterator parents right node is set to Iterator currents right node 
				IterParent->setRight(IterCurrent->getRight());
			}
			delete IterCurrent;
		}

		else
		{
			//checks if the parents nodes left eqauls the currents node
			if (parentNode->getLeft() == currentNode)
			{
				//sets parents left node is set to currents right node 
				parentNode->setLeft(currentNode->getLeft());
			}

			//checks if the parents nodes right eqauls the currents node
			else if (parentNode->getRight() == currentNode)
			{
				//sets parents right node is set to currents right node 
				parentNode->setRight(currentNode->getLeft());
			}

			//checks if the root equals the currents node
			else if (m_pRoot == currentNode)
			{
				//sets the root to the current nodes left
				m_pRoot = currentNode->getLeft();
			}
			delete currentNode;
		}
	}
}

TreeNode * BinaryTree::find(int a_nValue)
{
	//creates a current node pointer which is set to the root
	TreeNode* currentNode = m_pRoot;

	//runs while the current node is not pointing to null
	while (currentNode != nullptr)
	{
		//checks to see if the value inserted is less than the current node
		if (a_nValue < currentNode->getData())
		{
			//points to current nodes left
			currentNode = currentNode->getLeft();
			continue;
		}
		
		//checks to see if the value inserted is greater than the current node
		if (a_nValue > currentNode->getData())
		{
			//points to current nodes right
			currentNode = currentNode->getRight();
			continue;
		}

		//checks to see if the value inserted is equal than the current node
		if (a_nValue == currentNode->getData())
		{
			//returns the current node
			return currentNode;
		}
	}
}

bool BinaryTree::findNode(int a_nSearchValue, TreeNode ** ppOutNode, TreeNode ** ppOutParent)
{
	//created two nodes that are set to the root
	TreeNode* currentNode = m_pRoot;
	TreeNode* parentNode = m_pRoot;

	//runs while the current node is not pointing to null
	while (currentNode != nullptr)
	{
		//checks to see if the value inserted is equal than the current node
		if (a_nSearchValue == currentNode->getData())
		{
			*ppOutNode = currentNode;
			*ppOutParent = parentNode;
			return true;
		}

		//checks to see if the value inserted is less than the current node
		if (a_nSearchValue < currentNode->getData())
		{
			parentNode = currentNode;
			currentNode = currentNode->getLeft();
		}

		//checks to see if the value inserted is greater than the current node
		if (a_nSearchValue > currentNode->getData())
		{
			parentNode = currentNode;
			currentNode = currentNode->getRight();
		}
	}
	return false;
}

```