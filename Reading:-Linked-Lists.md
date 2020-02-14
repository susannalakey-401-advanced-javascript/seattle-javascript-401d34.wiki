### What is a Linked List?
- A sequence of Nodes that are linked together
- Each Node references the next Node in the link
- Linked List Terminology:
    - Singly: There is only one reference, pointing to the next node
    - Doubly: Two references. One to the next node and one to the previous node
    - Next: a property of the node that refers to the next node
    - Head: The first node
    - Current: the node currently being looked at

#### Traversing the Linked list
- You cannot use a foreach or for loop to traverse the linked list
- The Next value is used instead by pointing to the next reference.
- Traversal is best done with a while loop. This checks that the next node is not null.

#### Linked List Memory Allocation:
- Linked lists don't take up a single block of memory
- Rather, the parts can be scattered throughout.
- It is a dynamic data structure, meaning it doesn't need a set amount of memory allocated to it.


Sources:
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html
https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d