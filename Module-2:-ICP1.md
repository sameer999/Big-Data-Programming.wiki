# Siva Sameer Krishna. Yarlagadda

## Class ID: 35

Intellij IDEA IDE is used to implement Spark programs.

Scala tools are installed in Intellij IDEA to execute the Scala code.

A new Scala (SBT) project is created and also the winutils path is set.

## 1.

## Word count Map reduce model with Spark transformations and actions:

**Input:**

Input file contains a few words.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/wc_input.JPG)

**Program:**

Given input is loaded and it is divided into individual words. 

Words are then mapped and key value pairs are generated with word as key and wordcount as values.

Key value pairs are then sorted based on alphabetical order.

Final output is saved in a text file.

Also number of unique words present which is total number of keys is also displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/wc_pgm.JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/wc_output.JPG)


## 2.

## Secondary sorting in Map reduce:

Map reduce paradigm sorts the keys in the output of Mapping phase before it is sent to Reduce phase.

If we desire to sort the values for each key, we use the technique of secondary sort.

It can be done in 2 ways.

1. Using buffers, values for each key are placed in buffers for sorting, but it is applicable only for small data since its not scalable.

2. Using the composite keys, best way to deal with huge amount of data.

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_input.JPG)

**Program:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_pgm.JPG)

Input is loaded and it is converted into composite key value pairs.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_pairsoutput.JPG)

Values for each key are grouped and are sorted w.r.t to 1st field.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_values_sorted_output.JPG)

Finally output is saved into a textfile.

**Output:**

Since we have taken 2 reducers, output is separately generated for each key x and y.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_output1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/secondary_sort_output2.JPG)

## 3.

## Bonus-Character count:

Input is taken as a string and it is converted to lowercase.

Hashmap is used with key as char and value as charcount.

Iterating over the string, whenever a new char is encountered it is added as a key with value 1 and when existing char is encountered its value is incremented.

Hashmap containing Chars and their corresponding count is displayed as output.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP1/Documentation/char_count_bonus.JPG)

### References:

1. https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work

2. https://www.javacodegeeks.com/2013/01/mapreduce-algorithms-secondary-sorting.html

3. https://dzone.com/articles/wordcount-with-spark-and-scala

4. https://stackoverflow.com/questions/37105995/count-char-frequency-in-string-with-scala










