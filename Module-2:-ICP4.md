# Siva Sameer Krishna. Yarlagadda

## Class ID: 35

## 1. Spark Streaming using logs

**Streaming program:**

Each word is associated with count 1 and if same word occurs again its count is incremented.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/2.%20streaming%20py.JPG)

**Creating log files:**

After executing streaming.py, logfile.py should be executed.

30 log files are created and word count is displayed as output.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/1.%20logfile%20generator.JPG)

### Output:

**Log files created:**

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/4.%20generated%20logfiles%20output.JPG)

**Word count: **

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/3.%20word_count%20output.JPG)

## 2. Tcp socket streaming

Program actively listens for data on 5000 port and whenever data is arrived it starts processing and calculates the word count.

Netcat tool is used for giving input.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/5.%20tcp%20socket%20streaming_wordcount.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/6.%20netcat%20commands.JPG)

### Output:

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/7.%20tcp%20socket%20wordcount%20output.JPG)

## Bonus

## 3. Finding char count using TCP socket streaming

Port 5000 is used for taking the input from netcat.

Calculates the length of word and display as output.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/8.%20char%20count.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/9.%20netcat%20commands%20for%20tcp%20stream%20char%20count.JPG)

### Output:

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/10.%20char%20count%20output.JPG)

## 4. Window operation and Join

Given input stream is split into window batches.

Window length is given as 10 and sliding length is also given.

Finally window streams are joined and displayed as output.

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/11.%20window%20join.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/12.%20net%20cat%20window%20join.JPG)

![](https://github.com/sameer999/Big-Data-Programming/blob/master/Module2_ICP4/Documentation/13.%20window%20join%20output.JPG)

### References:

1. https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html










