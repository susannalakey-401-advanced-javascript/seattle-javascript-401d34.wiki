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
}
```


```
standard: {

  env: jest

}
```
