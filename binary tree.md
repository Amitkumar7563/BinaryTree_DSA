
# Introduction of Binary Tree 🌳

## 1. What is a Binary Tree?

A Binary Tree is a non-linear and hierarchical data structure in which each node can have at most two children:

- Left Child
- Right Child

Each node generally contains three parts:
1. Data
2. Pointer to Left Child
3. Pointer to Right Child

**Example:**

```text
          1
        /   \
       2     3
      / \     \
     4   5     6
```

Here:
- 1 is the Root Node.
- 2 and 3 are children of 1.
- 4 and 5 are children of 2.
- 6 is the right child of 3.
- 4, 5 and 6 are Leaf Nodes.

## 2. Why Binary Tree?

Binary Tree is used to represent hierarchical data efficiently.

**Applications:**
- Searching and Sorting
- Expression Evaluation
- Binary Search Tree (BST)
- Binary Heap
- Decision Trees
- File System Hierarchy

## 3. Basic Terminologies

| Terminology | Meaning |
|---|---|
| Node | Individual element of a tree. |
| Root | Topmost node of a tree. |
| Parent | A node having child nodes. |
| Child | Node directly connected below a parent. |
| Siblings | Nodes having the same parent. |
| Leaf Node | Node having no children. |
| Internal Node | Node having at least one child. |
| Edge | Connection between two nodes. |
| Ancestor | Parent, grandparent, etc. of a node. |
| Descendant | Nodes below a particular node. |
| Subtree | A smaller tree inside a tree. |
| Depth | Number of edges from root to a node. |
| Height | Maximum number of edges from a node to a leaf. |
| Degree | Number of children of a node. |

**Important:**
- Root node has depth 0.
- Leaf node has height 0.
- Height of a tree = Height of its root.

## 4. Types of Binary Tree

### 1. Full Binary Tree
Every node has either 0 or exactly 2 children.

### 2. Complete Binary Tree
- All levels are completely filled except possibly the last level.
- Last level nodes are filled from left to right.

### 3. Perfect Binary Tree
- Every internal node has exactly 2 children.
- All leaf nodes are at the same level.
- All levels are completely filled.

### 4. Balanced Binary Tree
The height difference between the left and right subtrees of every node is at most 1.

```text
| Height(Left) - Height(Right) | <= 1
```

### 5. Degenerate Binary Tree
Every parent node has only one child.

### 6. Skewed Binary Tree
A special type of degenerate tree.

- Left Skewed: All nodes are on the left side.
- Right Skewed: All nodes are on the right side.

## 5. Binary Tree Representation

There are two common ways to represent a Binary Tree.

### A. Linked Representation

Each node contains:
- Data
- Left Pointer
- Right Pointer

**C++ Implementation:**

```cpp
struct TreeNode {
    int data;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int val) {
        data = val;
        left = nullptr;
        right = nullptr;
    }
};
```

Creating a tree:

```cpp
TreeNode* root = new TreeNode(1);

root->left = new TreeNode(2);
root->right = new TreeNode(3);
```

### B. Array Representation

For a Binary Tree using 0-based indexing:

- Root = `0`
- Left Child = `2*i + 1`
- Right Child = `2*i + 2`
- Parent = `(i - 1) / 2`

Example:

```text
Array: [1, 2, 3, 4, 5, 6, 7]

          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

Array representation is especially useful for Complete Binary Trees and Heaps.

## 6. Important Binary Tree Properties

Assume root level = 0 and height is measured in edges.

| Property | Formula |
|---|---|
| Total Edges | N - 1 |
| Maximum Nodes at Level L | 2^L |
| Maximum Nodes at Height H | 2^(H+1) - 1 |
| Minimum Nodes at Height H | H + 1 |
| Leaf Nodes in Perfect Tree | 2^H |

**Example:**

If Height = 2:

Maximum Nodes = 2^(2+1) - 1 = 7

## 7. Tree Traversal

Traversal means visiting every node of a tree in a specific order.

There are two major categories:

### A. DFS (Depth First Search)

1. Preorder: Root → Left → Right
2. Inorder: Left → Root → Right
3. Postorder: Left → Right → Root

### B. BFS (Breadth First Search)

- Visits nodes level by level.
- Also called Level Order Traversal.
- Uses Queue data structure.

**Example:**

```text
          1
        /   \
       2     3
      / \     \
     4   5     6
```

| Traversal | Output |
|---|---|
| Preorder | 1 2 4 5 3 6 |
| Inorder | 4 2 5 1 3 6 |
| Postorder | 4 5 2 6 3 1 |
| Level Order | 1 2 3 4 5 6 |

**Note:** Inorder traversal of a general Binary Tree is not necessarily sorted. Inorder traversal of a BST gives sorted order.

## 8. Binary Tree vs Binary Search Tree

| Binary Tree | Binary Search Tree |
|---|---|
| Maximum 2 children per node. | Maximum 2 children per node. |
| No specific ordering rule. | Follows an ordering rule. |
| Searching takes O(N) in worst case. | Searching takes O(H). |
| Inorder is not necessarily sorted. | Inorder gives sorted order. |

**Remember:** Every BST is a Binary Tree, but every Binary Tree is not a BST.

## 9. Time and Space Complexity

Let N = Number of Nodes and H = Height of Tree.

| Operation | Time Complexity |
|---|---|
| Traversal | O(N) |
| Searching | O(N) |
| Finding Height | O(N) |
| Counting Nodes | O(N) |
| Finding Minimum/Maximum | O(N) |

Space Complexity:
- Recursive DFS: O(H)
- Level Order BFS: O(W), where W is maximum width.

## 10. Applications of Binary Tree

1. Binary Search Tree – Searching data.
2. Binary Heap – Priority Queue.
3. Expression Tree – Mathematical expressions.
4. Huffman Tree – Data Compression.
5. Decision Tree – Decision Making.
6. Segment Tree – Range Queries.

## 11. Important Points to Remember

- Binary Tree allows at most 2 children per node.
- Root is the topmost node.
- Leaf node has no children.
- Full Binary Tree: 0 or 2 children.
- Complete Binary Tree: Last level fills from left to right.
- Perfect Binary Tree: All levels completely filled.
- Preorder: Root → Left → Right.
- Inorder: Left → Root → Right.
- Postorder: Left → Right → Root.
- Level Order uses Queue.
- BST is a special type of Binary Tree.

## Source

- [TakeUForward - Binary Tree](https://takeuforward.org/blogs/data-structure-and-algorithm/binary-tree-data-structure)
