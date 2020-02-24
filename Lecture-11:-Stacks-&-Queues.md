### Stacks
* recursive
* peek: look at top element
* push: add to top
* pop: remove from top
* inserting at front of linked list, singly
```javascript
class Stack {
  constructor() {
    // this.top = null;
    this.storage = [];
  }
  
  peek() {
    return this.storage[0];
  }
 
  push(value) {
    // unshift returns the new length of the array
    this.storage.unshift(value);
  }

  pop() {
    // shift method does everything we need it to do
    return this.storage.shift();
  }
}
```


### Queues
* non-recursive
* enqueue: add something to back of queue
* dequeue: remove from front
* doubly linked list

```javascript
class Queue {
  constructor() {
    this.storage = [];
  }

  peek() {
    return this.storage.length === 0 ? null : this.storage[0];
  }

  enqueue(value) {]
    // push returns the new length
    return this.storage.push(value);
  }

  dequeue() {
    this.storage.shift();
  }
}
```


```
standard: {

  env: jest

}
```
