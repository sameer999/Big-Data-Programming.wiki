# Siva Sameer Krishna. Yarlagadda

# Class id: 35

**Github link: https://github.com/sameer999/Big-Data-Programming/tree/master/ICP4**

**Video link: https://drive.google.com/drive/folders/1HV7F0VCgyObiOjItoSopD-pHCg36Mhvw?usp=sharing**

## Hive Queries on Petrol data:

1. Creating a table petrol and loading dataset into created table petrol.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/1.%20create%20table%20and%20loading%20dataset%20into%20table%20petrol.png) 

2. Total volume of Petrol sold by each and each distributor

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/2.%20distributor%20%26%20volume.png)

3. Top 10 distributor id's who sells petrol and display their volume individually

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/3_1.%20top%2010%20ids%201.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/3_2.%20top%2010%20ids%202.png)

4. Top 10 distributor names who sells less volume of petrol

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/4_1.%20top%2010%20least%20vol%201.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/4_2.%20top%2010%20least%20vol%202.png)

5. Difference between volume_in and volume_out is illegal if it exceeds the given limit with respect to each year(taken as 450).

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/5.%20Vol_in-%20Vol_out.png)

## Hive Queries on Olympics data

1. Creating a table Olympics and loading dataset into table created.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/6.%20create%20olympic%20and%20loading%20data%20into%20hive%20table.png)

2. Number of swimming medals won by each country

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/7_1.%20medals%20in%20swimming%201.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/7_2.%20medals%20in%20swimming%202.png)

3. Total number of medals won by India in each year

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/8.%20medals%20won%20by%20India.png)

4. Number of medals won by each country

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/9_1.%20medals%20won%20by%20each%20country.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/9_2.%20medals%20won%20by%20each%20country%202.png)

5. Number of Gold medals won by each country

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/10_1.%20gold%20medals%20won%20by%20each%20country%201.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/10_2.%20gold%20medals%20won%20by%20each%20country%202.png)

6. Number of shooting medals won by each country year wise

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/11_1.%20shooting%20medals%20year%20wise%201.png)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/11_2.%20shooting%20medals%20year%20wise%202.png)

## Bonus - Hive Inner join Queries

1. Creating a new table and inserting the data from petrol

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/12_1.%20creating%20new%20table%20and%20inserting%20data_bonus.png)

2. Creating another table and inserting data 

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/12_2.%20creating%20another%20table%20and%20loading%20data_bonus.png)

3. Inner join query 1

select distinct t1.distributer_id,t1.distributer_name,t1.amt_in,t1.amt_out,t2.vol_in,t2.vol_out,t2.year FROM new_table t1 JOIN new_petrol t2;

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/12_3.%20inner%20join_1_bonus.png)

4. inner join query 2

select distinct t1.distributer_id,t1.distributer_name,t1.amt_in,t1.amt_out,t2.vol_in,t2.vol_out,t2.year FROM new_table t1 JOIN new_petrol t2 ON(t1.distributer_name="reliance");


![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP4/Documentation/12_4.%20inner_join_2_bonus.png)



























































































+


