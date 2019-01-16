Please describe your purpose.  What you did, How you did it etc.  



The main objective for the cloud cluster team was to run the spark job (jar) in AWS EMR cluster triggered remotely from a local computer. 

There are many way to trigger spark job remotely from a local computer in AWS EMR. The method that we used was to call ssh-action from oozie which runs a bash script with "spark-submit" command to run a spark job. 

The way this method works is that we connect to EMR using ssh-action from oozie<sup>*</sup>. Once we are connected, we already have a shell script file prepared in EMR that we run, which has "spark-submit" commands. Spark Jar, and input files for spark job was already put in place Aws EMR. The output of this spark job was migrated to s3 bucket so that OLAP team would analyze the output data for further analysis.

One slight problem with this method is that oozie would not know the status/progress of the spark job running in EMR. Hence, it runs "infinitely" from the perspective of Oozie. This job needs to be the final job in the oozie workflow. 
     

## How to Configure Cloud Cluster

If EMR key is encrypted then decrypt it to allow passwordless ssh login.

* Copy secure key to id_rsa.
```
cp emr-secure-key.pem id_rsa
```
Decrypt the copied key
```
ssh-keygen -p -f id_rsa
```
Move id_rsa to .ssh directory 
```
mv id_rsa ~/.ssh/id_rsa 
```
Create an ssh-action within an Oozie workflow. 

``` xml
 <action name="oozie-ssh">
   <ssh xmlns="uri:oozie:ssh-action:0.1">
       <host>${emr_hostname}</host>
       <command>/home/hadoop/test.sh 2> /home/hadoop/SparkCommand.log</command>
 	       <capture-output/>
    </ssh>
    <ok to="end"/>
    <error to="kill"/>
 </action>
```

Copy the output of the command and use it for localhost in name_node and job_tracker
```
hostname -f
```
Specify the hostname and localhost in the job.properties file. 

``` conf
#Configuration Parameters
name_node = hdfs://localhost:8020
job_tracker = localhost:8032
emr_hostname = emr_hostname@emr_ipaddress
Oozie.wf.application.path = /path_to_workflow_in_hdfs
Oozie.use.system.libpath = true
Oozie.action.ssh.allow.user.at.host = true