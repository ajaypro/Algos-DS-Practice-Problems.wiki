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