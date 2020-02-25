# In Class Programming 4
## Objective
1) To create Hive Tables and to Perform the Queries for Petrol Data given.
2) To create Hive Tables and to Perform Queries for Olympics Data.
3) To create Hive Tables and Perform Queries on Movielens dataset which has 3 datasets as movies, users and ratings.
## Approach for Petrol dataset:
Initially we have to connect to hive and create a table "petrol" with respective column names and data types using the below command

`create table petrol(distributer_id string, distributer_name string, amt_IN string, amt_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated BY ',' stored as textfile;`

The next step is to to load the required data that is present in "petrol.txt" which is been already downloaded using the below command.

`load data local inpath '/home/cloudera/Downloads/petrol.txt' into table petrol;`

### Query 1:
In this query we display the total petrol in volume which sold by the each distributer and output is as follows:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_1.1.PNG)

### Query 2:
In this query we display the top 10 distributors ids for selling the petrol and also the total amount of petrol sold in volume by each distributor. The command and output is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_1.2.PNG)

### Query 3:
In this query we display the 10 distributor ids who sold the petrol in lease amount. The commands and output is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_1.3.PNG)

### Query 4:
In this query we display the distributors which have the difference of petrol sold in volume in and out and the difference should be greater than 500. The command and the output is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_1.4.PNG)

## Approach for Olympic Dataset
Initially we have to connect to hive and create a table "petrol" with respective column names and data types using the below command

`create table olympic(athelete string, age int, country string, year string, closing string, sport string, gold int, silver int, bronze int, total int) row format delimited fields terminated BY '\t' stored as textfile;`

The next step is to to load the required data that is present in "olympic_data.csv" which is been already downloaded using the below command.

`load data local inpath '/home/cloudera/Downloads/olympic_data.csv' into table olympic;`

### Query 1:
In this query we display the list of total number of medals won by the countries for swimming sport. The command and the output is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_2.1.PNG)

### Query 2:
In this query we display the year and the total number of medals won by the paticular country that is india and is grouped by the year. The command and result is as follows:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_2.2.PNG)

### Query 3:
In this query we display the total number of medals won by each country along withe country name and the command, result is as follows:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_2.3.PNG)

### Query 4:
In this query we display the total number of gold medals won by each country and the command, result is as follows:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_2.4.PNG)

### Query 5:
In this query we display the year, total number of medals won for the sport shooting and also displays the country wise and year classification. The command and result is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_2.5.PNG)

## Approach for Movielens dataset
Movielens dataset has 3 datasets movies, users and ratings. Initially we have to create the tables for movies, users and ratings. The commands for crearing tables are mentioned below.

`create table movies (movieId STRING, title STRING, genres ARRAY<STRING>) row format delimited fields terminated by ',' collection items terminated by '|' stored as textfile;`

`create table ratings (userId STRING, movieId INT, rating DECIMAL(2,1), timestamp STRING) row format delimited fields terminated by ',' stored as textfile;`

`create table users (userId INT, gender STRING, occupation INT,zipcode INT) row format delimited fileds terminated by ',' stored as textfile;`

The next step is to load the data into tables from the downloaded text files. The commands for loading data is mentioned below.

`load data local inpath '/home/cloudera/Downloads/movies.csv' into table movies;`

`load data local inpath '/home/cloudera/Downloads/ratings.csv' into table ratings;`

`load data local inpath '/home/cloudera/Downloads/users.txt' into table users;`

### Query 1:
In this query we will list all movies with genre of movie is “Action” and “Drama”. The command and the output is:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_3.1.PNG)

### Query 2:
In this query we will list movie ids of all movies with rating equal to 5.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_3.2.png)

### Query 3:
In this query we will list top 11 average rated "Action" movies with descending order of rating.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4/Documentation/ICP4_3.3.png)



