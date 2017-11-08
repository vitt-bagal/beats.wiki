# Building MariaDB

Below versions of MariaDB are available in respective distributions at the time of creation of these build instructions:


*    RHEL   7.1,7.2,7.3,7.4           has `5.5.56`
*    SLES   12            has `10.0.25-20.6.1`
*    SLES   12 SP1,12 SP2 has `10.0.28-17.2`
*    SLES   12 SP3        has `10.0.31-29.3.1`
*    Ubuntu 16.04         has `10.0.31`
*    Ubuntu 17.04         has `10.1.25`


The instructions provided below specify the steps to build MariaDB v10.2.10 on Linux on IBM Z for the following distributions:
* RHEL (6.9,7.1,7.2,7.3,7.4)
* SLES (11 SP4,12,12 SP1,12 SP2,12 SP3) 
* Ubuntu (16.04,17.04)

_**General Notes:**_ 	 
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Section 1: Install following dependencies

*   RHEL (6.9,7.1,7.2,7.3,7.4)
    ```
    sudo yum install -y git wget cmake gcc gcc-c++ make ncurses-devel bison tar boost-devel check-devel openssl-devel perl-CPAN 'perl(Test::More)'
    ```
*   SLES 11 SP4
    ```
    sudo zypper install -y git wget tar cmake gcc gcc-c++ make ncurses-devel boost-devel check-devel openssl-devel bison scons glibc-locale gcc5 gcc5-c++ awk
    ```
    ```
    sudo /usr/sbin/update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.3 50
    sudo /usr/sbin/update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 20
    sudo /usr/sbin/update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.3 50
    sudo /usr/sbin/update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 20
    ```
*   SLES (12,12 SP1,12 SP2,12 SP3)
    ```
    sudo zypper install -y git wget tar cmake gcc gcc-c++ make ncurses-devel boost-devel check-devel openssl-devel bison scons glibc-locale
    ```

*   Ubuntu (16.04,17.04)

      _**Note:** Add following repos in `/etc/apt/sources.list` file and upgrade the system, if any of the mentioned
      package on Ubuntu is missing._ 
    ```shell
    deb http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
    deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
    deb http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
    deb http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse  
    deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
    deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse
    ```
    ```
    sudo apt-get update
    sudo apt-get install -y build-essential libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev             
    ```
### Section 2: Build CMake and OpenSSL from source **(Only for SLES 11 SP4)**

**2.1** Building MariaDB requires CMake 2.6.3 or newer. Run the following commands to build and install CMake 3.3.0
    
   ```
      cd /<source_root>/
      wget http://www.cmake.org/files/v3.3/cmake-3.3.0.tar.gz
      tar xzf cmake-3.3.0.tar.gz
      cd cmake-3.3.0
      ./bootstrap --prefix=/usr
      gmake
      sudo gmake install
   ```

**2.2** Building MariaDB requires OpenSSL 1.0.1 or newer. Run the following commands to build and install OpenSSL 1.0.2
    
   ```
      cd /<source_root>/
      git clone https://github.com/openssl/openssl.git
      cd openssl
      git checkout OpenSSL_1_0_2l
      ./config --prefix=/usr --openssldir=/usr/local/openssl shared
      make
      sudo make install
   ```

### Section 3: Build and Install MariaDB
**3.1** Get MariaDB source
   ```
      cd /<source_root>/
      wget https://github.com/MariaDB/server/archive/mariadb-10.2.10.tar.gz
      tar xzf mariadb-10.2.10.tar.gz
   ```
_**Note**: On SLES 11 SP4 use the command `tar xzf mariadb-10.2.10` to extract the tar.gz file_

**3.2** Get MariaDB Connector/C source into `libmariadb` folder 
   ```
      cd /<source_root>/
      git clone https://github.com/MariaDB/mariadb-connector-c.git
      cd mariadb-connector-c
      git checkout v3.0.2
      cp -r /<source_root>/mariadb-connector-c/* /<source_root>/server-mariadb-10.2.10/libmariadb/
   ```

**3.3** Edit the file /<source_root>/server-mariadb-10.2.10/libmariadb/include/mariadb_com.h as shown below
   ```diff
   231d230
   < #define SERVER_SESSION_STATE_CHANGED      (1UL << 14)
   232a232,234
   > #define SERVER_STATUS_ANSI_QUOTES         32768
   > #define SERVER_SESSION_STATE_CHANGED      16384
   > #define SERVER_STATUS_IN_TRANS_READONLY   8192
   ```

**3.4** Build and install
 *  RHEL (6.9,7.1,7.2,7.3,7.4) & SLES (11 SP4,12,12 SP1,12 SP2,12 SP3)
    ```
    cd /<source_root>/server-mariadb-10.2.10
    BUILD/autorun.sh 
    ./configure 
    make 
    sudo make install 
    ```

 *  Ubuntu (16.04,17.04)
    ```
    cd /<source_root>/server-mariadb-10.2.10
    BUILD/autorun.sh 
    ./configure --WITH_SAFEMALLOC=ON --with-debug
    make 
    sudo make install 
    ```
        
**3.5** Create a user and group with name mysql
   ```
      sudo useradd mysql
      sudo groupadd mysql
   ```

**3.6** Give owner permission to the mysql directory
   ```
      cd /usr/local/mysql		
      sudo chmod -R o+rwx .
   ```

**3.7** Create database and populate test data into database
   ```
      sudo scripts/mysql_install_db --user=mysql
   ```

**3.8** Copy script to start and stop MySql server
   ```
      sudo cp support-files/mysql.server /etc/init.d/mysql
   ```

**3.9** Start MySQL server
   ```
      sudo /usr/local/mysql/bin/mysqld_safe --user=mysql &
   ```
		
**3.10** Display version
   ```
      sudo bin/mysqladmin version --user=mysql
   ```
   
**3.11** Execute MariaDB test cases(Optional)
   ```
      cd /<source_root>/server-mariadb-10.2.10
      make test
   ```
_**Note:** All 83 test cases should pass successfully._

   
### Section 4: Building the Galera wsrep provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**4.1** Switch to GCC 5.0 and g++-5 (Only for **SLES 11 SP4**)
    
 Galera build will require a higher GCC and g++ version. Run the below commands to set GCC and g++ versions to 5.0.
To do so,enter the choice corresponding to `gcc-5` and `g++-5` at prompt

   ```
      sudo /usr/sbin/update-alternatives --config gcc             (Select option for gcc-5)
      sudo /usr/sbin/update-alternatives --config g++             (Select option for g++-5)
   ```

**4.2** Building Galera requires SCons. Download the SCons RPM and install it (Only for **RHEL (6.9,7.1,7.2,7.3,7.4) and SLES 11 SP4**)

   ```
      cd /<source_root>/
      wget http://downloads.sourceforge.net/project/scons/scons/2.3.4/scons-2.3.4-1.noarch.rpm
      sudo rpm -i scons-2.3.4-1.noarch.rpm
   ``` 
**4.3** Install the following dependencies required for galera (Only for **Ubuntu (16.04,17.04)**)
 *   Install makeinfo

     ```
     cd /<source_root>/
     wget http://ftp.gnu.org/gnu/texinfo/texinfo-5.0.tar.gz
     tar -xvf texinfo-5.0.tar.gz
     cd texinfo-5.0
     ./configure --prefix=/usr
     make
     sudo make install
     ``` 

 *   Install check dependency

     ```
     cd /<source_root>/
     sudo apt-get install libsubunit-dev libsubunit0 pkg-config 
     git clone https://github.com/libcheck/check
     cd check/
     git checkout 0.10.0
     autoreconf --install
     export LD_LIBRARY_PATH=/usr/lib/s390x-linux-gnu/openssl-1.0.0/engines:/usr/lib/s390x-linux-gnu/:/usr/local/lib/
     ./configure
     make
     sudo make install
     ``` 
**4.4** Install jemalloc dependency required for galera (Only for **SLES 11 SP4**)

   ```
      cd /<source_root>/
      wget -O jemalloc https://github.com/jemalloc/jemalloc/releases/download/3.6.0/jemalloc-3.6.0.tar.bz2
      tar xjf jemalloc
      cd jemalloc-3.6.0 
      ./configure && make && sudo make install && sudo /sbin/ldconfig -v
   ```

**4.5** Clone the Galera source code from the official GitHub repository, then check out 25.3.21 release:

   ```
      cd /<source_root>/
      git clone https://github.com/codership/galera.git
      cd galera
      git checkout release_25.3.21
   ```

**4.6** Issue following command to build the code:

   ```
      scons strict_build_flags=0 --config=force
   ```

**4.7** Issue following commands to install the Galera arbitration daemon (garbd) and the wsrep provider library:

   ```
      sudo cp garb/garbd /usr/local/sbin/        
      sudo cp libgalera_smm.so /usr/local/lib64/
      sudo /sbin/ldconfig -v
   ```
 _**Note:** For Ubuntu 16.04,17.04, if `/usr/local/lib64/` path does not exist then using `mkdir -p /usr/local/lib64/` command create the path and copy `libgalera_smm.so`._

The MariaDB configuration file  `/server/support-files/my-innodb-heavy-4G.cnf` needs to be updated as well. The exact configuration values will be different for each installation. Following is an example for a two-node cluster:

   ```
    [mysqld]
    binlog_format=row
    innodb_autoinc_lock_mode=2
    query_cache_size=0
    wsrep_provider=/usr/local/lib64/libgalera_smm.so
    wsrep_cluster_address='gcomm://192.168.0.101,192.168.0.102'
    wsrep_cluster_name='mariacluster'
    wsrep_node_address='192.168.0.101'
    wsrep_node_name='dbnode1'
    wsrep_sst_method=rsync
    wsrep_sst_auth=root:rootpw
   ```
    
 MariaDB is now ready for clustering. Refer to following tutorials and documentation for more information on setting up and configuring a Galera cluster:
    
* [Blog: Setting up a MySQL cluster with MariaDB Galera](http://jmoses.co/2014/03/18/setting-up-a-mysql-cluster-with-mariadb-galera.html)
* [Blog: Getting started with MariaDB Galera Cluster and Percona XtraDB Cluster](http://blog.yannickjaquier.com/mysql/getting-started-with-mariadb-galera-cluster-and-percona-xtradb-cluster.html) 
* [MariaDB documentation ](https://mariadb.com/kb/en/mariadb/getting-started-with-mariadb-galera-cluster/)
* [Galera documentation](http://galeracluster.com/documentation-webpages/dbconfiguration.html)


## References:
https://mariadb.com