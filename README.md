Red-Black Tree Implementation in C

📌 Project Overview

This project implements a **Red-Black Tree (RBT)** in the C programming language.

A Red-Black Tree is a **self-balancing Binary Search Tree (BST)** that maintains balance using an additional color property for each node. Each node is either **Red** or **Black**.

The self-balancing property ensures that the height of the tree remains approximately `O(log n)`, providing efficient insertion, deletion, and searching operations.

---

## ✨ Features

The project supports the following operations:

* Insert a node
* Delete a node
* Find the minimum value
* Find the maximum value
* Display the tree
* Validate Red-Black Tree properties
* Left and right rotations
* Fix the tree after insertion
* Fix the tree after deletion
* Build the project using `make`

---

## 🛠️ Technologies Used

* **Programming Language:** C
* **Compiler:** GCC
* **Build Tool:** Make
* **Operating System:** Linux / Ubuntu
* **Data Structure:** Red-Black Tree

---

## 📂 Project Structure

```text
Red_black_tree_project/
│
├── main.c
├── main.h
│
├── insert.c
├── insert_fix.c
│
├── delete.c
├── delete_fixup.c
├── delete_min.c
├── delete_max.c
│
├── find_min.c
├── find_max.c
│
├── rotate.c
├── display.c
├── validate.c
│
├── makefile
└── rbt
```

### File Description

| File             | Description                                                 |
| ---------------- | ----------------------------------------------------------- |
| `main.c`         | Contains the main program and user interaction              |
| `main.h`         | Contains declarations, structures and macros                |
| `insert.c`       | Inserts a new node into the tree                            |
| `insert_fix.c`   | Restores Red-Black Tree properties after insertion          |
| `delete.c`       | Deletes a node from the tree                                |
| `delete_fixup.c` | Restores Red-Black Tree properties after deletion           |
| `delete_min.c`   | Deletes the minimum node                                    |
| `delete_max.c`   | Deletes the maximum node                                    |
| `find_min.c`     | Finds the minimum value                                     |
| `find_max.c`     | Finds the maximum value                                     |
| `rotate.c`       | Performs left and right rotations                           |
| `display.c`      | Displays the Red-Black Tree                                 |
| `validate.c`     | Checks whether the tree satisfies Red-Black Tree properties |
| `makefile`       | Automates compilation of the project                        |

---

## 🌳 Red-Black Tree Properties

A valid Red-Black Tree follows these rules:

1. Every node is either **Red** or **Black**.
2. The **root node is always Black**.
3. Every `NULL` leaf is considered Black.
4. A Red node cannot have a Red child.
5. Every path from a node to its descendant `NULL` leaves contains the same number of Black nodes.

These properties prevent the tree from becoming highly unbalanced.

---

## 🔄 Rotations

Rotations are used to maintain the balance of the tree.

The project implements:

* **Left Rotation**
* **Right Rotation**

Rotations change the structure of the tree without violating the Binary Search Tree ordering property.

---

## ➕ Insertion

When a new node is inserted:

1. The node is inserted according to Binary Search Tree rules.
2. The new node is initially colored Red.
3. The tree is checked for violations.
4. Recoloring and rotations are performed when required.
5. The root is maintained as Black.

The insertion fix-up operation is implemented in `insert_fix.c`.

---

## ➖ Deletion

Deletion is performed similarly to a Binary Search Tree, followed by Red-Black Tree balancing.

After deleting a node:

1. The tree is checked for violations.
2. The required recoloring is performed.
3. Rotations are used when necessary.
4. The Red-Black Tree properties are restored.

The deletion balancing logic is implemented in `delete_fixup.c`.

---

## 🔍 Searching

The project provides functions to find:

* Minimum value using `find_min.c`
* Maximum value using `find_max.c`

Because the Red-Black Tree remains balanced, search-related operations have a time complexity of approximately `O(log n)`.

---

## ✅ Tree Validation

The `validate.c` file is used to check whether the Red-Black Tree satisfies its required properties.

This helps verify that insertion and deletion operations have correctly maintained the tree.

---

## ⚙️ Compilation

Make sure GCC and Make are installed.

On Ubuntu:

```bash
sudo apt update
sudo apt install gcc make
```

Navigate to the project directory:

```bash
cd Red_black_tree_project
```

Compile the project using:

```bash
make
```

This creates the executable:

```text
rbt
```

---

## ▶️ Running the Program

After successful compilation:

```bash
./rbt
```

The program can then be used to perform the available Red-Black Tree operations.

---

## 🧹 Clean Build Files

If the `makefile` provides a clean target, you can remove generated object files and the executable using:

```bash
make clean
```

Then rebuild using:

```bash
make
```

---

## ⏱️ Time Complexity

| Operation | Average/Worst Case |
| --------- | ------------------ |
| Search    | `O(log n)`         |
| Insertion | `O(log n)`         |
| Deletion  | `O(log n)`         |
| Minimum   | `O(log n)`         |
| Maximum   | `O(log n)`         |
| Rotation  | `O(1)`             |

The `O(log n)` performance is achieved because the Red-Black Tree maintains a bounded height.

---

## 🎯 Learning Outcomes

Through this project, the following concepts are demonstrated:

* Binary Search Trees
* Self-balancing trees
* Dynamic memory allocation
* Structures and pointers in C
* Tree traversal
* Recoloring
* Left and right rotations
* Insertion balancing
* Deletion balancing
* Modular C programming
* Makefile-based compilation
* Debugging and validation

---

## 👩‍💻 Author

**Harshada Wani**

GitHub: [Harshada2004](https://github.com/Harshada2004)

## 📌 Repository

[Red-Black Tree Project](https://github.com/Harshada2004/Red_black_tree_project)
