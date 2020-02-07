# **IN CLASS PROGRAMMING 2**
### **Objective 1**
Counting the frequency of words in the given input text file using map reduce algorithm
### **Approach**
A new java project is created in Eclipse of Cloudera and all the external jars are imported. Then a java class WordCount is created in which the code is written to count the frequency of words.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/1.png)

This part of the code is used for mapping which reads all the words in the input file and generates key value pairs

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/2.png)

This part of the code is called reducer which takes key value pairs as input and groups the like words together and increments the count of each word depending on the number of key value pairs for each word.

Once the code is written successfully then the jar file is exported.

Initially a directory is created in Hadoop File System (HDFS) to store our input file using the below command

`[cloudera@quickstart ~]$ hadoop fs -mkdir input`

The input text file is stored in input directory of HDFS using the below command.
****
`[cloudera@quickstart ~]$ hadoop fs -put /home/cloudera/wordcount.txt input/`

Finally the Map reduce job is performed using the below command.

`$ hadoop jar /home/cloudera/WordCount.jar WordCount input/wordcount.txt output`

Here our output file that contains our word count is stored in output directory of HDFS.

It's time to visualize our output which is done in Hue. Please find the below screenshot of output.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/Wordcount.png)

### **Objective 2**
Counting the frequency of words in the given input text file that starts with letter 'a' using map reduce algorithm
### **Approach**
The mapping logic for this objective remains same and the logic for counting the words that starts with 'a' is implemented in the reducer block. The reason behind this is that if the logic is implemented in the mapper then the performance is degraded. By this approach the load is almost evenly distributed between mapper and reducer so that performance is improved.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/1.png)

This part of the code is used for mapping which reads all the words in the input file and generates key value pairs

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/3.png)

The purpose of If block in this part of code takes keys as input and increments the word count of the words that only starts with letter 'a'.

Please find the content of our input text file.

**ashes
time
cat
add
add
amazing**

The input text file is stored in input directory of HDFS using the below command.
****
`[cloudera@quickstart ~]$ hadoop fs -put /home/cloudera/wordcount_1.txt input/`

Finally the Map reduce job is performed using the below command.

`$ hadoop jar /home/cloudera/WordCount_startswith_a.jar WordCount input/wordcount_1.txt output1`

Here our output file that contains our word count is stored in output1 directory of HDFS.

It's time to visualize our output which is done in Hue. Please find the below screenshot of output.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP2/documentation/Wordcount_startswith_a.png)

