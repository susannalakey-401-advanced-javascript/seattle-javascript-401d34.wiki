#### Hashtables:
* Terminology
  - Hash: the result of some algorithm that takes an incoming string and converts it into a value that can be used for purposes of security or something else. With a hashtable, it is used to determine the index of the array
  - Buckets: what is contained in each index of the array of the hashtable. Each indicie is a bucket. 
  - Collisions: what happens when more than one key gets hashed to the same locations of the hashtable

* Why use hashtables?
  - to hold unique values
  - dictionary
  - library

* What are hashtables?
   - A data structure that utilizes key value pairs. Every Node or Bucket has a key and a value
  - The point is to be able to store a key and be able to quickly retrieve it
  - We do this with a hash, which is the ability to encode the key what will map to a specific location in the data structure that we can use to retrieve the value.
  - This lookup can be done in O(1) time complexity.

  - The hash function takes a key and returns an integer
  - This integer is used to determine where the key/value pair is placed in the array
  - This hash code is used again to read something from the hash map.  
    - Take the key and run it through the hash code to get a number
    - Use that number to index the array

#### Structure
* Hashing
  - A hash code turns a key into an integer

* Creating a Hash
  - Traditionally created from an array
  - Do some logic to turn the key into a numeric number value. One way to do this:
    - Add or multiply all the ASCII values together
    - Multiply it by a prime number
    - Use modulo to get the remainder of the result, when divided by the total size of the array.
    - Insert into the array at the index

This would look like the following:
```
Key = "Cat"
Value = "Josie"

67 + 97 + 116 = 280

280 * 599 = 69648

69648 % 1024 = 16

Key gets placed in index of 16. 
```

##### Resolving Collisions
* Collisions are solved by changing the initial state of the buckets. Instead of starting them all at null, we can initialize a LinkedList in each of them. This way if two keys resolve at the same index, they can be stored as a node in a linked list.
* If there is a collision, it is important to store both the key and value, not just the value
 

##### What Hash Maps do to store values:
* Accept a key
* Calculate the hash of the key
* Use modulus to convert the has into an array index
* Store the key with the value by appending both to the end of a linked list

##### What Hash Maps do to read a value:
* Accept a key
* Calculate the hash of the key
* Use modulus to convert the hash into an array index
* Use the array index to access the short LinkedList representing a bucket
* Search through the bucket looking for a node with a key/value pair that matches the key you were given


