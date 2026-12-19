# Course Category Management System Using Binary Search Tree (BST)

## 1. Create a BST Using Given Course Categories

### Algorithm

1. Start.
2. Create a BST node with category name, left pointer and right pointer.
3. Initialize the root as `NULL`.
4. Insert the following categories one by one:
   * Programming
   * Database
   * Cloud Computing
   * Artificial Intelligence
   * Testing
   * DevOps
   * Cyber Security
5. Compare each category alphabetically with the current node.
6. If the category is smaller, move to the left subtree.
7. If the category is greater, move to the right subtree.
8. Insert the category at the empty position.
9. Repeat until all categories are inserted.
10. Stop.

### BST Structure

 ```
                 Programming
                /           \
           Database         Testing
           /      \         /
    Cloud Computing  DevOps  Artificial Intelligence
       /
 Cyber Security
 ```


## 2. Display Categories Using Inorder Traversal

### Algorithm

1. Start.
2. Check whether the current node is `NULL`.
3. If it is not `NULL`:
   * Traverse the left subtree.
   * Display the current node.
   * Traverse the right subtree.
4. Repeat until all nodes are visited.
5. Stop.

### Output

#### Inorder Traversal:

* Artificial Intelligence
* Cloud Computing
* Cyber Security
* Database
* DevOps
* Programming
* Testing

## 3. Display Categories Using Preorder Traversal

### Algorithm

1. Start.
2. Check whether the current node is `NULL`.
3. If it is not `NULL`:
   * Display the current node.
   * Traverse the left subtree.
   * Traverse the right subtree.
4. Repeat until all nodes are visited.
5. Stop.

### Output

#### Preorder Traversal:

* Programming
* Database
* Cloud Computing
* Cyber Security
* DevOps
* Testing
* Artificial Intelligence

## 4. Display Categories Using Postorder Traversal

### Algorithm

1. Start.
2. Check whether the current node is `NULL`.
3. If it is not `NULL`:
   * Traverse the left subtree.
   * Traverse the right subtree.
   * Display the current node.
4. Repeat until all nodes are visited.
5. Stop.

### Output

#### Postorder Traversal:

* Cyber Security
* Cloud Computing
* DevOps
* Database
* Artificial Intelligence
* Testing
* Programming

## 5. Search for a Particular Course Category

### Algorithm

1. Start.
2. Read the category to be searched.
3. Set the current node as the root.
4. If the current node is `NULL`, display "Category Not Found".
5. If the search category matches the current node, display "Category Found".
6. If the search category is smaller, move to the left subtree.
7. Otherwise, move to the right subtree.
8. Repeat until the category is found or the current node becomes `NULL`.
9. Stop.


## 6. Insert a New Course Category into the BST

### Algorithm

1. Start.
2. Read the new course category.
3. Check whether the BST is empty.
4. If empty, insert the category as the root node.
5. Otherwise, start from the root node.
6. Compare the new category alphabetically with the current node.
7. If smaller, move to the left subtree.
8. If greater, move to the right subtree.
9. Repeat until an empty position is found.
10. Insert the new category at that position.
11. If the category already exists, display "Category Already Exists".
12. Display "Category Inserted Successfully".
13. Stop.



## 7. Display Updated BST Using Inorder Traversal

### Algorithm

1. Start.
2. Set the current node as the root.
3. Check whether the current node is `NULL`.
4. If it is not `NULL`:
   * Traverse the left subtree.
   * Display the current node.
   * Traverse the right subtree.
5. Display all categories in alphabetical order.
6. Stop.

### Output

#### Updated BST Using Inorder Traversal:

* Artificial Intelligence
* Cloud Computing
* Cyber Security
* Database
* DevOps
* Machine Learning
* Programming
* Testing
