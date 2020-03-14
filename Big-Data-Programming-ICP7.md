# In Class Programming 7
## Objective:
Write a document and include your CQL screen shots for the commands below. Use the datasets provided to you in class and create a KEYSPACE with the name “bigdata” . You have the flexibility to change data according to your requirements.

1. List the empID,ename,jobtitle,and hiredate of employee from the employee table.
2. List the name,salary of the employees who are clerks.
3. List the name,job,salary of every employee joined on ‘february18,2000’.
4. List name and annual salary of all the employees.
5. Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

## Dataset:
We use the following dataset from the below link.

https://umkc.box.com/s/vpv1xwng1j7f02msrxxgd0zel48umnss

## Tools used:
* Cassandra to be downloaded from datastax
* python version must be 2.7.
* JDK is needed.

## Approach:
First we need to install the cassandra file in windows and after that open command prompt and go to that bin folder and type cassandra to start cassandra server. Then open an another command prompt and type cqlsh to start the server simuntaneously. Then enter the following queries which will be shown below. First we need to create the table and give the column names accordingly and then we need to load the given dataset that is the csv file into the created table. Before that create the keyspace. Below are the screenshots which show creation of keyspace, table, and loading the csv file into the table.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/keyspace_creation.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/table_creation.PNG)

## Query 1:
Show the details of employee name,number,jobtitle and hiredate

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/1.PNG)

## Query 2:
Display the empname and salary of the employees who are clerks.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/2.PNG)

## Query 3:
Displaying the name,job,salary of every employee joined on ‘february18,2000’.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/3.PNG)

## Query 4:
Display empname and annualsalary of all employees.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/4.PNG)

## Query 5:
Displaying the  employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP7/5.PNG)