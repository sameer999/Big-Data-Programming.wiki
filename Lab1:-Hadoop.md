# Siva Sameer Krishna. Yarlagadda

## Class ID: 35

### 1. Find Common friends on Facebook using Map Reduce Algorithm.

**Implementation:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/IMG_20190626_024018.jpg)

**Input:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/input%20file.JPG)

**Map class:**

For each friend in the friends list, a key value pair is generated.

Key contains both the actual person and a friend, i.e., in each key actual person is present in common and each friend iterates among the list. 

Value contains remaining friends who are not in the key. 
 
![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/map%20class.JPG)

**Reduce class:**

Keys are grouped before reduce task is performed.

Values for same key are intersected and result is obtained as final value for that corresponding key.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/Reduce%20class.JPG)

**Main class:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/main%20class.JPG)

**Execution:**

Necessary external .jar files are added from archives folder before exporting FbFriends.java file into FbFriends.jar file.

Once exported successfully, FbFriends.jar file is executed by specifying the class name, input path and output path.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/execution%201.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/execution%202.JPG)

**Output Folder:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/output%20directory.JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/1/output%20file.JPG)

### 2. Finding the Maximum Count of elements or symbols present in multiple documents using Map Reduce algorithm.

**Implementation:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/IMG_20190626_025843.jpg)

**Input:**

Generally input consists of various documents. We have taken only 2 files input1.txt and input2.txt. 

Each document contains symbol and its corresponding frequency or word count.

### Objective is to retrieve the maximum frequency of each symbol.

**Input Directory:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/input%20directory.JPG)

**Input files:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/input1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/input2.JPG)

**Map class:**

Generates key value pairs with symbol as key and frequency as value.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/map%20class.JPG)

**Reduce class:**

Takes key value pairs into consideration, output the only maximum value for each key.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/reduce%20class.JPG)

**Main class:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/main%20class.JPG)

**Execution:**

Necessary external .jar files are added from archives folder before exporting MaxCount.java file into MaxCount.jar file.

Once exported successfully, MaxCount.jar file is executed by specifying the class name, input path and output path.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/execution%201.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/execution%202.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/e.xecution%203.JPG)

**Output Directory:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/output%20directory.JPG)

**Output:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/2/output.JPG)

### 3. Hive Queries

Zomato dataset is downloaded from Kaggle and is used to implement Hive queries.

**Creation of table:**

Hive table zomato is created by taking only necessary attributes from the dataset into consideration and eliminating the unwanted attributes.

Array<struct> is one of the complex type used here for the attribute cuisines.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/a.%20creating%20table.JPG)

**Loading the data:**

Data is loaded into the Hive table created from the downloaded dataset.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/b.%20loading%20data%20into%20hive%20table.JPG)

**Query 1: concat**

Displaying the first 10 records by concatenating average cost with corresponding currency, filtered by restaurant name and city.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/c.%20concat.JPG)

**Query 2: count**

Displaying the different types of ratings present along with its count.

Here each rating is represented by unique color.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/d.%20rating_text%20%26%20color.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/d.%20rating_text%20%26%20color_2.JPG)

**Query 3: Regular expression**

Retrieving the restaurants which accepts currency name starts with "Brazil".

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/e.%20brazilian%20real%20currency.JPG)

**Query 4: Nested - Union All**

Displaying the top voted restaurants with Excellent and Good rating, restricted to specific count.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/f.%20excellent%205%20and%20good%202_1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/f.%20excellent%205%20and%20good%202_2.JPG)

**Query 5: Array-size function**

Displaying the item count of cuisines along with restaurant name for the first 10 records.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/g.%20cuisnie%20count.JPG)

**Query 6: Array_contains function**

Retrieving the restaurants which serves Mexican cuisine.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/h.%20mexican%20cuisines.JPG)

**Query 7: Word count**

Cuisines array is split into each item and word count is calculated, output is displayed in descending order.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word%20count_1.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word_count_2.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word%20count_3.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word_count_4.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word%20count_5.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word%20count_6.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/i.%20word%20count_7.JPG)

**Query 8: Case statement**

Vote count is classified as VERY HIGH, HIGH, MEDIUM, LOW. 

Displaying the restaurants filtered by vote category ordered by rating in descending order.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/j.%20case%20_vote%20count.JPG)

**Query 9: Average rating**

Finding average rating of restaurants present in city Athens.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/k.%20athens%20average%20rating.JPG)

**Query 10: Average length of names**

Finding the average length of restaurant names located in city Albany.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/3/l.%20avg%20name%20length%20in%20Athens.JPG)


### 4. Solr Queries

**Creating Instance directory and collection:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/a.%20instdir%20and%20collection.JPG)

Also schema.xml is modified in accordance with our dataset zomato.

Once it is succesfully created, it is displayed in Solr browser.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/b.%20solr%20browser.JPG)

In the Documents section, change the file type as csv and enter the data content in the document field and click submit document. If uploaded succesfully status is displayed as success.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/c.%20data%20upload%20success.JPG)

**Query 1:**

Retrieving the restaurants which serves Japanese dishes.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/d.%20japanese%20cuisines.JPG)

**Query 2:**

Retrieving restaurants which accepts Brazilian currency and whose avg cost ranges from 20 to 60.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/e.%20brazilian%20currency.JPG)

**Query 3:**

Retrieving the top voted restaurants.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/f.%20votes%20desc.JPG)

**Query 4:**

Retrieving the restaurants whose name starts with Cafe.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/g.%20name%20starts%20with%20Cafe.JPG)

**Query 5:**

Displaying the Restaurants with Excellent rating and which offers Indian dishes.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/h.%20excellent%20rating.JPG)


### Nested queries:

**Query 6:**

Retrieving restaurants which offers Juicy and healthy cuisines.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/i.%20juicy%20and%20healthy.JPG)

**Query 7:**

Displaying the restaurants whose rating is Good and average cost ranges from 1000 to 2000.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/j.%20good%20rating%20and%20avgcost.JPG)

**Query 8:**

Finding the restaurants which offers Pizza and their vote count ranges from 7 to 9.
![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/k.%20pizza%20and%20least%20votes.JPG)

**Query 9:**

Finding the restaurants located in Orlando, serves American cuisine and rating should be excellent.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/l.%20orlando%2C%20american%2C%20excellent.JPG)

**Query 10:**

Restaurants which are located in Athens, currency accepted is Dollar, avg cost ranges from 10 to 20 and should have excellent rating.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Lab-1/Documentation/4/m.%20athens%2C%20dollar%2C%20excellent%2C%2010%20to%2020.JPG)

**References:**

1. http://stevekrenzel.com/finding-friends-with-mapreduce

2. https://acadgild.com/blog/hive-complex-data-types-with-examples

3. https://lucidworks.com/2009/03/31/nested-queries-in-solr/













