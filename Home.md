# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of this recipe creation:

* Ubuntu 16.04 has `1.7.3`
* Ubuntu 17.04, 17.10 has `1.7.5`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 6.0.0 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12 SP1, 12 SP2, 12 SP3) 
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Elasticsearch
#### 1.1) Install Build Dependencies

* RHEL (7.1, 7.2, 7.3. 7.4)

  ```bash
  sudo yum install java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x tar wget unzip curl which git gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo ant ant-junit.noarch hostname
  ```
 
  
* SLES (12 SP1, 12 SP2, 12 SP3 )
   
  ```bash
  sudo zypper install java-1_8_0-openjdk java-1_8_0-openjdk-devel tar wget unzip curl which git tar words gcc-c++ patch libtool automake autoconf ccache java-1_8_0-openjdk-devel xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libffi48-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo ant ant-junit.noarch make net-tools
  ```


* Ubuntu (16.04, 17.04, 17.10)
 
  ```bash  
  sudo apt-get update
  sudo apt-get install tar wget unzip curl maven openjdk-8-jdk openjdk-8-jre git make automake autoconf libtool  patch libx11-dev libxt-dev pkg-config texinfo locales-all ant hostname 
  ```
 
#### 1.2) Download Gradle 3.3 and add to the path
```bash
cd /<source_root>/
wget https://services.gradle.org/distributions/gradle-3.3-bin.zip
unzip gradle-3.3-bin.zip
export PATH=$PATH:/<source_root>/gradle-3.3/bin
```

#### 1.3) Set the environment variable 
```bash
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/<path to java>/       
export PATH=$JAVA_HOME/bin:$PATH
export _JAVA_OPTIONS="-Xmx10g"                     
export ANT_HOME=/usr/share/ant/                    #  for SLES
export PATH=$ANT_HOME/bin:$PATH                    #  for SLES 
```
	
#### 1.4) Download Elasticsearch source code
```bash
cd /<source_root>/
git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v6.0.0
```
	
#### 1.5) Build the package
```bash
cd /<source_root>/elasticsearch
gradle assemble
```

#### 1.6) Build JNA
```bash
cd /<source_root>/
git clone https://github.com/java-native-access/jna.git
cd jna
git checkout 4.4.0
ant
```
	
#### 1.7) Replace the jar files
```bash
cd $HOME/.gradle/caches/modules-2/files-2.1/org.elasticsearch/jna/4.4.0-1/c9dfcec6f07ee4b1d7a6c09a7eaa9dd4fb6d2c79/ 
mv jna-4.4.0-1.jar oldjna-4.4.0-1.jar.old 
cp /<source_root>/jna/build/jna.jar jna-4.4.0-1.jar
```

## Step 2: Testing(Optional)
	
#### 2.1) Run Network test cases
```bash
cd /<source_root>/elasticsearch
gradle test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=network 
```	
	
#### 2.2) Run Local test cases
```bash
cd /<source_root>/elasticsearch
gradle test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=local 
```
_**Note:** `:modules:lang-painless:test ` test case fails when built with OpenJDK, same failure is observed on Intel x86 and can be ignored._
	
_**Note:** If some test case fails with stack overflow error, export `_JAVA_OPTIONS="-Xss1g -Xmx10g"`_

_**Note:** You may resolve some test case failures by increasing the timeout through command promt as follows:_
```bash

* gradle :core:test -Dtests.seed=EA6105E71255C23E  -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.cluster.routing.allocation.BalanceUnbalancedClusterTests -Dtests.method="testRun" -Dtests.security.manager=true -Dtests.locale=ar-BH -Dtests.timezone=America/Cordoba 

* gradle :core:test -Dtests.seed=EA6105E71255C23E -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.search.geo.GeoShapeQueryTests -Dtests.method="testContainsShapeQuery" -Dtests.security.manager=true -Dtests.locale=sq -Dtests.timezone=Europe/Sarajevo
	
```

## Step 3: Starting Elastic Search Server

```bash
cd /<source_root>/elasticsearch
sudo tar -C /usr/share/ -xf  distribution/tar/build/distributions/elasticsearch-6.0.0-SNAPSHOT.tar.gz
sudo mv /usr/share/elasticsearch-6.0.0-SNAPSHOT /usr/share/elasticsearch
sudo cp /<source_root>/jna/build/jna.jar /usr/share/elasticsearch/lib/jna-4.4.0-1.jar
sudo /usr/sbin/groupadd [username]                                # If group is not already created
sudo chown [username]:[username] -R /usr/share/elasticsearch
/usr/share/elasticsearch/bin/elasticsearch --version 
/usr/share/elasticsearch/bin/elasticsearch 
```

_**Note:**  Elastic Search needs to be run by a non-root user which has standard permission rights, hence we have changed the owner in the above step_

_**Note:**  Click [here](https://www.elastic.co/downloads/elasticsearch) to know more about starting the Elasticsearch service._

## References:
https://www.elastic.co/downloads/elasticsearch
