#### Common Terminology
* Node: individual item that makes up the data structure
* Root: the first/top node in the tree
* Left Child: node positioned to the left of the root
* Right Child: node positioned to the right of the root
* Edge: the link between parent and child node
* Leaf: a node that does not contain any children
* Height: determined by the number of edges from the root to the bottommost node

#### Traversals
* Depth First
  - prioritize going through the depth (height) of the tree first. 
  - Multiple ways to execute this:
    - Pre-Order: root > left > right
    - In-order: left > root > right
    - Post-order: left > right > root
* Uses the call stack to traverse through the tree recursively


* Breadth First
  - Goes through each level of the tree node-by-node.  Uses a queue to traverse the tree.

* Big O
  - The Big O time complexity will be O(n)
  - The Big O space complexity for inserting a node using breadth first insertion will be O(w), with w being the largest width of the tree.

#### Binary Search Trees
* Nodes are organized in a way where all values that are smaller than the root are placed to the left and all values larger than the root are placed to the right.
* Searching is quickly because you can first compare the number you are looking for to the root.  If your number is smaller, go left.  If it's bigger, go right.
