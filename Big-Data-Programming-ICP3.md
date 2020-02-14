# IN CLASS PROGRAMMING 3
## Objective
To create the matrix multiplication program using map reduce algorithm.
## Approach
The below images represent the code snippets of MatrixMultiply.java, Map.java and Reduce.java
### MatrixMultiply.java:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/Code_Snippet_Matrixmultiply.png)

### Map.java:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/Code_Snippet_Map.png)

### Reduce.java:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/Code_Snippet_Reduce.png)

In this we have two classes that are the mapper and reduce classes and one main class for the matrix multiplication. Suppose we have two matrices as m and n in the mapper phase, each element of both the matrices are divided into key and value pairs so the tuples for m matrix is in the form of (i,j,mij) and n matrix tuples are (j,k,njk). In this phase the key and value pairs are generated in the form of (i,k)(m,j,mij). After this it goes to the reducer phase where the pre-processing is done which means the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.
## Inputs:
### Matrix m:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/input_m.PNG)

### Matrix n:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/input_n.PNG)

## Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP3/Documentation/output_matrixmultiply.PNG)
