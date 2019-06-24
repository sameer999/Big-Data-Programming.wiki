# Siva Sameer Krishna. Yarlagadda

## Class ID: 35

# 1.

Starting mysql service

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/starting%20mysql%20service.JPG)

List of all existing databases are displayed using command 'show databases'.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/list%20of%20existing%20databases.JPG)

Creating a new database d1 and using it for ICP tasks.
 
Also creating a table and adding few records to it.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/creating%20new%20database%20and%20new%20table.JPG)

Using Sqoop table is imported to Hadoop

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/importing%20table%20to%20hadoop%20using%20sqoop.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/importing%20table%20to%20hadoop%20using%20sqoop2.JPG)

Using Sqoop, importing the table to a target directory.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/importing%20target%20directory%20using%20sqoop1.JPG)

Check the directory is imported properly or not.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/verifying%20the%20imported%20directory.JPG)

Table is created i mysql to export from Hadoop to Mysql.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/creating%20new%20table%20emp.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/exporting%20table%20emp.JPG)

Once it is exported, display the table in mysql.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%201/exported%20table%20emp%20in%20mysql.JPG)


# 2.

.hql file is downloaded from source code and it is modified.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/hql%20script.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/b.%20hql%20script.JPG)

Displaying the file in Hive warehouse.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/c.%20hive%20warehouse.JPG)

Creating a new table in  mysql

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/d.%20new%20table%20employyes.JPG)

Using sqoop command, table is exported to mysql.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/e.%20exporting%20table%20employees%20to%20mysql.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/f.%20exporting%20table%20employees%20to%20mysql.JPG)

After exported successfully, it is displayed in mysql.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%202/g.%20employees%20table%20in%20mysql%20after%20export.JPG)


# 3.

Creating a new table stocks and loading data from dataset into table created.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/creation%20of%20table%20stocks%20and%20loading%20data.JPG)

Create another table in mysql.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/b.%20creating%20stocks%20table%20in%20mysql.JPG)

Export stocks from hive to mysql, using sqoop

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/c.%20exporting%20stocks%20table%20from%20hive%20to%20mysql.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/d.%20exporting%20stocks%20table%20from%20hive%20to%20mysql.JPG)

Once it is exported to mysql, Display the stocks table.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/e.%20stocks%20table%20in%20mysql%20after%20export.JPG)

Calculating the statistics on table stocks

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/f.%20statistics.JPG)

Finding the word count

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/g.%20word%20count.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/h.%20word%20count.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/i.%20word%20count.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/j.%20word%20count.JPG)

retrieving stocks whose opening and closing prices are less than 2.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/k.%20difference%20open%20and%20close%20less%20than%202.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/l.%20difference%20open%20and%20close%20less%20than%202.JPG)

Displaying the stocks which are in huge quantity, limit by 10

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/m.%20top%2010%20stocks%20quantity.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/n.%20top%2010%20stocks%20quantity.JPG)

Displaying the stocks with maximum quantity of val5 and also displaying their corresponding val4 and val6 values.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/o.%20stocks%20with%20maximum%20quantity%20val5.JPG)

Retrieving given input using regular expression

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/p.%20regex%20to%20identify%20given%20input.JPG)

## Bonus

Saving the results of word count in a hive table

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/q.%20saving%20query%20results%20into%20hive%20table.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/r.%20saving%20query%20results%20into%20hive%20table.JPG)

Displaying the saved hive table .

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/r.%20checking%20table%20word%20count.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP5/Documentation/part%203/s.%20checking%20table%20wordcount.JPG)

