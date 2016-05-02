### Building Apache Geode

Apache Geode 1.0.0M1 has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 12/11.

### Step 1: Install the Dependencies
* RHEL7.1:

		yum install -y git which java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x
            
            
* SLES12:

		zypper install -y git java-1_7_0-ibm-devel \
            automake \
            autoconf \
            make \
            gcc-c++ \
            libtool	


### Step 2: Set Environment Variables

For RHEL7.1:

	export JAVA_HOME=/usr/lib/jvm/java
	export LANG="en_US.UTF-8"
	export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"

For SLES12:
	
	export JAVA_HOME=/usr/lib64/jvm/java
	export LANG="en_US.UTF-8"
	export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"

For Ubuntu 16.04:
	export _JAVA_OPTIONS=-Xmx2g
	export _JAVA_OPTIONS=-Xmx2g

### Step 3: Build and install Apache Geode
1. Get the source
    
		git clone https://github.com/apache/incubator-geode.git
		cd incubator-geode
		git checkout rel/v1.0.0-incubating.M1

2. Change gemfire-core/build.gradle to include snappy-java-1.1.2.jar:

    ```
      vi gemfire-core/build.gradle
    ```

    In the dependencies section, change the snappy-java entry as follows:

    ```
    dependencies {
    ....
        compile 'org.xerial.snappy:snappy-java:1.1.2'
    }
    ```
3. Build Apache Geode source without test cases

  ./gradlew build installDist -x test

4. Run test cases(Optional)
  ./gradlew test