# Pattern 7: Tree Breadth First Search

This pattern is based on the **Breadth First Search (BFS)** technique to traverse a tree.

Any problem involving the traversal of a tree in a level-by-level order can be efficiently solved using this approach. We use a **queue** to keep track of all the nodes of a level before moving on to the next level. The space complexity of the algorithm will be O(W), where W is the maximum number of nodes on any level.

## Binary Tree Level Order Traversal (easy)
https://leetcode.com/problems/binary-tree-level-order-traversal/

> Given a binary tree, populate an array to represent its level-by-level traversal. You should populate the values of all **nodes of each level from left to right** in separate sub-arrays.

Below is the C++ version using a custom `TreeNode` structure and the STL deque as a queue.

````cpp
#include <iostream>
#include <deque>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<vector<int>> traverse(TreeNode* root) {
  vector<vector<int>> result;
  if (root == nullptr)
    return result;

  deque<TreeNode*> queue;
  queue.push_back(root);

  while (!queue.empty()) {
    int levelSize = queue.size();
    vector<int> currentLevel;
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* node = queue.front();
      queue.pop_front();
      currentLevel.push_back(node->value);
      
      if (node->left)
        queue.push_back(node->left);
      if (node->right)
        queue.push_back(node->right);
    }
    
    result.push_back(currentLevel);
  }
  return result;
}

int main() {
  TreeNode* root = new TreeNode(12);
  root->left = new TreeNode(7);
  root->right = new TreeNode(1);
  root->left->left = new TreeNode(9);
  root->right->left = new TreeNode(10);
  root->right->right = new TreeNode(5);

  vector<vector<int>> res = traverse(root);
  cout << "Level order traversal:" << endl;
  for (auto &level : res) {
    for (auto v : level)
      cout << v << " ";
    cout << endl;
  }
  return 0;
}
````

- The time complexity is O(N), where N is the total number of nodes.
- The space complexity is O(N) for storing the result and using the queue.

### Easier to Understand Solution Without a Custom Deque
````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<vector<int>> levelOrder(TreeNode* root) {
  if (!root)
    return {};

  queue<TreeNode*> q;
  q.push(root);
  vector<vector<int>> levels;

  while (!q.empty()) {
    int queueLength = q.size();
    vector<int> currLevel;
    
    for (int i = 0; i < queueLength; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
      
      currLevel.push_back(currNode->value);
    }
    
    levels.push_back(currLevel);
  }
  return levels;
}

int main() {
  TreeNode* root = new TreeNode(3);
  root->left = new TreeNode(9);
  root->right = new TreeNode(20);
  root->right->left = new TreeNode(15);
  root->right->right = new TreeNode(7);

  vector<vector<int>> res = levelOrder(root);
  // Expected output: [[3],[9,20],[15,7]]
  return 0;
}
````

## Reverse Level Order Traversal (easy)
https://leetcode.com/problems/binary-tree-level-order-traversal-ii/

> Given a binary tree, populate an array to represent its level-by-level traversal in reverse order, i.e., **the lowest level comes first**. You should populate the values of all nodes in each level from left to right in separate sub-arrays.

This solution is similar to the previous level order traversal but inserts each level at the beginning of the result.

````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<vector<int>> reverseLevelOrder(TreeNode* root) {
  if (!root)
    return {};

  queue<TreeNode*> q;
  q.push(root);
  vector<vector<int>> levels;

  while (!q.empty()) {
    int queueLength = q.size();
    vector<int> currLevel;
    
    for (int i = 0; i < queueLength; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
      
      currLevel.push_back(currNode->value);
    }
    
    levels.insert(levels.begin(), currLevel);
  }
  return levels;
}

int main() {
  // Build tree and test reverseLevelOrder...
  return 0;
}
````

- The time complexity is O(N).
- The space complexity is O(N).

## 🌴 Zigzag Traversal (medium)
https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/

> Given a binary tree, populate an array to represent its zigzag level order traversal. The first level is traversed from left to right, the second from right to left, and so on.

This approach uses a **BFS** with a flag to alternate the order of insertion.

````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
  if (!root)
    return {};

  queue<TreeNode*> q;
  q.push(root);
  vector<vector<int>> levels;
  bool leftToRight = true;

  while (!q.empty()) {
    int size = q.size();
    vector<int> currLevel;
    
    for (int i = 0; i < size; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      
      if (leftToRight)
        currLevel.push_back(currNode->value);
      else
        currLevel.insert(currLevel.begin(), currNode->value);
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
    }
    
    levels.push_back(currLevel);
    leftToRight = !leftToRight;
  }
  return levels;
}

int main() {
  // Build tree and test zigzagLevelOrder...
  return 0;
}
````

## Level Averages in a Binary Tree (easy)
https://leetcode.com/problems/average-of-levels-in-binary-tree/

> Given a binary tree, populate an array to represent the **averages of all of its levels**.

Instead of storing every node value, compute the sum of values for each level and then calculate the average.

````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<double> findLevelAverages(TreeNode* root) {
  if (!root)
    return {};

  queue<TreeNode*> q;
  q.push(root);
  vector<double> result;

  while (!q.empty()) {
    int levelSize = q.size();
    long long levelSum = 0;
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      levelSum += currNode->value;
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
    }
    
    result.push_back(static_cast<double>(levelSum) / levelSize);
  }
  return result;
}

int main() {
  // Build tree and test findLevelAverages...
  return 0;
}
````

## Level Maximum in a Binary Tree
https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/

> 🌟 Find the largest value on each level of a binary tree.

Here we track the maximum value at each level during the BFS.

````cpp
#include <iostream>
#include <queue>
#include <vector>
#include <algorithm>
#include <climits>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<int> largestValue(TreeNode* root) {
  if (!root)
    return {};

  queue<TreeNode*> q;
  q.push(root);
  vector<int> result;

  while (!q.empty()) {
    int levelSize = q.size();
    int maxValue = INT_MIN;
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      maxValue = max(maxValue, currNode->value);
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
    }
    
    result.push_back(maxValue);
  }
  return result;
}

int main() {
  // Build tree and test largestValue...
  return 0;
}
````

## Minimum Depth of a Binary Tree (easy)
https://leetcode.com/problems/minimum-depth-of-binary-tree/

> Find the minimum depth of a binary tree. The minimum depth is the number of nodes along the **shortest path from the root node to the nearest leaf node**.

Traverse level by level and return the depth when the first leaf node is encountered.

````cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

int findMinimumDepth(TreeNode* root) {
  if (!root)
    return 0;

  queue<TreeNode*> q;
  q.push(root);
  int depth = 0;

  while (!q.empty()) {
    depth++;
    int levelSize = q.size();
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      
      if (!currNode->left && !currNode->right)
        return depth;
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
    }
  }
  return depth;
}

int main() {
  // Build tree and test findMinimumDepth...
  return 0;
}
````

- The time complexity is O(N) and the space complexity is O(N).

### Maximum Depth of a Binary Tree
https://leetcode.com/problems/maximum-depth-of-binary-tree/

> Given a binary tree, find its maximum depth (or height).

Traverse all levels while incrementing the depth value.

````cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

int findMaximumDepth(TreeNode* root) {
  if (!root)
    return 0;

  queue<TreeNode*> q;
  q.push(root);
  int depth = 0;

  while (!q.empty()) {
    depth++;
    int levelSize = q.size();
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currNode = q.front();
      q.pop();
      
      if (currNode->left)
        q.push(currNode->left);
      if (currNode->right)
        q.push(currNode->right);
    }
  }
  return depth;
}

int main() {
  // Build tree and test findMaximumDepth...
  return 0;
}
````

## Level Order Successor (easy)
> Given a binary tree and a node key, find the level order successor of the given node in the tree. The successor is the node that appears immediately after the key in the level order traversal.

````cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

TreeNode* findSuccessor(TreeNode* root, int key) {
  if (!root)
    return nullptr;

  queue<TreeNode*> q;
  q.push(root);

  while (!q.empty()) {
    TreeNode* currNode = q.front();
    q.pop();
    
    if (currNode->left)
      q.push(currNode->left);
    if (currNode->right)
      q.push(currNode->right);
    
    if (currNode->value == key)
      break;
  }
  
  if (!q.empty())
    return q.front();

  return nullptr;
}

int main() {
  // Build tree and test findSuccessor...
  return 0;
}
````

- The time complexity is O(N) and the space complexity is O(N).

## 😕 Connect Level Order Siblings (medium)
https://leetcode.com/problems/populating-next-right-pointers-in-each-node/

> Given a binary tree, connect each node with its level order successor. The last node of each level should point to a `null` node.

This version uses a `next` pointer in the `TreeNode` structure.

````cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
  int val;
  TreeNode* left;
  TreeNode* right;
  TreeNode* next;  // Pointer to the next right node
  TreeNode(int value) : val(value), left(nullptr), right(nullptr), next(nullptr) {}
};

void printLevelOrder(TreeNode* root) {
  cout << "Level order traversal using 'next' pointer:" << endl;
  TreeNode* nextLevelRoot = root;
  
  while (nextLevelRoot != nullptr) {
    TreeNode* currentNode = nextLevelRoot;
    nextLevelRoot = nullptr;
    
    while (currentNode != nullptr) {
      cout << currentNode->val << " ";
      if (!nextLevelRoot) {
        if (currentNode->left)
          nextLevelRoot = currentNode->left;
        else if (currentNode->right)
          nextLevelRoot = currentNode->right;
      }
      currentNode = currentNode->next;
    }
    cout << endl;
  }
}

void connectLevelOrderSiblings(TreeNode* root) {
  if (!root)
    return;

  queue<TreeNode*> q;
  q.push(root);

  while (!q.empty()) {
    TreeNode* previousNode = nullptr;
    int levelSize = q.size();
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currentNode = q.front();
      q.pop();
      
      if (previousNode != nullptr)
        previousNode->next = currentNode;
      
      previousNode = currentNode;
      
      if (currentNode->left)
        q.push(currentNode->left);
      if (currentNode->right)
        q.push(currentNode->right);
    }
  }
}

int main() {
  TreeNode* root = new TreeNode(12);
  root->left = new TreeNode(7);
  root->right = new TreeNode(1);
  root->left->left = new TreeNode(9);
  root->right->left = new TreeNode(10);
  root->right->right = new TreeNode(5);

  connectLevelOrderSiblings(root);
  printLevelOrder(root);
  return 0;
}
````

- The time complexity is O(N) and the space complexity is O(N).

## 🌟 Connect All Level Order Siblings (medium)
> Given a binary tree, connect each node with its level order successor. The last node of each level will point to the first node of the next level.

````cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode* next;  // Pointer to the next node in level order
  TreeNode(int val) : value(val), left(nullptr), right(nullptr), next(nullptr) {}
};

void printTree(TreeNode* root) {
  cout << "Traversal using 'next' pointer: ";
  TreeNode* current = root;
  
  while (current != nullptr) {
    cout << current->value << " ";
    current = current->next;
  }
  cout << endl;
}

void connectAllSiblings(TreeNode* root) {
  if (!root)
    return;

  queue<TreeNode*> q;
  q.push(root);
  TreeNode* previousNode = nullptr;

  while (!q.empty()) {
    TreeNode* currentNode = q.front();
    q.pop();
    
    if (previousNode != nullptr)
      previousNode->next = currentNode;
    previousNode = currentNode;
    
    if (currentNode->left)
      q.push(currentNode->left);
    if (currentNode->right)
      q.push(currentNode->right);
  }
}

int main() {
  TreeNode* root = new TreeNode(12);
  root->left = new TreeNode(7);
  root->right = new TreeNode(1);
  root->left->left = new TreeNode(9);
  root->right->left = new TreeNode(10);
  root->right->right = new TreeNode(5);

  connectAllSiblings(root);
  printTree(root);
  return 0;
}
````

- Both the time and space complexities are O(N).

## 🌟 Right View of a Binary Tree (easy)
https://leetcode.com/problems/binary-tree-right-side-view/

> Given a binary tree, return an array containing the nodes visible from the right side. The right view contains the last node of each level.

````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<int> treeRightView(TreeNode* root) {
  vector<int> result;
  if (!root)
    return result;
  
  queue<TreeNode*> q;
  q.push(root);
  
  while (!q.empty()) {
    int levelSize = q.size();
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currentNode = q.front();
      q.pop();
      
      if (i == levelSize - 1)
        result.push_back(currentNode->value);
      
      if (currentNode->left)
        q.push(currentNode->left);
      if (currentNode->right)
        q.push(currentNode->right);
    }
  }
  return result;
}

int main() {
  // Build tree and test treeRightView...
  return 0;
}
````

- The time complexity is O(N) and the space complexity is O(N).

### Similar Problem: Left View of a Binary Tree

> Given a binary tree, return an array containing the nodes visible from the left side. The left view contains the first node of each level.

````cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct TreeNode {
  int value;
  TreeNode* left;
  TreeNode* right;
  TreeNode(int val) : value(val), left(nullptr), right(nullptr) {}
};

vector<int> treeLeftView(TreeNode* root) {
  vector<int> result;
  if (!root)
    return result;
  
  queue<TreeNode*> q;
  q.push(root);
  
  while (!q.empty()) {
    int levelSize = q.size();
    
    for (int i = 0; i < levelSize; i++) {
      TreeNode* currentNode = q.front();
      q.pop();
      
      if (i == 0)
        result.push_back(currentNode->value);
      
      if (currentNode->left)
        q.push(currentNode->left);
      if (currentNode->right)
        q.push(currentNode->right);
    }
  }
  return result;
}

int main() {
  // Build tree and test treeLeftView...
  return 0;
}
````

### Additional Resources:
1. [Binary Tree Level Order Traversal (easy)](https://leetcode.com/problems/binary-tree-level-order-traversal/)
2. [Reverse Level Order Traversal (easy)](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/)
3. [Zigzag Traversal (medium)](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
4. [Level Averages in a Binary Tree (easy)](https://leetcode.com/problems/average-of-levels-in-binary-tree/)
5. [Level Maximum in a Binary Tree](https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/)
6. [Minimum Depth of a Binary Tree (easy)](https://leetcode.com/problems/minimum-depth-of-binary-tree/)
7. [Maximum Depth of a Binary Tree](https://leetcode.com/problems/maximum-depth-of-a-binary-tree/)
8. [Connect Level Order Siblings (medium)](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/)
9. [Right View of a Binary Tree (easy)](https://leetcode.com/problems/binary-tree-right-side-view/)

