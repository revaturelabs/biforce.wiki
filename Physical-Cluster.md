![Revature Logo](https://github.com/pjw6193/caliber/raw/master/images/rev-brand.png)

Purpose, goals, difficulties, additions, etc.  


# Installing Hadoop on Xubuntu
NOTES:  
* _developer_ is the username of the host machine throughout these instructions.
* Java is already installed on all machines.
* The versions mentioned here were the most recent at that time.  Be sure to get the most recent versions.
Grayed out text represents commands in the CLI.
Bold text represents text in files. 
1. Find IP address of machine  
`ifconfig`
2. Disable firewall restrictions  
`sudo ufw disable`  
Other helpful commands  
`sudo ufw status`  
`sudo ufw enable`  
3. Add this IP address to hosts file  
`sudo vim /etc/hosts`
4. Restart SSH  
`sudo service ssh restart`  
Other helpful commands  
`sudo service ssh status`
5. Create SSH key  
`ssh-keygen -t rsa -P “”`  
Hit _Enter_ when asked "Enter file in which to save the key"  
6. Copy SSH key to master node’s authorized keys  
`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`
7. Copy master node’s SSH key to slave’s authorized keys  
`ssh-copy-id -i ~/.ssh/id_rsa.pub developer@slave`
8. Download Hadoop  
`wget https://archive.apache.org/dist/hadoop/core/hadoop-2.6.0/hadoop-2.6.0.tar.gz`
9. Extract Hadoop tar file on all nodes  
`tar -xf hadoop-2.6.0.tar.gz`
10. Move extracted hadoop directory to user's home  
`mv hadoop-2.6.0 ~/`
11. Add Hadoop paths in the bash file (.bashrc) on all nodes.  
`sudo vim ~/.bashrc`  
In file:  
**export HADOOP_HOME=$HOME/hadoop-2.6.0**  
**export HADOOP_CONF_DIR=$HOME/hadoop-2.6.0/etc/hadoop**  
**export HADOOP_MAPRED_HOME=$HOME/hadoop-2.6.0**  
**export HADOOP_COMMON_HOME=$HOME/hadoop-2.6.0**  
**export HADOOP_HDFS_HOME=$HOME/hadoop-2.6.0**  
**export YARN_HOME=$HOME/hadoop-2.6.0**  
**export PATH=$PATH:$HOME/hadoop-2.6.0/bin**  
12. Load these changes into your current shell  
`source ~/.bashrc`
13. Check for the Hadoop version to ensure Hadoop has been installed correctly.  
`hadoop version`
14. Edit the configuration files in the master node  
`cd ~/hadoop-2.6.0/etc/hadoop`  
`sudo vim master`  
Add the following to the master file  
**master**  
Save and exit the master file.  
Add the following to the slave file  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/slaves`  
**master**  
**slave**  
Master must be on the first line and slave must be on the second.
15. Edit slaves file on the slave nodes  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/slaves`  
Add the following to the first line  
**slave**  
Save and exit the slave file.
16. Edit core-site.xml file on both master and slave nodes  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/core-site.xml`  
Add the following property between the configuration tags  
**\<configuration\>  
<property\>  
<name\>fs.default.name\</name\>  
<value\>hdfs://master:9000\</value\>  
</property\>  
</configuration\>**  
Save and exit the core-site.xml file.  
17. Edit hdfs-site.xml file on the master node  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/hdfs-site.xml`  
Add the following properties between the configuration tags  
**\<configuration\>  
<property\>  
<name\>dfs.replication\</name\>  
<value\>2\</value\>  
</property\>  
<property\>  
<name\>dfs.permissions\</name\>  
<value\>false\</value\>  
</property\>  
<property\>  
<name\>dfs.namenode.name.dir\</name\>  
<value\>/home/developer/hadoop-2.6.0/namenode\</value\>  
</property\>  
<property\>  
<name\>dfs.datanode.data.dir\</name\>  
<value\>/home/developer/hadoop-2.6.0/datanode\</value\>  
</property\>  
</configuration\>**  
Save and exit the hdfs-site.xml file.  
18. Edit hdfs-site.xml file on the slave nodes  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/hdfs-site.xml`  
Add the following properties between the configuration tags  
**\<configurtion\>  
<property\>  
<name\>dfs.replication\</name\>  
<value\>2\</value\>  
</property\>  
<property\>
<name\>dfs.permissions\</name\>  
<value\>false\</value\>  
</property>  
<property\>  
<name\>dfs.datanode.data.dir\</name\>
<value\>/home/developer/hadoop-2.6.0/datanode\</value\>
</property>**  
Save and exit the hdfs-site.xml file.  
19. Copy the template file mapred-site.xml.template as mapred-site.xml  
to the same directory. This will be on both master and slave nodes.  
`cd ~/hadoop-2.6.0/etc/hadoop/`  
`cp mapred-site.xml.template mapred-site.xml`  
20. Edit this mapred-site.xml file on both master and slave nodes
`sudo vim mapred-site.xml`  
Add the following properties between the configuration tags  
**\<configuration>  
<property\>  
<name\>mapreduce.framework.name\</name\>  
<value\>yarn\</value\>  
</property\**  
Save and exit the mapred-site.xml file.  
21. Edit the yarn-site.xml file on both master and slave nodes  
`sudo vim ~/hadoop-2.6.0/etc/hadoop/yarn-site.xml`  

..