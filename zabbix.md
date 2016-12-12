## Building Zabbix agent


Below versions of Zabbix agent are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `2.4.7`

The instructions provided below specify the steps to build Zabbix agent version 3.2.1 on the IBM z Systems for Ubuntu 16.04:

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


##Step 1: Building and Installing Zabbix agent
 
####1.1) Install dependencies  

* Ubuntu 16.04  
```shell
	 sudo apt-get -y update
	 sudo apt-get -y install wget make gcc
```  

####1.2) Download and install Zabbix agent  

```shell
	 cd /<source_root>/
	 wget http://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/3.2.1/zabbix-3.2.1.tar.gz/download
	 tar -xvf download
	 cd /<source_root>/zabbix-3.2.1
	 ./configure --enable-agent
	 make
	 sudo make install
```

####1.3) Create a 'zabbix' user which required to start Zabbix agent daemon
	 ```
	 sudo groupadd zabbix
	 sudo useradd -g zabbix zabbix
	 ```

####1.4) Specify the Zabbix server IP address and Hostname in the `/usr/local/etc/zabbix_agentd.conf` file
     ( You should be root to do the below changes.)
     ```
     Server=[zabbix server ip]
     Hostname=[Hostname of client system]
     ```  

##Step 2: Other
	
* Ubuntu 16.04

    ####2.1) Start Zabbix agent
	 ```
	 zabbix_agentd            
	 ```	
	####2.2) Verify the installed Zabbix agent version with the following command:
	 ```
	 zabbix_get -s <host_ip> -k "agent.version"
	 ```
    