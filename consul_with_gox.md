### Building Consul


The following version of Consul are available in the respective distribution at the time of creation of these build instructions:

* Ubuntu (17.10, 18.04) has `0.6.4`

The instructions provided below specify the steps to build Consul v1.0.6 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing Consul

#### 1) Install dependencies

*    RHEL (7.3, 7.4)

     ```
     sudo yum install -y gcc git make tar unzip vim wget zip curl
     ```

*    SLES (12 SP2, 12 SP3)

     ```
     sudo zypper install -y gcc git make tar unzip vim wget zip curl 
     ```
    
*    Ubuntu (16.04, 17.10, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install -y gcc git make tar unzip vim wget zip curl golang-1.10
	 export PATH=/usr/lib/go-1.10/bin:$PATH 
     ```

* Install Go (Only for RHEL and SLES) -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go). 
       
#### 2) Get the source code

```
export GOPATH=/<source_root>/                        
export PATH=$GOPATH/bin:$PATH    
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul && git checkout tags/v1.2.3
go get github.com/mitchellh/gox
```

#### 3) Build consul

```
cd $GOPATH/src/github.com/hashicorp/consul
gox -os=linux -arch=s390x -output=s390x/consul
```

#### 5) Verify build success

```
cd $GOPATH/src/github.com/hashicorp/consul
consul
```

## Step 2: Testing
#### 1) Run test cases (Optional)

```
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```
_**Note:** There are few test case failures which are intermittent and may pass on multiple run._

## Step 3: Verification 

#### 1) Run Consul Agent

* Start the Consul agent in development mode
```
cd $GOPATH/src/github.com/hashicorp/consul/
nohup consul agent -dev &
```

* Check the members of the Consul cluster
```
cd $GOPATH/src/github.com/hashicorp/consul/
consul members
```
#### 2) Defining and Querying the service through Consul 

* Define a service named "web" running on port 80. Additionally, we'll give it a tag we can use as an additional way to query the service:
```
cd $GOPATH/src/github.com/hashicorp/consul/
sudo mkdir /etc/consul.d
echo '{"service": {"name": "web", "tags": ["web_service"], "port": 80}}' \
    | sudo tee /etc/consul.d/web.json
```

* Restart the agent, providng the configuration directory

```
cd $GOPATH/src/github.com/hashicorp/consul/
nohup consul agent -dev -config-dir=/etc/consul.d &
```

* Use HTTP API to query services

```
curl http://localhost:8500/v1/catalog/service/web
```

* You will get output similar to this

```JSON
[
    {
        "ID": "c741c2f1-2126-582d-6bf1-ea7a52b50e96",
        "Node": "z-ub16-1",
        "Address": "127.0.0.1",
        "Datacenter": "dc1",
        "TaggedAddresses": {
            "lan": "127.0.0.1",
            "wan": "127.0.0.1"
        },
        "NodeMeta": {
            "consul-network-segment": ""
        },
        "ServiceKind": "",
        "ServiceID": "web",
        "ServiceName": "web",
        "ServiceTags": [
            "rails"
        ],
        "ServiceAddress": "",
        "ServiceWeights": {
            "Passing": 1,
            "Warning": 1
        },
        "ServiceMeta": {},
        "ServicePort": 80,
        "ServiceEnableTagOverride": false,
        "ServiceProxyDestination": "",
        "ServiceConnect": {
            "Native": false,
            "Proxy": null
        },
        "CreateIndex": 10,
        "ModifyIndex": 10
    }
]
```

**_Note:_** To start a consul cluster please refer to this [link](https://www.consul.io/intro/getting-started/join.html)
### References:

  [How to write go code](https://golang.org/doc/code.html)  
  [Building Go for z System](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)  
  [Consul Source Code](https://github.com/hashicorp/consul)  
  [gox](https://github.com/mitchellh/gox)  
  [Consul Website](https://www.consul.io/)
