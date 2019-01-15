![Revature Logo](https://github.com/pjw6193/caliber/raw/master/images/rev-brand.png)

# Installing Hadoop on Xubuntu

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
`ssh-copy-id -i $HOME/.ssh/id_rsa.pub edureka@slave`