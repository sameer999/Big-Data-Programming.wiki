# Siva Sameer Krishna. Yarlagadda

## Class ID: 36

## 1. Find Facebook mutual friends using Map reduce on Spark.

**Algorithm Implementation:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/fb%20friends%20implementation.jpg)

**Map and reduce functions:**

**Map function:** 

Generates key value pairs.

Person and each friend iterates over the key in sorted manner.

Remaining friends are present in the value.

**Reduce function:**

Grouping of keys is done before reduce task.

Intersection of same keys is done and final result is obtained.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/1.%20map%2C%20reduce%20functions.JPG)

**Demo input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/2.%20demo%20input.JPG)

**Demo output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/3.%20demo%20output%20saved%20in%20a%20file.JPG)

**Dataset input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/4.%20dataset%20input.JPG)

**Dataset output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/1%20facebook%20mutual%20friends/5.%20dataset%20output.JPG)

Spark code runs more faster than Hadoop Map-reduce code due to in-memory computation.


## 2. Spark Dataframes

FIFA dataset is used to implement this.

**a.**

**Dataframe is created by loading dataset with schema containing various struct types.**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/1.%20dif%20struct%20types.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/2.%20dataframe%20output.JPG)

**b.**

**Queries:**

1. Number of teams in various stages

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/3.%20query%201.JPG)

2. Goals scored in range of [2,5] by home teams

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/4.%20query%202.JPG)

3. Finding attendance for current day and maximum attendance of that stadium

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/5.%20query3.JPG)

4. Left outer join

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/6.%20query4.JPG)

5. pattern matching: playing in finals and homeTeamInitials like 'ITA'

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/7.%20query5.JPG)

6. Average goals scored by each team

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/8.%20query6.JPG)

7. Performing UNIONALL and displaying row count

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/9.%20query7.JPG)

8. FULL JOIN

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/10.%20query8.JPG)

9. Number of times,when a country scored more than 6 goals.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/11.%20query9.JPG)

10. Goals scored by countries in particular period

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/12.%20query10.JPG)

11. Total goals scored by each country

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/10%20queries/13.%20query11.JPG)

**c.**

**Queries on Spark RDD's and Spark DataFrame's**

RDD is created and displayed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/1.%20create%20rdd.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/2.%20rdd%20output.JPG)

DataFrame is created from RDD by specifying the underlying schema.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/3.%20create%20DF%20from%20RDD.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/4.%20DF%20output.JPG)

1. Displaying total goals by each nation in descending order

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/5.%20query1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/6.%20query1%20output.JPG)

2. Displaying the years in which host wins

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/7.%20query2.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/8.%20query2%20output.JPG)

3. Selecting winners for the years ending with 8

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/9.%20query3.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/10.%20query3%20output.JPG)

4. Displaying the row for a particular year.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/11.%20query4.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/12.%20query4%20output.JPG)

5.  Selecting countries who have played more matches

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/13.%20query5.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/2%20spark%20dataframes/Queries%20on%20RDD%20and%20DataFrame/14.%20query5%20output.JPG)

**Comparison of results:**

Output is same for both RDD and DataFrames.

For RDD, Schema should be supplied explicitly, where as data frame implicitly extracts the schema from the given data.

For grouping, RDDs are slow and Data frames runs faster.

RDDs works best for low level actions and transformations.

Dataframes are more suited for data with high abstraction.

RDDs can be used for unstructured data, while Dataframes can only be used for structured and semi structured data.

## 3. Perform word count on Twitter streaming data

To use Twitter Streaming API, developer account is required which provides the credentials to download real time streaming data.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/3%20twitter%20streaming%2C%20word%20count/1.%20twitter%20credentials%20as%20argumnts.JPG)

Credentials are passed as arguments.

Stream is created and data is filtered.

Filtered data is divided into words and word count is obtained using Map-reduce algorithm.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/3%20twitter%20streaming%2C%20word%20count/2.%20generating%20stream%2C%20extract%20words%2C%20word%20count.JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/3%20twitter%20streaming%2C%20word%20count/3.%20output.JPG)

## 4. Spark GraphX

Wordgame dataset is used for this.

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/input%20wordgame%20dataset.JPG)

### a. Pagerank: USed to find influential vertices and edges in a graph.

**Dataset is loaded and vertices and edges are identified.**

**Word1 is taken as vertex.** Both word1 and word2 can also be considered as vertices, but due to time constraint, vertices are confined to word1 only.

**Edge is taken as path from word1 as source and word2 as destination**. We are considering only unidirectional edges.

Similarly bidirectional edges can also be considered as edges where source is word2 and destination becomes word1.

**Graph frame is created based on vertices and edges.**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/1.%20loading%20dataset%20and%20creating%20graph%20frame.JPG)

**Schema and vertices output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/2.%20schema%20and%20vertices%20output.JPG)

**Edges output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/3.%20edges%20and%20count%20output.JPG)

Pagerank is calculated for the graph frame constructed above.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/4.%20pagerank.JPG)

**Page rank output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-2/Documentation/4%20graph%20page%20rank/5.%20pagerank%20output.JPG)

### b. Importance of using Graphx

GraphX is Spark API to implement parallel and iterative graph processing.

It extends Spark RDD to generate a multi-directed graph containing vertices and edges associated with them.

It has several algorithms like Page rank, connected components, triangle count etc for processing the graphs efficiently.

Graph frame is constructed from vertices and edges. Here due to time factor, uni-directed graph is used. 

GraphX can also be used to perform computations and implement algorithms on multi-directional graphs as well. 

Page rank algorithm is implemented on that graph frame.

GraphX efficiency is comparable with the fast graph systems while preserving the Spark core features like fault tolerance, in-memory computation and flexibility.

## References:

1. https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv

2. https://www.kaggle.com/anneloes/wordgame

3. https://data-flair.training/blogs/apache-spark-rdd-vs-dataframe-vs-dataset/

4. https://www.edureka.co/community/12000/what-the-difference-between-rdd-and-dataframes-apache-spark

5. https://spark.apache.org/docs/latest/graphx-programming-guide.html#pagerank

6. https://www.toptal.com/apache/apache-spark-streaming-twitter

7. https://medium.com/@rukavitsya/introduction-to-spark-graphx-748f5bbcddc5

8. https://www.programcreek.com/scala/org.apache.spark.streaming.twitter.TwitterUtils

9. https://developer.twitter.com



