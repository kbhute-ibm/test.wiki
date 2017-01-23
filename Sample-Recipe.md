<!---PACKAGE:CouchDB--->
<!---DISTRO:RHEL 6.6:1.6.1--->
<!---DISTRO:RHEL 7.1:1.6.1--->
<!---DISTRO:SLES 11:1.6.1--->
<!---DISTRO:SLES 12:1.6.1--->
<!---DISTRO:Ubuntu 16.x:Distro--->

#Building CouchDB

Below versions of CouchDB are available in respective distributions at the time of this recipe creation:

* Ubuntu 16.04 has  1.6.0

The instructions provided below specify the steps to build CouchDB version 2.0.0 on IBM z Systems for for following distributions:  
  - **RHEL** (6.8, 7.1, 7.2, 7.3)
  - **SLES** (11 SP4, 12, 12 SP1, 12 SP2)
  - **Ubuntu** (16.04, 16.10)

### _**General Note:**_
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
      



####1.2) Install gcc-c++ for SLES 11-SP4	    
```
sudo zypper install -y gcc47-c++
sudo ln -s /usr/bin/gcc-4.7 /usr/bin/gcc  
sudo ln -s /usr/bin/gcc-4.7 /usr/bin/cc
sudo ln -s /usr/bin/g++-4.7 /usr/bin/g++
sudo ln -s /usr/bin/g++-4.7 /usr/bin/c++
```


####1.3) Install SpiderMonkey (Only for RHEL/SLES)

•	Obtain the [SpiderMonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Releases/1.8.5) and extract the source   
```
cd /<source_root>/
wget http://ftp.mozilla.org/pub/mozilla.org/js/js185-1.0.0.tar.gz
tar zxf js185-1.0.0.tar.gz
```

•	Edit file `/<source_root>/js-1.8.5/js/src/jsval.h`
        
```diff

@@ -307,11 +307,11 @@
            uint32         u32;
            JSWhyMagic     why;
-           jsuword       word;
        } payload;
      } s;
             double asDouble;
             void *asPtr;
+            jsuword asWord;
        } jsval_layout;
@@ -321,6 +321,7 @@
      struct {
              JSValueTag tag;
+             uint32 padding;
       union {
@@ -344,6 +345,7 @@
       } debugView;
       struct {
+             uint32 padding;
              union {
                       int32 i32;
                       uint32 u32;
@@ -352,6 +354,7 @@
              double asDouble;
              void *asPtr;
+             jsuword asWord;
      } jsval_layout;
```

•	Edit file `/<source_root>/js-1.8.5/js/src/jsvalue.h`
        
```diff

@@ -292,7 +292,6 @@

      #ifdef __cplusplus
-     JS_STATIC_ASSERT(offsetof(jsval_layout, s.payload) == 0);
      JS_STATIC_ASSERT((JSVAL_TYPE_NONFUNOBJ & 0xF) == JSVAL_TYPE_OBJECT);
@@ -730,7 +729,11 @@ class Value

      const jsuword *payloadWord() const {
-        return &data.s.payload.word;
+    #if JS_BITS_PER_WORD == 32 
+   	  return reinterpret_cast<const jsuword *>(&data.s.payload.word);
+	 #elif JS_BITS_PER_WORD == 64 
+	  return reinterpret_cast<const jsuword *>(&data.asBits);
+	 #endif
                  }
```

•	Edit file `/<source_root>/js-1.8.5/js/src/Makefile.in`
        
```diff

@@ -383,7 +381,7 @@
#############################################

-ifeq (,$(filter-out powerpc sparc,$(TARGET_CPU)))
+ifeq (,$(filter arm %86 x86_64,$(TARGET_CPU)))

VPATH +=	$(srcdir)/assembler \
```

