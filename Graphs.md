#### Graphs
* A graph is a non-linear data structure
* A collection of vertices (or nodes)
* Can be connected by line segments called edges

* Common terminology:
  - Vertex: Also called a node. Data object that can have 0 or more adjacent vertices
  - Edge: a connection between two nodes
  - Neighbor: the nodes adjacent to a node, connected via an edge
  - Degree: the number of edges connected to that vertex

#### Undirected Graphs
* A graph where each edge is undirected or bi-directional

#### Directed Graphs
* Also called a Digraph
* Every edge is directed
* Each node is directed at another node with a specific requirement of what node should be referenced next

#### Complete vs Connected vs Disconnected
* Complete Graphs
  - When all nodes are connected to all other nodes
* Connected Graphs
  - All of the vertices/nodes have at least one edge
  - A tree is a form of connected graph
* Disconnected Graphs
  - Some vertices may not have edges

#### Acyclic vs Cyclic
* Cycle: when a node can be traversed through and potentially end up back at itself
* Acyclic: directed graph without cycles.  a node will not end up back at itself
* Cyclic: a graph that has cycles. In other words, it starts and ends at the same vertex.


#### Graph Representation
* Graphs are presented through:
1. Adjacency matrix
2. Adjacency List

* Adjacency Matrix
  - Represented through a 2-d array
  - If there are n vertices, then we have an n x n boolean matrix
  - A value of 1 means there is an edge that connects the two, 0 means there is no connection

* Adjacency List
  - Most common way to represent graphs
  - It is a collection of linked lists or array that lists all of the other vertices that are connected

#### Weighted Graphs
* A graph with numbers assigned to the edges.  These numbers are called weights
* When represented a weighed graph in a matrix, you set the values to the weight that connects the two vertices.  If there is no connection, a value of 0 is used.
* When it is represented in an adjacency list, you must include both the weight and the name of the adjacent vertex.

#### Traversals
* Graph traversals are like tree traversals
* Breadth First
  - Visit all nodes closest to root as possible.  From there you traverse outwards, level by level
  - Start at a specific node. It must be specified when calling ```breadthFirst()```
  - The difference form a tree traversal, is that graphs can have cycles
  - This can leave the possibility of an infinite loop (not good)
  - To prevent this we want to use a flag that indicates whether we have already visited this node.  We flip it from false to true.
  - Breadth First Steps:
   1. ```Enqueue``` the declared start node into the Queue
   2. Create a loop to run while the node still has nodes present
   3. ```Dequeue``` the first node from the queue
   4. If that dequeued node has unvisited child nodes, mark the unvisited children as visited and re-inset them back into the queue.

* Depth First
  - A little different from depth first traversal of a tree
  - We will be using a Stack
  - Depth First Steps:
   1. ```Push``` the root node into the stack
   2. start a while loop while the stack is Not empty
   3. ```Peek``` at the top node in the stack
   4. If the top node has unvisited children, mark the top node as visited, then ```Push``` any of the unvsited children back into the stack
   5. If the top node does not have any unvisited children, ```Pop``` it off the stack
   6. repeat this process until the stack is empty


