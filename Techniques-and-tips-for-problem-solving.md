### Finding duplicates
* Start with hashmap as it allows multiple null values and duplicates as well. 
  * while checking items if it repeats, easy to get duplicate item
    ```
     for (Integer i : arr) { 
  
            if (numberMap.get(i) == null) { 
                numberMap.put(i, true); 
            } 
     ```
* Hashtable does not allow duplicates
* finding min sum  by multiplying values in 2 arrays
 * Sort both arrays so that you will have values in increasing order.
 * Now in second array go to last item and multiply with first item of first array.
 * formula to go last element arr[arr.length -i -1]

### Traversing in tree

 * Defining logic : we check if node has left child and right child then we traverse to find the leaf node 
 *  this is done by recursion, once a sub-tree is completed then it goes next sub-tree.

### How to use DS tips

* Try avoiding string as a key or value in hashmap as it does take linear time for hashing and also for any retrivel of
    key or value, rather try to parse it as integer. 
 

