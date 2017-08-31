### Building Ceph

The instructions provided below specify the steps to build Ceph 10.2.7 on IBM Z for RHEL 7.3 distribution.

_**General Notes:**_  
1. _When following the steps below please use a standard permission user unless otherwise specified._

2. _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

  ```
  sudo yum install -y gcc git wget make tar which libtool Cython python-config python-devel  snappy-devel libblkid-devel libudev-devel expat-devel keyutils-libs-devel nss nss-devel fuse-devel.s390x fuse.s390x fuse-libs.s390x libaio-devel libatomic.s390x libatomic-static.s390x gcc-c++ python-setuptools zlib-devel boost boost-devel openldap-devel
sudo /usr/bin/easy_install pip
sudo pip install virtualenv  
```       

### Step 2: Build following dependencies from source
  1. **LevelDB**

   ```
      cd /<source_root>/
      git clone https://github.com/google/leveldb 
      cd leveldb
      git checkout v1.20
      make
      sudo cp out-shared/libleveldb.* /usr/lib/ #Check TODO
      sudo cp out-shared/libleveldb.* /usr/lib64/ #Check TODO
      sudo cp -r include/leveldb /usr/local/include/
   ```

  2. **gperftools** 

   ```
      cd /<source_root>/
      git clone https://github.com/gperftools/gperftools 
      cd gperftools/ 
      git checkout gperftools-2.6.1
      ./autogen.sh
      ./configure #check if prefix n ldflags to be given TODO
      make && sudo make install
   ```
 
  3. **xfsprogs**

   ```
   sudo yum install -y readline-devel readline 
   cd /<source_root>/ 
   wget https://www.kernel.org/pub/linux/utils/fs/xfs/xfsprogs/xfsprogs-4.12.0.tar.xz 
   tar -xvf xfsprogs-4.12.0.tar.xz && cd xfsprogs-4.12.0 

   make DEBUG=-DNDEBUG INSTALL_USER=root INSTALL_GROUP=root LOCAL_CONFIGURE_OPTIONS="--enable-readline"
   sudo make PKG_DOC_DIR=/usr/share/doc/xfsprogs-4.12.0 install
   sudo make PKG_DOC_DIR=/usr/share/doc/xfsprogs-4.12.0 install-dev 
   rm -rfv /usr/lib/libhandle.a && rm -rfv /lib/libhandle.{a,la,so}

   sudo ln -sfv /xfsprogs-4.12.0/libhandle/.libs/libhandle.so.1 /usr/lib/libhandle.so
   sudo ln -sfv /xfsprogs-4.12.0/libhandle/.libs/libhandle.so.1 /usr/lib64/libhandle.so #check TODO
   sudo ln -s /usr/lib64/libhandle.la /usr/lib/libhandle.la
   sudo sed -i "s@libdir='/lib@libdir='/usr/lib@" /usr/lib/libhandle.la
   sudo sed -i "s@libdir='/lib@libdir='/usr/lib@" /usr/lib64/libhandle.la #check TODO
   ```

  4. **libatomic_ops**

   ```
   cd /<source_root>/
   git clone https://github.com/ivmai/libatomic_ops
   cd libatomic_ops/ && git checkout v7.4.6 
   ./autogen.sh && ./configure #check TODO
   make && sudo make install
   ```

### Step 3: Get Ceph source code

```
git clone https://github.com/ceph/ceph
cd ceph/
git checkout v10.2.7
git submodule update --init --recursive
sudo ./install-deps.sh
```

### Step 4: Modify file `./src/rocksdb/build_tools/build_detect_platform` to remove `-march=native` flag

```diff
@@ -359,7 +359,7 @@ if test "$USE_SSE"; then
# if Intel SSE instruction set is supported, set USE_SSE=1
COMMON_FLAGS="$COMMON_FLAGS -msse -msse4.2 "
elif test -z "$PORTABLE"; then
-  COMMON_FLAGS="$COMMON_FLAGS -march=native "
+  COMMON_FLAGS="$COMMON_FLAGS "
fi
```

### Step 5: Build and install Ceph

```
./autogen.sh
./configure
make
sudo make install
```

### Step 6: Link few missing python modules

```
sudo ln -s /home/test/ceph/src/build/lib.linux-s390x-2.7/rados.so /usr/lib64/python2.7/site-packages/rados.so
sudo ln -s /usr/local/lib/librados.so.2 /usr/lib64/librados.so.2
sudo ln -s /home/test/ceph/src/build/lib.linux-s390x-2.7/rbd.so /usr/lib64/python2.7/site-packages/rbd.so #check TODO need it?
sudo ln -s /usr/local/lib/python2.7/site-packages/ceph_argparse.py /usr/lib64/python2.7/site-packages/ceph_argparse.py
sudo ln -s /usr/local/lib/python2.7/site-packages/ceph_daemon.py /usr/lib64/python2.7/site-packages/ceph_daemon.py
```

### Step 7: Verify Ceph

```
ceph --version
ceph --help
```

_**Note:** `ceph --version` command should show installed Ceph version._

### References  
http://ceph.com
http://docs.ceph.com/docs/master/