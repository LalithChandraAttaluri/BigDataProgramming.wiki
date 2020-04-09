# In Class Programming 3 for Spark
## Objective:
Perform DataFrames & SQL in Scala/Pyspark by Considering the dataset given.
* Import the dataset and create data frames directly
* Save data to file
* Check for Duplicate records in the dataset
* Apply Union operation on the dataset and order the output by Country name
* Use Groupby Query based on treatment. 6.Apply the basic queries related to Joins and aggregate functions
* Write a query to fetch 13th Row in the dataset
## Tools Used:
* Intellij with the scala plugin
## Tools Used:
https://umkc.box.com/s/xaaz45tnk2k1j51gnm2f7zt9vin9v12b
## Approaches:
## IMPORT, SAVE, UNION AND GROUP
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Union_groupby_code.PNG)

In the above code you can see that first we download the dataset into our system and then using sqlcontext we read and then load the data which is in the format of csv file. After that the loaded data is saved into a file and tablename is specified. In this union query we take the care optics column which contains yes,no and not sure data in it and when we apply union on it first the union is done on yes and no and gives out the common ones in them and the it is ordered by another column. Whereas in the group by query it done on the treatment column. The outputs for the queries are shown below.
### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Union.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Groupby.PNG)

## Duplicate Records:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Duplicate_records_CodePNG.PNG)

In this code we are checking the duplicate records for the dataset. here we are selecting count and the column 3which is grouped by column 3 and the count should be greater than 1. Below is the output for the query.

### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Duplicate_records_output.PNG)

## Fetching 13th Row:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Fetch_row13_Code.PNG)

In this code first we import ,load and save the data into the file. Then in this query take is used to retrive a specific row in the table or the csv file and it is extended by .last as it eliminates all the other rows except for the mentioned row in the brackets. The output is shown below.

### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Fetch_row13_Code.PNG)

## Joins:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Joins_Code.PNG)

In this code we show how we join two tables using the join operation. Here we loaded the same table twice and then divide into two tables. so, the original size of the file here is twice of the original csv file. Then we apply the join query on column 3 of first table to the column 3 on second table on selecting the column 3,4 on first and second tables. Following is the output shown.
### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Joins.PNG)

## Aggregate Functions:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Aggregate_Functions_code.PNG)

In this code after loading and saving the data into the file. The count query depicts the total count of the column 1 that is the age. Following is the output shown.
### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Aggregate_Functions.PNG)

## Sum:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Sum_code.PNG)

In this code after importing, loading and saving the data into the file. The sum query shows the total sum of the first column which is the age column of the persons where sum is the addition of individual age of the person. Following shows the output of the query.
### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3_Module2/Documentation/Sum.PNG)

## References:
* https://spark.apache.org/docs/1.6.0/sql-programming-guide.html
* http://allaboutscala.com/big-data/spark/