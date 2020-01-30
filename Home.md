# Title : Installation of Cloudera and Visualize data with Hue
At first, I have installed Oracle Virtual Box and Cloudera-quickstart Vm. 

1. Use the given dataset
  I have downloaded give 2 datasets into my VM.
1. Load it in hadoop hdfs
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/1.PNG)
I have loaded word_list.txt dataset into HDFS.
1. Append it to the first file
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/2.PNG)
I appended shakespeare.txt to word_list.txt, which is in HDFS. This screenshot also shows last few lines.
1. View the first and last lines(approximately 5) of merged dataset using appropriate hdfs commands
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/3.PNG)
This screenshot shows first few lines of word_list.txt
1. Create a new text file and load it into hdfs and try to append all three datasets.
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/4.PNG)
Creating new file and merging it with other 2 files.
1. Visualize file with Hue
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/5.PNG)
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/6.PNG)
![](https://github.com/paul-gmz/ICP1/blob/master/Documentation/7.PNG)

