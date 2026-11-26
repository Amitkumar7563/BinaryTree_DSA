
# Binary Tree Inorder Traversal 🌳

Inorder Traversal is a type of Depth First Search (DFS) in which we visit nodes in the following order:

**Left → Root → Right (LNR)**

It means:
1. First traverse the entire left subtree.
2. Visit the current/root node.
3. Finally traverse the right subtree.

## 1. Example

Consider the following Binary Tree:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

Inorder Traversal:

```text
4 → 2 → 5 → 1 → 6 → 3 → 7
```

**Remember:** Left → Root → Right.

---

# 2. Recursive Approach

## Intuition

The main idea is very simple:

For every node:
1. Go to the left child.
2. Store the current node's value.
3. Go to the right child.

We use recursion because every left and right subtree is itself a Binary Tree.

**Think recursively:**

- First solve the left subtree.
- Then process the current node.
- Finally solve the right subtree.

This is exactly the Inorder pattern: LNR.

## 3. How to Build the Code Step by Step

### Step 1: Create a helper function

We need:
- Current node.
- A vector to store the traversal result.

```cpp
void inorder(TreeNode* node, vector<int>& result)
```

Why pass the vector by reference (`&`)?

Because all recursive calls should update the same vector instead of creating separate copies.

### Step 2: Base Case

```cpp
if(node == nullptr) return;
```

**Intuition:**

If the current node is NULL, there is no node to process. So simply return.

### Step 3: Traverse Left Subtree

```cpp
inorder(node->left, result);
```

Go as deep as possible towards the left side.

### Step 4: Visit Current Node

```cpp
result.push_back(node->val);
```

After completing the left subtree, store the current node's value.

### Step 5: Traverse Right Subtree

```cpp
inorder(node->right, result);
```

After processing the current node, traverse its right subtree.

## 4. Recursive C++ Code

```cpp
class Solution {
public:
    void inorder(TreeNode* node, vector<int> &result) {

        // Base Case
        if(node == nullptr) return;

        // 1. Left
        inorder(node->left, result);

        // 2. Root
        result.push_back(node->val);

        // 3. Right
        inorder(node->right, result);
    }

    vector<int> inorderTraversal(TreeNode* node) {

        vector<int> result;

        inorder(node, result);

        return result;
    }
};
```

## 5. Dry Run (Recursive)

Tree:

```text
        1
       / \
      2   3
     / \
    4   5
```

Execution order:

| Step | Operation | Result |
|---|---|---|
| 1 | Go left from 1 | - |
| 2 | Go left from 2 | - |
| 3 | Go left from 4 | - |
| 4 | Visit 4 | [4] |
| 5 | Visit 2 | [4, 2] |
| 6 | Go right to 5 | - |
| 7 | Visit 5 | [4, 2, 5] |
| 8 | Visit 1 | [4, 2, 5, 1] |
| 9 | Visit 3 | [4, 2, 5, 1, 3] |

**Final Output:**

```text
[4, 2, 5, 1, 3]
```

## 6. How Recursion Works Internally

Recursion uses the Call Stack.

For example, when we call:

```cpp
inorder(node->left, result);
```

The current function pauses and the recursive call starts executing.

When the left subtree finishes, execution returns to the previous function call.

Then:
- Current node is processed.
- Right subtree is traversed.

This is why the Root is processed after the Left subtree.

## 7. Complexity Analysis (Recursive)

Let N = Total number of nodes and H = Height of the tree.

| Complexity | Value | Reason |
|---|---|---|
| Time | O(N) | Every node is visited exactly once. |
| Auxiliary Space | O(H) | Recursive call stack. |
| Output Space | O(N) | Result vector stores all nodes. |

- Balanced Tree: O(log N) recursion stack.
- Skewed Tree: O(N) recursion stack.

---

# 8. Iterative Approach (Using Stack)

## Why Iterative Approach?

In the recursive approach, the system automatically manages function calls using the call stack.

In the iterative approach, we manually manage the same process using a Stack data structure.

**Important Observation:**

Stack follows LIFO (Last In, First Out).

We use it to remember nodes while moving towards the left side.

## 9. Intuition

The main idea is:

1. Keep moving towards the left and push every node into the stack.
2. When the current node becomes NULL, take the top node from the stack.
3. Visit that node and store its value.
4. Move to its right child.
5. Repeat until there are no nodes left and the stack is empty.

**Remember this pattern:**

```text
Push Left → Pop → Visit → Go Right
```

This is the most important logic of iterative Inorder Traversal.

## 10. How to Build the Iterative Code Step by Step

### Step 1: Create a Stack and Result Vector

```cpp
stack<TreeNode*> st;
vector<int> inorder;
TreeNode* node = root;
```

Why Stack?

Because we need to remember parent nodes while going deep into the left subtree.

Why `node = root`?

To start traversal from the root node.

### Step 2: Start an Infinite Loop

```cpp
while(true)
```

We continue until:
- Current node becomes NULL.
- Stack becomes empty.

### Step 3: If Current Node Exists

```cpp
if(node != NULL) {
    st.push(node);
    node = node->left;
}
```

**Intuition:**

- Push the current node into the stack.
- Move towards its left child.

We keep doing this until we reach NULL.

### Step 4: If Current Node is NULL

```cpp
else {
    if(st.empty()) break;
}
```

If the current node is NULL, it means there is no more left node to explore.

Now check whether the stack is empty.

If the stack is empty, traversal is complete.

### Step 5: Pop and Visit

```cpp
node = st.top();
st.pop();

inorder.push_back(node->val);
```

Why?

Because the left subtree has already been processed.

Now we can visit the current node.

### Step 6: Move to Right Child

```cpp
node = node->right;
```

After visiting the current node, move towards its right subtree.

The same process continues again.

## 11. Iterative C++ Code

```cpp
class Solution {
public:
    vector<int> inorderTraversal(TreeNode* root) {

        stack<TreeNode*> st;
        vector<int> inorder;

        TreeNode* node = root;

        while(true) {

            if(node != NULL) {

                st.push(node);
                node = node->left;

            } else {

                if(st.empty()) break;

                node = st.top();
                st.pop();

                inorder.push_back(node->val);

                node = node->right;
            }
        }

        return inorder;
    }
};
```

## 12. Dry Run (Iterative)

Consider this tree:

```text
        1
       / \
      2   3
     / \
    4   5
```

Initial State:

```text
Stack = []
Result = []
Node = 1
```

| Step | Current Node | Operation | Stack | Result |
|---|---|---|---|---|
| 1 | 1 | Push 1, go left | [1] | [] |
| 2 | 2 | Push 2, go left | [1, 2] | [] |
| 3 | 4 | Push 4, go left | [1, 2, 4] | [] |
| 4 | NULL | Pop 4, visit | [1, 2] | [4] |
| 5 | NULL | Pop 2, visit | [1] | [4, 2] |
| 6 | 5 | Push 5, go left | [1, 5] | [4, 2] |
| 7 | NULL | Pop 5, visit | [1] | [4, 2, 5] |
| 8 | NULL | Pop 1, visit | [] | [4, 2, 5, 1] |
| 9 | 3 | Push 3, go left | [3] | [4, 2, 5, 1] |
| 10 | NULL | Pop 3, visit | [] | [4, 2, 5, 1, 3] |

Now:
- Current node = NULL.
- Stack = Empty.

Therefore, the loop breaks.

**Final Output:**

```text
[4, 2, 5, 1, 3]
```

## 13. Complexity Analysis (Iterative)

| Complexity | Value | Reason |
|---|---|---|
| Time | O(N) | Every node is pushed and popped once. |
| Auxiliary Space | O(H) | Stack stores nodes along the traversal path. |
| Output Space | O(N) | Result vector stores all node values. |

---

# 14. Recursive vs Iterative Approach

| Feature | Recursive | Iterative |
|---|---|---|
| Data Structure | Function Call Stack | Explicit Stack |
| Code | Short and simple | Slightly longer |
| Time Complexity | O(N) | O(N) |
| Auxiliary Space | O(H) | O(H) |
| Implementation | Easy to understand | Requires stack handling |

**Which one should you use?**

- Recursive: Best for understanding the basic traversal logic.
- Iterative: Important for interviews and understanding explicit stack usage.

Both approaches produce the same output.

---

# 15. How to Remember Both Approaches

## Recursive: LNR

Remember only three steps:

```text
Left
Root
Right
```

Code pattern:

```cpp
if(node == NULL) return;

inorder(node->left, result);

result.push_back(node->val);

inorder(node->right, result);
```

## Iterative: Push-Pop-Visit-Right

Remember these four steps:

```text
1. Push current node.
2. Move left.
3. Pop and visit.
4. Move right.
```

Code pattern:

```cpp
if(node != NULL) {
    st.push(node);
    node = node->left;
}
else {
    if(st.empty()) break;

    node = st.top();
    st.pop();

    result.push_back(node->val);

    node = node->right;
}
```

**Golden Rule:**

- Recursive Inorder = Left → Root → Right.
- Iterative Inorder = Push Left → Pop → Visit → Right.

---

# 16. Important Interview Observations

1. Inorder Traversal is a DFS traversal.
2. Recursive Inorder uses the system call stack.
3. Iterative Inorder uses an explicit stack.
4. Every node is visited exactly once.
5. Inorder of a general Binary Tree is not necessarily sorted.
6. Inorder of a Binary Search Tree (BST) gives values in sorted order.
7. If the tree is empty (`root == NULL`), both approaches return an empty vector.
8. In a skewed tree, auxiliary space can become O(N).

---

# 17. Practice Questions

After understanding Inorder Traversal, practice:

1. Binary Tree Inorder Traversal - LeetCode 94
2. Binary Tree Preorder Traversal - LeetCode 144
3. Binary Tree Postorder Traversal - LeetCode 145
4. Binary Tree Level Order Traversal - LeetCode 102
5. Validate Binary Search Tree - LeetCode 98
6. Kth Smallest Element in a BST - LeetCode 230

---

## Quick Revision

| Question | Answer |
|---|---|
| Inorder order? | Left → Root → Right |
| Traversal type? | DFS |
| Recursive approach uses? | Call Stack |
| Iterative approach uses? | Explicit Stack |
| Why push nodes? | To remember parents while going left |
| When do we visit a node? | After completing its left subtree |
| After visiting a node, where do we go? | Right subtree |
| Time Complexity? | O(N) |
| Auxiliary Space? | O(H) |
| BST Inorder gives? | Sorted order |

## Source

- [TakeUForward - Binary Tree](https://takeuforward.org/blogs/data-structure-and-algorithm/binary-tree-data-structure)
- [LeetCode 94 - Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/)

*Personal DSA Notes - Explained in simple Hinglish for learning, revision and interview preparation.*
