# In Class Programming 6 for Spark
## OBJECTIVE
Graph Frames in Pyspark/ Scala Consider the datasets attached below Part –1:
* Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
* Triangle Count
* Find Shortest Paths w.r.t. Landmarks
* Apply Page Rank algorithm on the dataset.
* Save graphs generated to a file.
## DATASET
https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv

## FEATURES
* Intellij with scala plugin
## APPROACHES
### IMPORTING DATASET AND CREATING DATAFRAMES
Here we are importing the stations.csv and trips.csv files and are creating the dataframes on the import statement and also printing the schema. We can see from the screenshot below.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Data_Import_1.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Data_Import_2.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Data_Import_3.PNG)

### TRIANGLE COUNT
Triangle count do compute the number of triangles passing through each vertex. The algorithm for the triangle cout is as follows:
* First, Computes set of neighbors for each vertex
* For each edge it computes intersection of sets and sends the count to both vertices.
* Then Compute the sum at each vertex and then we divide by two since each triangle is counted twice. In this below code we have used trianglecount.run() to remove if any duplicates or any self edges are there.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Triangle_Count_code.PNG)

The output for the given column id and the count is shown below.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Triangle_Count_output.PNG)

### SHORTEST PATH
In the below code we compute the shortest path it took from source to destination with respect to landmarks. The shortest path in scala is nothing but the Dijkstra's algorithm. In this algorithm we compute the shortest path from the given source to the target node in a directed graph that is the path with the smallest weight between them.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Shortest_path_code.PNG)

The output for the shortest path is given as below.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Shortest_path_output.PNG)

### PAGE RANK ALGORITHM
Page rank algorithm is the algorithm used by google search to rank weights in their search engines and this is named after larry page. PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.In this below code we run the page rank until convergence to tolerance and then displaying the final results.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Page_rank_code.PNG)

The output is show below.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Page_rank_output_1.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Page_rank_output_2.PNG)

### GRAPHS SAVED IN FILE
In this below code the created graphs are savesd into the csv files on desktop.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Save_file_code.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Save_file_output.PNG)

## BONUS
### BREADTH FIRST SEARCH
Breadth-first search is an algorithm for traversing tree or graph data structures and it starts at the tree root, and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level. The below code in which we have executed the bfs tree on the id column.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Bonus_code.PNG)

The output shows the bfs execution below.

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP6_Module2/Documentation/Bonus_output.PNG)