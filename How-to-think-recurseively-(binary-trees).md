* Base Case: null is a tree
* Induction: think of each node as a tree, null is a tree, each node has a left and right that is a value or null
* the root is just a node


```javascript
function fizzBuzzTree(node) {
  if (node === null) return null;
  let fizzVal = fizzify(node.value);
  // currently left and right values are null
  let newNode = new TreeNode(fizzVal);
  newNode.left = fizzBuzzTree(node.left);
  newNode.right = fizzBuzzTree(node.right);
  return newNode;
}

// write function for fizzify


// class tree version
function fizzBuzzTree(tree) {
  let newRoot = fizzBuzzTreeHelper(tree.root);
  return new Tree(newRoot);
}

function fizzBuzzTreeHelper(node){
 ...
  
}
```

