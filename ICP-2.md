**Task:**

1.To count the number of words in a text file with some data using map reduce algorithm.

2.To count the number of words starting with a letter "a".

 **Pre-requisites:**

1.Cloudera 

2.virtual Box

3.Eclipse IDE

**Approach**:

1.Create new java project in eclipse IDE.

2.Add the external jars from the file system related to Hadoop by clicking usr>lib>hadoop.

3.Add all the external jars from the client by clicking Hadoop>client.

4.Create a new class by right clicking the project.

5.Write the code 

6.Export the wordcount.jar file

7.Create an input text file with some data in the cloudera terminal.

8.Copy the code from local system to HDFS

9.Create an output file and run the code.

**Code**:

import java.io.IOException;
import java.util.StringTokenizer;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class wordcount {

    public static class TokenizerMapper
            extends Mapper<Object, Text, Text, IntWritable> {

        private final static IntWritable one = new IntWritable(1);
        private Text word = new Text();

        public void map(Object key, Text value, Context context
        ) throws IOException, InterruptedException {
            StringTokenizer itr = new StringTokenizer(value.toString());
            while (itr.hasMoreTokens()) {
                word.set(itr.nextToken());
                if(word.toString().startsWith("a")){
                context.write(word, one);

            }
        }
    }
    } 
    public static class IntSumReducer
    extends Reducer<Text, IntWritable, Text, IntWritable> {
private IntWritable result = new IntWritable();

public void reduce(Text key, Iterable<IntWritable> values,
                   Context context
) throws IOException, InterruptedException {
    int sum = 0;
    for (IntWritable val : values) {
        sum += val.get();
    }
    result.set(sum);
    context.write(key, result);
}
}

public static void main(String[] args) throws Exception {
Configuration conf = new Configuration();
Job job = Job.getInstance(conf, "word count");
job.setJarByClass(wordcount.class);
job.setMapperClass(TokenizerMapper.class);
job.setCombinerClass(IntSumReducer.class);
job.setReducerClass(IntSumReducer.class);
job.setOutputKeyClass(Text.class);
job.setOutputValueClass(IntWritable.class);
FileInputFormat.addInputPath(job, new Path(args[0]));
FileOutputFormat.setOutputPath(job, new Path(args[1]));
System.exit(job.waitForCompletion(true) ? 0 : 1);
}
}

**Input**

![](https://github.com/srnxb/Big-Data-Programming/blob/master/inputICP2.PNG)

**Output1**

![](https://github.com/srnxb/Big-Data-Programming/blob/master/icp2screen3.PNG)

**Output2**

![](https://github.com/srnxb/Big-Data-Programming/blob/master/outputICP2.PNG)

**Limitations**

Doing execution in the cloudera terminal using eclipse IDE is giving errors.
 
**References**

1.https://www.youtube.com/watch?v=kF-63_2e1Kk





