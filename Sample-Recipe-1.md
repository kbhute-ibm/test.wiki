#Building CouchDB

Below versions of CouchDB are available in respective distributions at the time of this recipe creation:

* Ubuntu 16.04 has  1.6.0

The instructions provided below specify the steps to build CouchDB version 2.0.0 on IBM z Systems for for following distributions:  
  - **RHEL** (6.8, 7.1, 7.2, 7.3)
  - **SLES** (11 SP4, 12, 12 SP1, 12 SP2)
  - **Ubuntu** (16.04, 16.10)

### _**General Notes:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._  
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it_  


### Prerequisites

* Erlang 19.2 (RHEL & SLES)
  -- Instructions for building Erlang 19.2 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Erlang)
  
##Step 1 : Building CouchDB
####1.1) Install dependencies  
•	RHEL 6.8   
```
sudo yum install -y libicu-devel libcurl libcurl-devel git wget zip bzip2 tar nspr nspr-devel autoconf213 fontconfig fontconfig-devel pkgconfig make gtk2-devel libXt-devel libIDL libIDL-devel freetype freetype-devel gstreamer1 gstreamer1-devel dbus dbus-devel dbus-glib dbus-glib-devel libnotify libnotify-devel python perl xz libtool which gcc-c++ curl
```  

•	RHEL 7.x
```
sudo yum install -y libicu-devel libcurl libcurl-devel git wget zip bzip2 tar nspr nspr-devel autoconf213 fontconfig fontconfig-devel pkgconfig make gtk2-devel libXt-devel libIDL libIDL-devel freetype freetype-devel gstreamer1 gstreamer1-devel dbus dbus-devel dbus-glib dbus-glib-devel libnotify libnotify-devel python perl xz libtool which gcc-c++ curl
```  

•	SLES 11-sp4  
```
sudo zypper install -y libicu-devel libcurl4 libcurl-devel git wget autoconf213 zip fontconfig-devel pkg-config  yasm tar make gtk2-devel  dbus-1-devel dbus-1-glib-devel  libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel libtool pkg-config curl automake libidl-devel libnotify-devel fontconfig libasound2 python wget perl perl-base
```   

•	SLES 12/12-x
```
sudo zypper install libicu-devel libcurl4 libcurl-devel git wget mozilla-nspr mozilla-nspr-devel autoconf213 zip fontconfig fontconfig-devel pkg-config libasound2 yasm tar make gtk2-devel libXt-devel libIDL-2-0 libidl-devel libfreetype6 libgstreamer-1_0-0 dbus-1-devel dbus-1-glib-devel libnotify4 libnotify-devel python wget perl perl-base libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel libtool pkg-config gcc-c++ curl
```  

•	Ubuntu 16.04  
```
sudo apt-get update
sudo apt-get install -y libicu55 erlang erlang-dev rebar ncurses-base gcc python git wget tar make autoconf2.13 automake autoconf g++ libmozjs185-1.0 libmozjs185-dev  openssl    libicu-dev libcurl4-openssl-dev  build-essential unixodbc libncurses5-dev libncursesw5-dev fop libncurses5-dev unixodbc-dev libssl-dev pkg-config curl
```

•	Ubuntu 16.10  
```
sudo apt-get update
sudo apt-get install -y libicu57 erlang erlang-dev rebar ncurses-base gcc python git wget tar make autoconf2.13 automake autoconf g++ libmozjs185-1.0 libmozjs185-dev  openssl    libicu-dev libcurl4-openssl-dev  build-essential unixodbc libncurses5-dev libncursesw5-dev fop libncurses5-dev unixodbc-dev libssl-dev pkg-config curl
```
      
