Red-Black Tree Implementation in C
Overview
This project implements a Red-Black Tree, a self-balancing binary search tree, in C. The implementation supports insertion, deletion, tree rotations, balancing through fix-up operations, finding minimum and maximum elements, and interactive tree operations through a menu-driven interface.

Features:
Red-Black Tree insertion with balancing
Red-Black Tree deletion with delete fix-up
Left and right tree rotations
Automatic tree balancing using recoloring and rotations
Find minimum and maximum elements
Delete minimum and maximum nodes
Inorder traversal and tree display
Input validation for user entries
Menu-driven interface
Makefile-based build system

Project structure
Red_Black_Tree/
│── main.c
│── main.h
│── insert.c
│── insert_fix.c
│── delete.c
│── delete_fixup.c
│── delete_min.c
│── delete_max.c
│── rotate.c
│── find_min.c
│── find_max.c
│── display.c
│── validate.c
│── Makefile
│── README.md
Compilation
Compile the project using the Makefile:

make
Execution
Run the executable:

./rbt
Sample output
==========================================
          RED BLACK TREE MENU
==========================================
1. Insert
2. Delete
3. Find Minimum
4. Find Maximum
5. Delete Minimum
6. Delete Maximum
7. Display
8. Exit
==========================================

Enter your choice: 1
Enter the element to insert: 20
Insertion Successful

Enter your choice: 7
Inorder Traversal:
20(B)
Time complexity
Operation	Time Complexity
Insert	O(log n)
Delete	O(log n)
Search	O(log n)
Find Minimum	O(log n)
Find Maximum	O(log n)
Red-Black Tree properties
Every node is either red or black
The root is always black
All NIL (leaf) nodes are black
A red node cannot have a red child
Every path from a node to its descendant NIL nodes contains the same number of black nodes
Learning outcomes
This project strengthened my understanding of self-balancing binary search trees, tree rotations, recoloring, deletion fix-up cases, pointer manipulation, and balancing algorithms used in Red-Black Trees.
