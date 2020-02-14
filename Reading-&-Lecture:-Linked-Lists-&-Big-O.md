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




Lecture:
- Arrays are random access - you can access any point at anytime you want.
- Linked lists have to be traversed to get where you want.
- If you delete an element from an array, it's less efficient.  In a linked list all you have to do is adjust the pointer.

```javascript
class LinkedList {
  constructor(head) {
    this.head = head;
  }
}

class Node {
  constructor(value, next) {
    this.value = value;
    this.next = next;
  }

// traversal
  append(node) {
    let current = this.head;
    while(current.next !== null) {
      current = current.next;
    }
    current.next = node;
  }
}

const a = new Node(a, newNOde(b, null));
or
const b = new Node(b, null);
const a = new Node(a, b);
```


### Big O

![Big O](https://miro.medium.com/max/3028/1*FC0XX0-9Vx7yCS0dTS2Zrw.jpeg)
- How long will something take to run, how will it scale
- O(1):
```javascript
function add(x, y) {
return x + y;
}
```
- O(n): Linear Time - as the size of its input goes up, the time it takes to run goes up in a linear manner



##### Fibonacci
```javascript
let currentNode = this.head;
let current = 0;
let next = 1;
let temp;

while(true) {
  temp = current;
  current += next;
  next += temp;
  this.append(newNode(next, null));
}
```
O(n^2): every time you append, you have to traverse
- In general, if you have a loop within a loop, you are looking at exponential complexity.  It's a 2 dimensional object.

```javascript
generateNextFibNode() {
  let previous = null;
  let current = this.head;
  while (current.next !== null) {
    previous = current;
    current = current.next;
  }
  this.append(new Node((current.value + previous.value), null);
}
```
O(n): only creating one node, no additional data structures are being created

#### Space Complexity