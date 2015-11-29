If you are running Spark on a cluster it is necessary to configure Spark to take advantage of the computing capacity of your system. For a more detailed explanation of tuning Spark resource allocation and parallelism, and writing more efficient Spark programs, see [here](http://blog.cloudera.com/blog/2015/03/how-to-tune-your-apache-spark-jobs-part-1/) and [here](http://blog.cloudera.com/blog/2015/03/how-to-tune-your-apache-spark-jobs-part-2/) – particularly the section "Tuning Resource Allocation".

## Tuning CPU Resources
In general when you are running Warcbase through the Spark shell you will want to pay attention to the settings `--num-executors` and `--executor-cores`. `--executor-cores` determines the number of worker threads to run under each executor process. It might seem like a good idea to have Spark use all or most of the cores available on each machine, but this can negatively affect HDFS I/O throughput. We suggest being conservative with this value – e.g., between 1 and 5, on a multi-core machine. `--num-executors` sets the total number of executor processes to start across the entire cluster. Set this by determining how many executors you can run per machine based on the number of cores you have selected, and multiply by the number of nodes in your cluster.

### Example
Say you have a cluster with 25 compute nodes, each with a total of 16 cores. A good configuration might be 5 cores per executor, and 3 executors per machine. To run Warcbase through `spark-shell` with these parameters, enter the following at the command line:

`spark-shell --jars target/warcbase-0.1.0-SNAPSHOT-fatjar.jar --executor-cores 5 --num-executors 75`

## Tuning Memory
Depending on the demands of your job it may also be advantageous to increase the amount of memory allocated to each executor beyond the default of 1G. This is set by the flag `--executor-memory`. The maximum amount of memory to allocate should be equal to the total amount of memory per node divided by the number of executors running on each node, minus the executor memory overhead, which defaults to `0.07 * executor-memory` and a minimum of 384M.

### Example
Say each node in your cluster has 64G of memory and you have allocated 3 executors per node. The maximum amount of memory you could consider requesting is (64/3) - (64/3)*.07 = 19.84 ~= 19G. You would add `--executor-memory 19G` to your `spark-shell` command line.

## Further Tuning
Monitor your Spark jobs with the Spark shell web UI at `http://<driver-node>:4040`. Here you can watch the resources being consumed as your job progresses, facilitating further adjustments.