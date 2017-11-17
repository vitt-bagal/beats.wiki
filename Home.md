# Building Prometheus 

Below versions of Prometheus are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu 17.04 has `1.5.2`

The instructions provided below specify the steps to build [Prometheus](https://prometheus.io/) version 2.0.0 on Linux on IBM Z for the following distributions:
*	RHEL (6.9, 7.1, 7.2, 7.3, 7.4)   
*	SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3) 
*	Ubuntu (16.04, 17.04)  


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies 
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)   

        sudo yum install -y make cmake gcc wget tar git 

* SLES 11 SP4
        
        sudo zypper install -y make cmake gcc48 gcc48-c++ wget tar git  
        sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/gcc       
        
* SLES (12, 12 SP1, 12 SP2, 12 SP3)   
        
        sudo zypper install -y make cmake gcc gcc-c++ wget tar git    

* Ubuntu (16.04, 17.04)   

        sudo apt-get install -y make cmake gcc g++ wget tar git  
   
#### 1.2) Set environment variables   

        export GOPATH=/<source_root>/
        export PATH=$PATH:$GOPATH/bin:$HOME/go/bin
    

#### 1.3) Other dependencies  
* Go
   
   * RHEL (7.1, 7.2, 7.3 ,7.4)
      ```shell
        sudo yum install -y golang
      ```
   * RHEL 6.9, SLES, Ubuntu

      * Refer [go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) recipe
     
        

## Step 2: Download, build and configure

#### 2.1) Download Prometheus code and build

   ```shell
      mkdir -p $GOPATH/src/github.com/prometheus
      cd $GOPATH/src/github.com/prometheus
      git clone https://github.com/prometheus/prometheus.git
      cd prometheus
      git checkout v2.0.0
      make build   
   ```	
#### 2.2) Run tests (Optional)

        make test  
		
_**Note:** Some of the test cases may fail with error like `grpc:addrConn.resetTransport failed to create client transport` for rhel distro.We can resolve this error by enabling ipv6 support with following commands._
	
```shell
	sysctl -w net.ipv6.conf.all.disable_ipv6=0 && sysctl -p
```

#### 2.3) Configure and run Prometheus  
    
* Create a `prometheus.yml` config file with below content:

```shell
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    static_configs:
      - targets: ['localhost:9090']
```

* Start Prometheus:

        ./prometheus --config.file=prometheus.yml


#### 2.4) Access Prometheus on browser
 
* Open ```http://<ip_address>:9090``` in your browser to access Web UI.  


### References
* https://prometheus.io/docs/introduction/getting_started/
* https://github.com/prometheus/prometheus/tree/v2.0.0