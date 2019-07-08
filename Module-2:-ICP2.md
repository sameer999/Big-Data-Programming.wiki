# Siva Sameer Krishna. Yarlagadda

## Class ID: 35

## 1. Merge sort in Map Reduce:

### a. Using sortByKey():

sortByKey() sorts the data based on keys.

The given input containing numbers are mapped with number as key and its count as value.

key value pairs are sorted w.r.t key and sorted keys are finally displayed as output.

**Program:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort_sortbykey().JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort_sortbykey()_output.JPG)

### b. Using Merge sort divide and conquer algorithm:

Given Array is divided into half and each half is again divided recursively until single elements are obtained.

Divided elements are then combined in sorting order until full array is obtained which is in sorted order.

**Program:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort2.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort3.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort4.JPG)

**Output**:

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/merge_sort_output.JPG)

## 2. Breadth First Search in Graph:

**Input:**

Input is given in form of key value pairs, node as key and the nodes having directed edges from key node as values.

Eg: A, (B,C,D) ==> A-->B, A-->C, A-->D 

There exists directed edges between (A,B), (A,C)and (A,D).

**Algorithm:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/IMG_20190708_093425.jpg)

**Program:**

BFS starting from root node or any given node traverses the graph by visiting the nodes at same depth level before going to next lower level.

Since a graph may have cycles, visited vertices are marked and they are ignored by backtracking if visited again.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/bfs%20pgm.JPG)

## 3. Depth First Search in Graph:

Input is in same manner as given in BFS program.

DFS traverses the graph starting from root node or any random node given by visiting farthest vertices possible, before visiting nodes at same depth level.

Similar to BFS, visited nodes are marked and are ignored which makes the algorithm terminate at some pint.

Once the farthest node is visited, algorithm backtracks to least depth possible and again traverses the nodes along maximum depth.

**Algorithm:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/IMG_20190708_094608.jpg)

**Program:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/dfs%20pgm.JPG)

**Output:**

Output is in the form of nested lists, where inner list corresponds to nodes visited at each level.

a. Bfs starting from node 1 

b. Bfs starting from node 5

c. Dfs starting from node 1

d. Dfs starting from node 6

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP2/Documentation/bfs_dfs_output.JPG)

### References:

1. https://techgimmick.wordpress.com/2018/04/10/sortbykey-groupbykey-aggregatebykey-reducebykey/

2. https://data-flair.training/forums/topic/explain-sortbykey-operation/

3. https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala

4. https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/

5. https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/

6. https://www.geeksforgeeks.org/merge-sort/








