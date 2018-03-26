The instructions provided below specify the steps to install Kibana 6.2.2 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Dependencies:
   - IBM SDK for Node.js 
   - Elasticsearch (6.2.2 or later). Refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) for Elasticsearch
   - Java 


## Building Kibana

#### 1. Use the following commands to obtain dependencies

* RHEL 6.9

  * With IBM SDK
    ```shell
    sudo yum install wget tar java-1.8.0-ibm-devel  make flex zip unzip git vim gcc gcc-c++ libstdc++-* binutils-devel bzip2 which automake autoconf libtool zlib  pkgconfig zlib-devel curl bison glibc* python-setuptools python-setuptools-devel python-devel swig numpy libcurl-devel scipy make awk
    ```
  
  * With AdoptOpenJDK 9
  
    ```shell
    sudo yum install wget tar make flex zip unzip git vim gcc gcc-c++ libstdc++-* binutils-devel bzip2 which automake autoconf libtool zlib  pkgconfig zlib-devel curl bison glibc* python-setuptools python-setuptools-devel python-devel swig numpy libcurl-devel scipy make
    ```
  
    Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)
    

* RHEL (7.3, 7.4)

  * With IBM SDK
    ```shell
    sudo yum install wget tar java-1.8.0-ibm-devel java-1.8.0-ibm
    ```
	
  * With OpenJDK
    ```shell
    sudo yum install wget tar java-1.8.0-openjdk.s390x  java-1.8.0-openjdk-devel.s390x
    ```
	
  * With AdoptOpenJDK 9
    
    ```shell
    sudo yum install -y wget tar 
    ```
    
    Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)


* SLES 11 SP4

  * With IBM SDK 
   
    ```shell
    sudo zypper install awk wget tar   
    ```
   
    Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
  
  * With AdoptOpenJDK 9
  
    ```shell
    sudo zypper install awk wget tar wget-openssl1  
    ```
    Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)


* SLES (12 SP2, 12 SP3)	
	
  * With IBM SDK 
    
    ```shell
    sudo zypper install wget tar 
    ```
	
    Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
	
  * With OpenJDK
    ```shell
    sudo zypper install wget tar java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```	
	
  * With AdoptOpenJDK 9
  
    ```shell
    sudo zypper install wget tar 
    ```
 
    Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)
  
    
* Ubuntu (16.04, 17.10, 18.04)
  * With IBM SDK
    
    ```shell
    sudo apt-get update
    sudo apt-get install original-awk wget tar 
    ```
    
    Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
	 

  * With OpenJDK	
    
    ```shell
    sudo apt-get update
    sudo apt-get install wget tar openjdk-8-jdk
    ```
    
  * With AdoptOpenJDK 9
    
    ```shell
    sudo apt-get update
    sudo apt-get install wget tar 
    ```
    Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)
  	 
    
#### 2. Build GCC 7.3.0 (RHEL 6.9 only)
```bash
cd /<source_root>/
wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
tar -xvzf gcc-7.3.0.tar.gz
cd gcc-7.3.0
./contrib/download_prerequisites
cd /<source_root>/
mkdir gccbuild
cd gccbuild/ 
../gcc-7.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib
make && sudo make install
export PATH=/opt/gcc/bin:$PATH  
cd /opt/gcc/lib64
sudo cp /opt/gcc/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6
```

#### 3. Set Environment Variables
```bash
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH 
```
#### 4. Install Node.js

Download Node.js Version `6.12.2` from [here](http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/), follow the instruction to download IBM SDK for Node.js 64-bit version and run the following command to run the installer.

```bash
chmod +x ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
./ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
```
Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`).

#### 5. Get Kibana release package and extract
```bash
cd /<source_root>/
wget https://artifacts.elastic.co/downloads/kibana/kibana-6.2.2-linux-x86_64.tar.gz
tar xvf kibana-6.2.2-linux-x86_64.tar.gz
```

#### 6. Replace Node.js in the package with the installed IBM SDK for Node.js.
```bash
cd /<source_root>/kibana-6.2.2-linux-x86_64
mv node node_old         # rename the node
ln -s <IBM_NODE_HOME>/ibm/node  node
```

This creates a new folder `node` that links to installed IBM Node.js.

#### 7. Start Kibana
Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.
```bash
cd /<source_root>/kibana-6.2.2-linux-x86_64
bin/kibana     # start Kibana
```

Open your browser and go to http://localhost:5601 to make sure Kibana works.

## References
[Kibana](https://www.elastic.co/downloads/kibana)