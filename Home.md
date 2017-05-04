# hanythingondemand


***

### For updated documentation, see http://hod.readthedocs.io/en/latest/

***

## Administrators
If you are an administrator of a cluster running the Torque resource manager, see the page regarding [[Administration]].

## Introduction
The `hanythingondemand` module provides a set of scripts to easily set up an ad-hoc Hadoop cluster through PBS jobs. This ad-hoc Hadoop cluster will expose a `screen` session on one of the nodes from which you can login and run jobs.

* When requesting `n` nodes, the job will use 1 node to start the main services (such as `namenode`, `jobtracker`, etc.) and client screen; and will use the remain `n-1` nodes to start the actual work related services (such as datanodes, tasktrackers, etc)  
* HOD supports spawning clusters using Yarn as well as [[Spark]]. If your job runs as mapreduce1, then it *should* run under Yarn with no changes required.
* HOD also supports HDFS and HBase

## Setup an ad-hoc cluster  

## Setup cluster  

The required steps to get started are fairly simple (from the loginnode)  

1. Run `module load hanythingondemand`. If you leave out the version you will normally be given the most recent version and that's usually ok.
2. Submit a job (default requests 5 nodes and has no email notification enabled)  
`hod_pbs.py -C --config-config /path/to/hod.conf`

  To submit a job to requisition 10 nodes, you can use the following:  
`hod_pbs.py -C -n10 --config-config /path/to/hod.conf`
  
### Using the cluster
1. On the loginnode, wait until the job starts. You can check the state of the job with:   

`hod_pbs.py`  

You can also use the `-m` option to receive a notification email for when the job began (see options below). When the job is running (state R), you will get something like:
  
`Found 1 job Id 3475180.master.gengar.gent.vsc State R Node node069.gengar.gent.vsc`  

2. Login to the node using ssh (in this example node069.gengar.gent.vsc)  
`ssh node069.gengar.gent.vsc`  
3. Connect to the screen session using:  
`screen -S HODclient -x`  

All is ready to start using hadoop within this screen session. If you need extra modules (eg Hive), you can load them with within the session. 

4. To stop intermediate work, detach from the screen session using `Ctrl-a d` key combination  
5. To stop the cluster completely, delete the job using `qdel` (the job id is printed with `hod_pbs`)  

#### Initialise the environment
If (for whatever reason) you want to setup the environment as it exists in the screen session, login on the (client) node and do:  

```
source /tmp/hod/$USER/0/localclient/config/environment
source /tmp/hod/$USER/0/localclient/config/hadoop-env.sh
```

## Options

* `hod_pbs.py -h` returns all options.  
* The following options are the most common ones  
  * Resource manager options  
    * `-n` request number of nodes (default 5 nodes)  
    * `-m` submit mail at different mail points (eg -m b will send an email when the job is started)  
    * `-l` walltime, in hours (default is 48 hours)  
  * Service options  
    * `--hbase_on` also starts the required HBase services  
  * HOD options  
    * `--hod_script=/path/to/script` will execute the script in the screen environment. (Useful to preprocess data or start actual work)  

## Example
After allocating the Hadoop cluster, you can use hadoop commands on it:

* Make directory in HDFS (if using HDFS):

`hadoop dfs -mkdir /mapredsystem/$USER`

* Put data on cluster
Your administrators may have declined to use HDFS in their environment. This means you don't need to stage data in and out of the system and you might be taking advantage of Inifiband interconnects, etc. 

If they have provided you with configurations that use HDFS, then there are two ways to get data into the Hadoop cluster: using the the HDFS provided, or ignore it and use the native file system. 

Depending on your work load and environment it might not make sense to move the data into HDFS. If your system has a parallel file system (Lustre, GPFS, ets) then you can simply use the `file://` protocol prefix.

Using HDFS you can use the following:

`hadoop dfs -put /usr/share/dict/linux.words /mapredsystem/$USER`

If you decide to ignore the HDFS provided then you can use the underlying file system using the `file://` prefix. For example:

`hadoop jar wordcount.jar WordCount 'file://$SOME_GPFS_MOUNT/data/corpora/gutenberg/*' file://$SOME_GPFS_MOUNT/output/job_hod_pbs_$(date +%Y%m%d-%H%M%S)`

The `$(date +%Y%m%d-%H%M%S)` is merely to make the output directory new for each run (with a somewhat predictable name).

Here are some common operations using HDFS:

List files: `hadoop dfs -ls /mapredsystem/$USER`

Show end of file: `hadoop dfs -tail /mapredsystem/$USER/linux.words`

Run actual hadoop job to count words in file:

`hadoop jar $SOFTROOTHADOOP/hadoop-examples-${SOFTVERSIONHADOOP}.jar wordcount /mapredsystem/$USER/linux.words /mapredsystem/$USER/wordcountres`

* Get result directory:

`hadoop dfs -get /mapredsystem/$USER/wordcountres .`

# Hadoop usage  
## Hadoop   
### data stage/in  
* use dfs -put and -get for small and/or simple copies.  
 * the data is streamed from the node running the hadoop command to HDFS   
* use distcp for large stagein and/or stageout activity  
 * eg copy multi GB files from GPFS in HDFS  
 * http://hadoop.apache.org/common/docs/r0.20.2/distcp.html  

## Hive

Hive provides a SQL like access to data. The SQL queries are executed using the MapRed framework.  
* It should NOT be used as a replacement of a database if you require   
 * a relational database (RDBMS with ACID compliance). Use a (traditional) database for that (eg MySQL/PostgreSQL/Oracle/...)  
 * Low latency (look at HBase or traditional databases)  
  * most traditional databases nowadays also provide improved support for unstructured/key-value data  

### Usage with hanythingondemand

Hive creates some local files (derby.log and directories metastore_db and TempStatsStore), so work in a separate directory.  

* No special modifications are need to get started if HOD is used, only the Hive module needs to be loaded with `module load Hive`  

## Advanced
* [[Where are my log files?|Logging and Configuration]]  
* [[How can I access the web services?|WebServices]]

### Info
* [Getting Started with Hive](https://cwiki.apache.org/confluence/display/Hive/GettingStarted)
* For the MovieLens example get the 100k smaple data from [here](http://www.grouplens.org/node/73)

# More info 

* [Official Apache Hadoop tutorial](http://hadoop.apache.org/common/docs/current/mapred_tutorial.html)
* [IBM Hadoop tutorial](http://www.ibm.com/developerworks/linux/library/l-hadoop-1/)
