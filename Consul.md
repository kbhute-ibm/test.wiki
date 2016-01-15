# Building Consul

Consul version 0.5.2 has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 6.6/7.1 and SLES 11/12.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

##### Step 1: Install the build dependencies
 * gccgo: To install Gccgo, please refer to the [gccgo](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe.
 * git(for RHEL) and git-core(for SLES)
 * unzip

**Dependencies Installation Notes:**

* For RHEL6.6 and RHEL7.1:
```
sudo yum install -y  git unzip
```

* For SLES11 and SLES12:
```
 sudo zypper install -y git-core unzip
```

##### Step 2: Export required go environment variables
```
 export GOPATH=/<source_root>/consul_workspace
 export CGO_LDFLAGS="-L /lib64 -l pthread"
```

##### Step 3: Create a required Consul directory structure and change the directory
```
 mkdir -p $GOPATH/src/github.com/hashicorp/
 cd $GOPATH/src/github.com/hashicorp/
```
##### Step 4: Checkout the code from repository
```
 git clone https://github.com/hashicorp/consul.git
 cd $GOPATH/src/github.com/hashicorp/consul
 git checkout v0.5.2
```
##### Step 5: Build consul
```
 make
```
##### Step 6: Create a Consul Web UI directory and change the directory
```
 mkdir $GOPATH/consul_web_ui
 cd $GOPATH/consul_web_ui
```
##### Step 7: Download Consul Web UI zipped source code and unzip it
```
 wget https://releases.hashicorp.com/consul/0.5.2/consul_0.5.2_web_ui.zip
 unzip consul_0.5.2_web_ui.zip
```
##### Step 8: Change working directory back to Consul
```
 cd $GOPATH/src/github.com/hashicorp/consul
```

