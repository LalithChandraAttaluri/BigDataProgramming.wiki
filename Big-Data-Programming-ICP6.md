# In Class Programming 6
## Objective
1. We have given two datasets books.csv and films.csv. Using the two datasets we need to write 5 queries on each dataset.
2. Bonus question includes the proximity search,fuzzy search and partial match.

## Tools Used
Solr is designed for full-text serach. The datasets are in the format of csv which are loaded into solr by doing modifications in the schema.xml file. Then the queries are created and are executed on solr.

## Schema.xml File:
It is of the films dataset where the modifications are made.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/SCHEMA%20FILE.png)

## Queries on Books Dataset:
1. List of rows where the name of the book includes Game of thrones

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/books_1.PNG)

2. Displaying all the rows which have the prices between 5.00 and 7.99

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/books_2.PNG)

3. Showing all the rows where instock includes true

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/books_3.PNG)

4. Displaying all the rows which have the genre as scifi

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/books_4.PNG)

5. List all rows which have the genre as fantasy not the scifi and the catergory is book

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/books_5.PNG)

## Queries on Film Dataset:
1. Displaying rows where the movies are directed by lee sang il

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/films_1.PNG)

2. Displaying rows where the movies are directed by Danny Boyle with an exact pattern match.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/films_2.PNG)

3. Displaying the films that are released in 2008.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/films_3.PNG)

4. List rows where genre is disaster film

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/films_4.PNG)

5. Displaying the rows the movies are released between the following dates

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/films_5.PNG)

## Bonus:

1. Fuzzy search where 20% is matched

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/fuzzy_search.PNG)

2. Proximity search

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6/Documentation/proximity_serach.PNG)
