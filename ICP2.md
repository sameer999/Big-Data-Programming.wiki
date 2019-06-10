## Siva Sameer Krishna. Yarlagadda-33

github link: https://github.com/sameer999/Big-Data-Programming/tree/master/ICP2

video link: https://drive.google.com/open?id=1W9-UoFlxlqQqc7A5Xe6y9w2FwRZCQDuO

### 1. Use case: Finding the word count using map reduce for the given input

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/word_count_input.png)

Input file is moved from desktop to hadoop file system to perform map reduce tasks.

Map task break down the given input into words and convert them into key-value pairs.

Output of the Map task serves as input for the Reduce task.

Reduce task combines the similar words and increment their count and finally displays the result containing words and their frequencies.

**Execution:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/word_count_execution.png)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/word_count_output.png)


### 2. Finding the odd and even numbers frequency using Map reduce.

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/even_odd_input.png)

Eclipse IDE is used for this. New project is created and package named com.code.even_odd is created. 

project contains 3 classes Map.java, Reduce.java, driver.java.

**map.java:**

Filters the given input numbers into even and odds and convert them into key value pairs.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/even_odd_map.png)

**Reduce.java:**

Takes the key value pairs from the map task and aggregates them based on type of similarity (even or odd) and maintains their count.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/even_odd_reduce.png)

**driver.java:**

Contains the main class and it is responsible for execution of map and reduce classes.

**Execution commands:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/even_odd_execution.png)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/even_odd_output.png)

### 3. Bonus question: Char count using Map reduce

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_input.png)

**Map.java:**

Given input is divided into individual chars with count 1.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_map.png)

**Reduce.java:**

Similar chars are aggregated and their count is incremented.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_reduce.png)

**driver.java:**

Contains the main class and responsible for execution of map and reduce classes.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_driver.png)

**Execution commands:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_execution.png)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP2/Documentation/char_count_output.png)

### References:

1.https://www.geeksforgeeks.org







