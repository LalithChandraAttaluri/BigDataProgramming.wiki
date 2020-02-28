# In Class Programming 5
## Objective:
1. Import and export mySQL Tables to HDFS using sqoop
2. Create Hive Tables through HQL Script and import and export tables to Relational Databases using sqoop
3. Perform three queries from the given text file present in the system
## Tools used for implementation:
Sqoop is designed for transferring bulk data between hadoop and relational databases and also imports and exports data from external databases into hdfs and hadoop to external structured databases. Dataset here is used for the wordcount, statistics of data and identifying patterns using regular expressions. Here we use mysql,hive and sqoop.
## Objective 1:
In this we first start mysql and create a table and put data in it and using the import statement all the data are transferred from mysql to hdfs. Then again create a table with the same parameters on mysql and do not put any data, we will use the export command to transfer the data from hdfs to mysql.Now you can view the table with the data in mysql. Below are the screenshots shown regarding the approach and time taken for each process.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-1.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-2.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-3_1.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-3_2.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-4.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-5.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-6.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/1-6_1.PNG)

## Objective 2:
In this approach we do as the above one but the data is been tranferred between mysql and hive using import and export commands. Below you can find the screenshots

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-1.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-2.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-3.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-4.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-5.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/2-6.PNG)

## Objective 3:
In this I have used the text file already present in the system that is shakespear.txt file. In this we load the data into mysql and then it is imported into hive. Below are the screenshots regarding the process.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-1.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-2.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-3.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-4.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-5.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-6.PNG)
![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP5/Documentation/3-7.PNG)

