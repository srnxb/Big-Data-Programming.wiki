Welcome to the Big-Data-Programming wiki!
 # **ICP 1**
## **Task:**
Two datasets have been given and we are supposed to append the two and visualise them in Hue. After this another text document is to be created all three files are need to be appended.
The two datasets are shakespeare.txt and word_list.txt
## **Procedure**
The commands that I have used are:
--> hadoop fs -copyFromLocal "address of the file1" - this command - is used to load local file into hdfs.

--> hadoop fs -appendToFile "address of the file2" "name of file1"- is used to append file2 to file1.

--> hadoop fs -copyFromLocal "address of the file3" - is used to load new txt file into hdfs.

--> hadoop fs -appendToFile "address of the file3" "name of file1"- is used to append file3 to file1.

--> hadoop fs -cat file1| head -5 - to display first five lines of file

--> hadoop fs -cat file1| tail -5 - to display last five lines of file



![](https://github.com/srnxb/Big-Data-Programming/blob/master/Icp1screenshot.PNG)

To visualize the data in hue we have to open hue in cloudera browser 

![](https://github.com/srnxb/Big-Data-Programming/blob/master/Icp1screenshot3.PNG)

The all three files are appended and I have displayed last five lines 

![](https://github.com/srnxb/Big-Data-Programming/blob/master/Icp1screenshot2.PNG)







