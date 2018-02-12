
# Building Helm

The instructions provided below specify the steps to build Helm version 2.8.0 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04 , 17.10)

### Prerequisites
  * Go (Only for RHEL & SLES)
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go). 

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)

        sudo yum install -y git make mercurial wget       

* SLES (12, 12 SP1, 12 SP2, 12 SP3)

        sudo zypper install -y git make mercurial wget 

* Ubuntu (16.04, 17.10)
    
        sudo apt-get update
        sudo apt-get install -y git make mercurial wget golang-1.9


#### Step 2: Build and install Helm

 * Setup Environment variable and source folder to build the package

        export GOPATH=/<source_root>/
        export PATH=$GOPATH/bin:$PATH
        export PATH=/usr/lib/go-1.9/bin:$PATH    # (For Ubuntu only)

 * Install glide
 
        cd $GOPATH
        wget https://github.com/Masterminds/glide/releases/download/v0.13.0/glide-v0.13.0-linux-s390x.tar.gz
        tar -xzf glide-v0.13.0-linux-s390x.tar.gz
        export PATH=$GOPATH/linux-s390x:$PATH


 * Download Helm source code

        mkdir -p $GOPATH/src/k8s.io
        cd $GOPATH/src/k8s.io
        git clone https://github.com/kubernetes/helm.git
        cd helm
        git checkout v2.8.0


* Build Helm

        cd $GOPATH/src/k8s.io/helm
        make bootstrap build
        export PATH=$GOPATH/src/k8s.io/helm/bin:$PATH
		
_**Note:** The build target will compile helm and place it in bin/helm. Tiller is also compiled, and is placed in bin/tiller._

#### Step 3: Testing (Optional)

      
* Make changes to `$GOPATH/src/k8s.io/helm/Makefile`

```diff
@@ -82,7 +82,7 @@ docker-build-experimental: check-docker docker-binary docker-binary-rudder

 .PHONY: test
 test: build
-test: TESTFLAGS += -race -v
+test: TESTFLAGS += -v
 test: test-style
 test: test-unit
```
* Run test cases
```
cd $GOPATH/src/k8s.io/helm/
make test
```

#### Step 4: Tiller Installation

Tiller, the server portion of Helm, typically runs inside of your Kubernetes cluster. But for development, it can also be run locally, and configured to talk to a remote Kubernetes cluster.

* Running Tiller Locally

        cd $GOPATH/src/k8s.io/helm
        bin/tiller
        export HELM_HOST=localhost:44134
        helm version
		
* In-Cluster Installation

	* Prerequisites  

	  You must have Kubernetes installed. At the time of creation of these build instructions Helm was verified using  Kubernetes version 1.8.2.
	  You should also have a local configured copy of kubectl.
	  Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.8.md#v182) .


	* Make changes to `$GOPATH/src/k8s.io/helm/Makefile`
	 
	 ```diff
	 @@ -60,7 +60,7 @@ check-docker:
	 docker-binary: BINDIR = ./rootfs
	 docker-binary: GOFLAGS += -a -installsuffix cgo
	 docker-binary:
	-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 $(GO) build -o $(BINDIR)/tiller $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/tiller
	+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 $(GO) build -o $(BINDIR)/tiller $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/tiller

	 .PHONY: docker-build
	 docker-build: check-docker docker-binary
	 ```

     * Make changes to `$GOPATH/src/k8s.io/helm/rootfs/Dockerfile`
	 ```diff
	 @@ -12,7 +12,7 @@
	 # See the License for the specific language governing permissions and
	 # limitations under the License.

	-FROM alpine:3.3
	+FROM s390x/alpine:3.6

	 RUN apk update && apk add ca-certificates && rm -rf /var/cache/apk/*
	 ```
        
	 * Create Tiller docker image for s390x
	 ```bash
	 cd $GOPATH/src/k8s.io/helm
	 make docker-build
	 ```
 
	 * Configure Tiller with cluster-admin access
	 ```
	 kubectl create clusterrolebinding tiller-cluster-admin \
	 --clusterrole=cluster-admin \
	 --serviceaccount=kube-system:default
	 ```
	 * Master Isolation
	
	   By default, your cluster will not schedule pods on the master for security reasons. If you want to be able to schedule pods on the master
	``` 
	   kubectl taint nodes --all node-role.kubernetes.io/master-
	```
    
	 * Install Tiller into your Kubernetes cluster with s390x tiller docker image
	
	 ```
	 helm init --tiller-image gcr.io/kubernetes-helm/tiller:canary
	 ```

	 _**Note:** Once you have the Helm Client and Tiller successfully installed, you can move on to using Helm to manage charts._
	
#### References: 
https://github.com/kubernetes/helm 
