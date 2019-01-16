Please describe your purpose.  What you did, How you did it etc.  



The main objective for the cloud cluster team was to run the spark job (jar) in AWS EMR cluster triggered remotely from a local computer. 

There are many ways to trigger spark job remotely from a local computer in AWS EMR. We developed an ssh action in Oozie on a local machine which runs a bash script on the EMR cluster. The bash script conatin the "spark-submit" command and uploads the output to an AWS s3 bucket. 

We connect to EMR using ssh-action from oozie<sup>1</sup>. Once we are connected, a prepared shell script is run EMR which has "spark-submit" commands. Spark Jar, and input files for spark job have been put in place within the AWS EMR cluster. The output of this spark job is migrated to s3 bucket so that an OLAP team can analyze the output data for presentation.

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
```
### Notes: 
<sup>1</sup> If your pem key is passphrase protected, unecrypt it. Move unecrypted pem file as id_rsa to ~/.ssh/ in your local machine. This will allow you to ssh passwordless from the terminal. 
