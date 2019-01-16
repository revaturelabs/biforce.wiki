![Revature Logo](https://github.com/pjw6193/caliber/raw/master/images/rev-brand.png)

Purpose, goals, difficulies, additions, etc.  


# Installing Hadoop on Xubuntu
NOTES:  
* _developer_ is the username of the host machine throughout these instructions.
* Java is already installed on all machines.
* The versions mentioned here were the most recent at that time.  Be sure to get the most recent versions.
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
`cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`
7. Copy master node’s SSH key to slave’s authorized keys  
`ssh-copy-id -i $HOME/.ssh/id_rsa.pub developer@slave`
8. Download Hadoop  
`wget https://archive.apache.org/dist/hadoop/core/hadoop-2.6.0/hadoop-2.6.0.tar.gz`
9. Extract Hadoop tar file on all nodes  
`tar -xf hadoop-2.7.3.tar.gz`
10. Move extracted hadoop directory to user's home
`mv hadoop-2.6.0 $HOME/`