# Siva Sameer Krishna. Yarlagadda

# Class ID: 35

## Implementing matrix multiplication using map reduce

2 input matrices m1 and m2 are placed in the Input folder of cloudera.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/input%20folder.JPG)

**matrix 1:**

Input is given in the format (Q, i, j, Q_ij_) where i is row, j is column and Q_ij_ is the value for ith row and jth column.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/matrix%201%20input.JPG)

**matrix 2:**

Input is given in the format (R, j, k, R_jk_) where j is row, k is column and R_jk_ is the value for jth row and kth column.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/matrix%202%20input.JPG)

**Mapper class:**

Map function generates key value pairs for each (i,k) with values (Q,j,Q_ij_) and (R,j,R_jk_) for all values of j.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/mapper%20class.JPG)

**Reducer class:**

Reduce function takes each (i,k) pair, sorts the values starting with Q in matrix 1 and sorts values starting with R in matrix 2. It then multiplies Q_ij_ with R_jk_ and finally calculates their sum.  

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/reducer%20class.JPG)

**main class:**

It is responsible for control flow and execution of map and reducer classes.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/main%20class.JPG)

**execution commands:**

Executing the matrix_mul.jar file by specifying the paths of input and output folders.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/execution%20command.JPG)

**Output folder:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/output%20folder.JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP3/Documentation/output.JPG)

**References:**

https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/

