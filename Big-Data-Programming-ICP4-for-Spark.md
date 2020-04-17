# In Class Programming 4 for Spark
## Objective:
1. Spark Streaming using Log File Generator: Spark Streaming using log file generator.
2. Spark Streaming for TCP Socket: Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
## Tools Used:
* Pycharm with Spark
## Algorithms:
## 1. Log File Generator:
### Code Snippet:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task1_files_code.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task1_streaming_code.PNG)

In this code above it shows the log file generation in data streaming. In file code when we run it it creates 30 files one after the other in a interval of 5 seconds and these files are stores the content from lorem.txt using the code and all the files created under the log folder. Whereas in the streaming code it creates the streaming of data from the txt files that are created from the file.py code. streaming will execute each in 3 seconds of time and here we are finding the word count from each file we are reading. First we run the file.py code and the log txt files creation continues and at the same time the streaming.py code also executes where we see the word count. Below are the screenshots which show the output.

### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task1_files_output.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task1_streaming_output.PNG)

## 2. TCP Socket:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task2_tcp_code.PNG)

In the above code first we create the streaming context with 2 threads and batch interval of 5 and a dstream is created which connect to hostname and port number. First here the lines are divided into words then we count each word in each batch and we print them. First we execute the tcp.py in pycharm while on the same side we need to open the command prompt and use netcat. for that first we need to install netcat. after installing while running the program we need to type the nc -l -p port number command then type some words. These words will be shown as the output in the execution part. Below you can see the outputs screenshot.

### Output:

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task2_tcp_cmd_output.PNG)

![](https://github.com/LalithChandraAttaluri/BigDataProgramming/blob/master/ICP4_Module2/Documentation/Task2_tcp_console_output.PNG)

## References:
https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html