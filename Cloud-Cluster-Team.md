# Responsibilities 
The objective of the cloud cluster team is to run the Spark job (jar) in AWS EMR cluster triggered remotely from a local computer. 

There are many ways to trigger Spark job remotely from a local computer within AWS EMR. We developed an ssh action in Oozie on a local machine which runs a bash script on the EMR cluster. The bash script contains the "spark-submit" command and uploads the output to an AWS s3 bucket. 

We connect to EMR using ssh-action from oozie<sup>1</sup>. Once a connection has been established, a prepared shell script is run on the EMR which has "spark-submit" commands. Spark Jar, and input files for Spark job have been put in place within the AWS EMR cluster. The output of this Spark job is migrated to a S3 bucket for visual analysis via an OLAP team.

One slight problem with this method is that Oozie would not know the status/progress of the Spark job running in EMR. Hence, it runs "infinitely" from the perspective of Oozie. As such, this job needs to be the **final** job in the Oozie workflow. 
     

## Configuring the Cloud Cluster

If the EMR key is encrypted, decrypt it to allow passwordless ssh login.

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
Specify the hostname and localhost in the ```job.properties``` file. 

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