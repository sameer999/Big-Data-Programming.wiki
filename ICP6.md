# Siva Sameer Krishna

## Class ID: 35

## **Films**

1. Verify the presence of solr in cloudera with command solrctl.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/a.%20solrctl.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/b.%20solrctl.JPG)

2. Create a new collection films and modify the xml file.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/c.%20editing%20xml.JPG)

3. Once the new collection is created, it is displayed in Solr browser.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/d.%20solr%20browserr.JPG)

4. Uploading the Data from dataset to films collection created in Solr browser. 

Select Documents section, choose type as csv and paste the data in the Document field.

When we click the submit document, it will be uploaded successfully and status is displayed.

5. Go to Query section and start executing the queries.

**Query-1:** retrieving the films whose genre is Comedy.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/e.%20query%201.JPG)

**Query-2:** retrieving the films which are releases after 2002-07-12.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/f.%20query2.JPG)

**Query-3:** Display the name, director name and genre of movies belonging to Crime genre and director name starts with John.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/g.%20query3.JPG)

**Query-4:** Display the name, director name and genre of movies whose names starts with Air and released between 2002 and 2005.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/h.%20query4.JPG)

**Query-5:** Display the name, director name and genre of movies whose name contains Big.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/i.%20query%205.JPG)

### **Bonus:**

**Query-6:** Fuzzy Search

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/fuzzy%20bonus.JPG)

**Query-7:** Proximity Search

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Films/proximity%20bonus.JPG)

## **Books:**

1. Create instance directory and a new collection.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/a.%20instance%20dir%20and%20creating%20collection.JPG)

2. NewCollection created recently is displayed in Solr browser.

3. Go to the Documents section, choose the type as csv, paste the data in the document field and click submit document.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/b.%20uploading%20the%20books%20data%20into%20solr%20browser.JPG)

4. Go to Query section to execute the queries. A Sample query is executed.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/c.%20sample%20query.JPG)

**Query-1:** Display the Books belonging to Scifi genre and are currently in stock.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/d.%20query1.JPG)

**Query-2**: Display the Book(s) written by Glen Cook.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/e.%20query2.JPG)

**Query-3:** Display the name and price of Books authored by Lloyd Alexander and are currently in stock, with price in ascending order .

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/f.%20query%203.JPG)

**Query-4:** Display the name and price of Books which are in stock, with price in ascending order 

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/g.%20query4.JPG)

**Query-5:** Display the name , author name and price of Books whose sequence_i is 2 and above, with price in descending order.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/h.%20query5.JPG)

**Query-6:** Display the name, genre, author name and price of Books which are currently out of stock, with price in ascending order.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/ICP6/Documentation/Books/i.%20query6.JPG)

