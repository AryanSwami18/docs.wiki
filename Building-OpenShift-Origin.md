# Building OpenShift Origin

[OpenShift Origin](https://github.com/openshift/origin) is a distribution of Kubernetes optimized for continuous application development and multi-tenant deployment. The instructions provided below specify the steps to build OpenShift Origin 3.6.1 on Linux on IBM Z for following distributions:    
*	RHEL (7.3, 7.4)

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building and Installing OpenShift Origin

### Step 1: Install the Dependencies

    sudo yum install git tar which wget make gcc createrepo bsdtar krb5-devel rsync go rpm-build gpgme-devel libassuan-devel
	curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
	python get-pip.py
	pip install blessings bugzilla python-bugzilla

### Step 2: Install Docker
See instructions [here](http://www.ibm.com/developerworks/linux/linux390/docker.html)    

_**Note:** The above link provides Docker binaries for RHEL 7.3. However, you may use either of them to install Docker on RHEL 7.4 as the binaries are expected to be compatible._

### Step 3: Build OpenShift Origin by following steps 1 through 5
See instructions [here](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-locally-on-your-host) to develop locally on your host

#### In summary:
```
     export GOPATH=/<source_root>/go
     export PATH=$PATH:$GOPATH/bin
     export OS_OUTPUT_GOPATH=1
     mkdir -p $GOPATH/src/github.com/openshift
     cd $GOPATH/src/github.com/openshift
     git clone https://github.com/openshift/origin.git  
     cd origin  
     git checkout tags/v3.6.1 -b v3.6.1
     make clean build
```

Above steps will generate OpenShift Origin executable in the directory specified in the instructions.  You are now ready to use OpenShift Origin.

_**Note:** In order to use OpenShift Origin you must generate core OpenShift Docker images. Here we provide guidance on how to do that on RHEL (7.3, 7.4). Feel free to adapt it to your environment._

### Optional: Build required Docker images

1. Build base RHEL image - see [details](http://containerz.blogspot.ca/2015/03/creating-base-images.html#more)

2. Modify dockerfiles and scripts, assuming your current working directory is `$GOPATH/src/github.com/openshift/origin/`
  - The scripts need to be modified:   

    * `.tito/lib/origin/tagger/__init__.py`, add s390x support:  

        ```diff
		@@ -41,4 +41,11 @@ class OriginTagger(VersionTagger):
 
			def _get_tag_for_version(self, version):
				return "v{}".format(version)
		+
		+    def _get_new_tag(self, version_and_release):
		+        """ Returns the actual tag we'll be creating. """
		+        suffixed_version = self._get_suffixed_version(self._get_version(version_and_release))
		+        release = self._get_release(version_and_release)
		+        return self._get_tag_for_version(version_and_release)
		+
		# vim:expandtab:autoindent:tabstop=4:shiftwidth=4:filetype=python:textwidth=0:		
        ```
    
	* `Makefile`, add s390x support:  
	
        ```diff
		@@ -285,7 +285,7 @@ install-travis:
		# Example:
		#   make build-rpms
		build-rpms:
		-	OS_ONLY_BUILD_PLATFORMS='linux/amd64' hack/build-rpm-release.sh
		+	OS_ONLY_BUILD_PLATFORMS='linux/s390x' hack/build-rpm-release.sh
		.PHONY: build-rpms
		
		# Build RPMs for all architectures		
		```

	* `hack/build-images.sh`, add s390x support:  
	
        ```diff
		@@ -36,8 +36,8 @@ function ln_or_cp {
		}
		
		# Link or copy image binaries to the appropriate locations.
		-ln_or_cp "${OS_OUTPUT_BINPATH}/linux/amd64/hello-openshift" examples/hello-openshift/bin
		-ln_or_cp "${OS_OUTPUT_BINPATH}/linux/amd64/gitserver"       examples/gitserver/bin
		+ln_or_cp "${OS_OUTPUT_BINPATH}/linux/s390x/hello-openshift" examples/hello-openshift/bin
		+ln_or_cp "${OS_OUTPUT_BINPATH}/linux/s390x/gitserver"       examples/gitserver/bin
		
		# determine the correct tag prefix
		tag_prefix="${OS_IMAGE_PREFIX:-"openshift/origin"}"
		@@ -67,4 +67,4 @@ os::build::image "openshift/node"                      images/node
		os::build::image "openshift/openvswitch"               images/openvswitch
		
		# extra images (not part of infrastructure)
		-os::build::image "openshift/hello-openshift"           examples/hello-openshift
		\ No newline at end of file
		+os::build::image "openshift/hello-openshift"           examples/hello-openshift		
		```

	* `hack/build-local-images.py`, add s390x support:  
	
        ```diff
		@@ -185,7 +185,7 @@ def debug(message):
		
		
		os_root = abspath(join(dirname(__file__), ".."))
		-os_bin_path = join(os_root, "_output", "local", "bin", "linux", "amd64")
		+os_bin_path = join(os_root, "_output", "local", "bin", "linux", "s390x")
		os_image_path = join(os_root, "images")
		
		context_dir = mkdtemp()		
		```

	* `hack/build-rpm-release.sh`, add s390x support:  
	
        ```diff
		@@ -9,7 +9,7 @@ os::util::ensure::system_binary_exists tito
		os::util::ensure::system_binary_exists createrepo
		os::build::setup_env
 
		-if [[ "${OS_ONLY_BUILD_PLATFORMS:-}" == 'linux/amd64' ]]; then
		+if [[ "${OS_ONLY_BUILD_PLATFORMS:-}" == 'linux/s390x' ]]; then
			# when the user is asking for only Linux binaries, we will
			# furthermore not build cross-platform clients in tito
			make_redistributable=0		
		```
		
	* `hack/lib/build/binaries.sh`, add s390x support:  
	
        ```diff
		@@ -39,7 +39,7 @@ function os::build::host_platform_friendly() {
		elif [[ $platform == "linux/arm64" ]]; then
			echo "linux-arm64"
		elif [[ $platform == "linux/s390x" ]]; then
		-    echo "linux-s390"
		+    echo "linux-s390x"
		else
			echo "$(go env GOHOSTOS)-$(go env GOHOSTARCH)"
		fi
		@@ -434,14 +434,14 @@ function os::build::place_bins() {
				elif [[ $platform == "linux-arm64" ]]; then
				OS_RELEASE_ARCHIVE="openshift-origin-client-tools" os::build::archive::tar "${OS_BINARY_RELEASE_CLIENT_LINUX[@]}"
				OS_RELEASE_ARCHIVE="openshift-origin-server" os::build::archive::tar "${OS_BINARY_RELEASE_SERVER_LINUX[@]}"
		-        elif [[ $platform == "linux-s390" ]]; then
		+        elif [[ $platform == "linux-s390x" ]]; then
				OS_RELEASE_ARCHIVE="openshift-origin-client-tools" os::build::archive::tar "${OS_BINARY_RELEASE_CLIENT_LINUX[@]}"
				OS_RELEASE_ARCHIVE="openshift-origin-server" os::build::archive::tar "${OS_BINARY_RELEASE_SERVER_LINUX[@]}"
				else
				echo "++ ERROR: No release type defined for $platform"
				fi
			else
		-        if [[ $platform == "linux-64bit" || $platform == "linux-powerpc64" || $platform == "linux-arm64" || $platform == "linux-s390" ]]; then
		+        if [[ $platform == "linux-64bit" || $platform == "linux-powerpc64" || $platform == "linux-arm64" || $platform == "linux-s390x" ]]; then
				os::build::archive::tar "./*"
				else
				echo "++ ERROR: No release type defined for $platform"		
		```
		
	* `hack/test-go.sh`, add s390x support:  
	
        ```diff
		@@ -43,7 +43,7 @@ os::cleanup::tmpdir
		dry_run="${DRY_RUN:-}"
		test_kube="${TEST_KUBE:-}"
		test_timeout="${TIMEOUT:-120s}"
		-detect_races="${DETECT_RACES:-true}"
		+detect_races="${DETECT_RACES:-}"
		coverage_output_dir="${COVERAGE_OUTPUT_DIR:-}"
		coverage_spec="${COVERAGE_SPEC:--cover -covermode atomic}"
		gotest_flags="${GOTEST_FLAGS:-}"	
		```

	* `pkg/cmd/server/kubernetes/node/node_config.go`, add s390x support:  
	
        ```diff
		@@ -170,7 +170,7 @@ func BuildKubernetesNodeConfig(options configapi.NodeConfig, enableProxy, enable
			server.CPUCFSQuota = true // enable cpu cfs quota enforcement by default
			server.MaxPods = 250
			server.PodsPerCore = 10
		-	server.CgroupDriver = "systemd"
		+	//server.CgroupDriver = "systemd"
			server.DockerExecHandlerName = string(options.DockerConfig.ExecHandlerName)
			server.RemoteRuntimeEndpoint = options.DockerConfig.DockerShimSocket
			server.RemoteImageEndpoint = options.DockerConfig.DockerShimSocket		
		```		
		
  - The docker files need to be changed: 

	* `images/base/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -6,7 +6,8 @@
		#
		FROM openshift/origin-source
		
		-RUN INSTALL_PKGS="bsdtar ceph-common device-mapper device-mapper-persistent-data e2fsprogs epel-release ethtool findutils git hostname iptables lsof nmap-ncat socat sysvinit-tools tar tree util-linux wget which xfsprogs" && \
		+RUN INSTALL_PKGS="bsdtar device-mapper device-mapper-persistent-data e2fsprogs ethtool findutils git hostname iptables lsof nmap-ncat socat sysvinit-tools tar tree util-linux wget which xfsprogs" && \
		+    yum remove -y findutils && \
			yum install -y ${INSTALL_PKGS} && \
			rpm -V ${INSTALL_PKGS} && \
			yum clean all && \		
		```
		
	* `images/builder/docker/custom-docker-builder/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -16,11 +16,16 @@
		#
		FROM openshift/origin-base
		
		-RUN INSTALL_PKGS="gettext automake make docker" && \
		+RUN INSTALL_PKGS="gettext automake make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all
		
		+# Install docker
		+RUN mkdir /docker && cd /docker && \
		+    wget ftp://ftp.unicamp.br/pub/linuxpatch/s390x/redhat/rhel7.1/docker/docker-1.12.1-rhel7.1-20161012.tar.gz && \
		+    tar -xvzf docker-1.12.1-rhel7.1-20161012.tar.gz && cp docker-1.12.1-rhel7.1-20161012/docker /usr/bin && rm -rf docker-1.12.1-rhel7.1-20161012*
		+
		LABEL io.k8s.display-name="OpenShift Origin Custom Builder Example" \
			io.k8s.description="This is an example of a custom builder for use with OpenShift Origin."
		ENV HOME=/root		
		```
		
	* `images/ipfailover/keepalived/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -5,10 +5,17 @@
		#
		FROM openshift/origin
		
		-RUN INSTALL_PKGS="kmod keepalived iproute psmisc nmap-ncat net-tools" && \
		+RUN INSTALL_PKGS="kmod iproute psmisc nmap-ncat net-tools wget tar git gcc openssl-devel make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all
		+
		+# Build and install keepalived
		+RUN git clone https://github.com/acassen/keepalived.git && \
		+    cd keepalived && \
		+    git checkout v1.2.13 && \
		+    ./configure && make && make install && rm -rf ../keepalived*
		+
		COPY . /var/lib/ipfailover/keepalived/
		
		LABEL io.k8s.display-name="OpenShift Origin IP Failover" \		
		```
		
	* `images/node/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -14,7 +14,7 @@ COPY scripts/* /usr/local/bin/
		COPY system-container/system-container-wrapper.sh /usr/local/bin/
		COPY system-container/manifest.json system-container/config.json.template system-container/service.template system-container/tmpfiles.template /exports/
		
		-RUN INSTALL_PKGS="origin-sdn-ovs libmnl libnetfilter_conntrack conntrack-tools openvswitch \
		+RUN INSTALL_PKGS="origin-sdn-ovs libmnl libnetfilter_conntrack conntrack-tools \
			libnfnetlink iptables iproute bridge-utils procps-ng ethtool socat openssl \
			binutils xz kmod-libs kmod sysvinit-tools device-mapper-libs dbus \
			iscsi-initiator-utils bind-utils" && \
		@@ -23,6 +23,9 @@ RUN INSTALL_PKGS="origin-sdn-ovs libmnl libnetfilter_conntrack conntrack-tools o
			yum clean all && \
			mkdir -p /usr/lib/systemd/system/origin-node.service.d /usr/lib/systemd/system/docker.service.d
		
		+RUN mkdir openvswitch && cd ./openvswitch && wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz && \
		+  tar -xvf openvswitch-2.4.0.tar.gz && cd openvswitch-2.4.0/ && ./configure && make && make install && rm -rf ../openvswitch-2.4.0*
		+
		LABEL io.k8s.display-name="OpenShift Origin Node" \
			io.k8s.description="This is a component of OpenShift Origin and contains the software for individual nodes when using SDN." \
			io.openshift.tags="openshift,node"
		```
		
	* `images/openvswitch/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -6,10 +6,13 @@
		FROM openshift/node
		
		COPY scripts/* /usr/local/bin/
		-RUN INSTALL_PKGS="openvswitch" && \
		-    yum install -y ${INSTALL_PKGS} && \
		-    rpm -V ${INSTALL_PKGS} && \
		-    yum clean all
		+RUN yum install -y wget tar make gcc openssl python perl && yum clean all
		+
		+# Install openvswitch from the source
		+RUN cd /tmp && \
		+    wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz && \
		+    tar -xvf openvswitch-2.4.0.tar.gz && \
		+    cd openvswitch-2.4.0/ && ./configure && make && make install && rm -rf ../openvswitch-2.4.0* && yum clean all && chmod +x /usr/local/bin/*
		
		LABEL io.openshift.tags="openshift,openvswitch" \
			io.k8s.display-name="OpenShift Origin OpenVSwitch Daemon" \		
		```
		
	* `images/release/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -15,14 +15,29 @@ ENV VERSION=1.6 \
		ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin
		
		RUN mkdir $TMPDIR && \
		-    INSTALL_PKGS="make gcc zip mercurial krb5-devel bsdtar bc rsync bind-utils file jq openssl" && \
		+    INSTALL_PKGS="make gcc zip mercurial krb5-devel bsdtar bc rsync bind-utils file wget automake tar gzip openssl" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
		-    curl https://storage.googleapis.com/golang/go$VERSION.linux-amd64.tar.gz | tar -C /usr/local -xzf - && \
		-    go get golang.org/x/tools/cmd/cover github.com/tools/godep github.com/golang/lint/golint && \
		+    wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz && \
		+    chmod ugo+r go1.7.1.linux-s390x.tar.gz && \
		+    tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz && \
		+    cd /usr/bin && \
		+    ln gcc s390x-linux-gnu-gcc && rm -rf go1.7.1.linux-s390x.tar.gz
		+
		+    RUN go get golang.org/x/tools/cmd/cover github.com/tools/godep github.com/golang/lint/golint && \
			touch /os-build-image
		
		+#Install JQ
		+RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz && \
		+    tar xvfz jq-1.5.tar.gz && \
		+    cd jq-1.5 && \
		+    ./configure && \
		+    make && \
		+    make install && \
		+    cd ../ && \
		+    rm -rf jq-1.5*
		+
		# Allows building Origin sources mounted using volume
		COPY openshift-origin-build.sh /usr/bin/openshift-origin-build.sh
				
		```

	* `images/release/golang-1.7/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -16,18 +16,43 @@ ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin
		
		ADD *.rpm /tmp/origin-rpm/
		RUN mkdir $TMPDIR && \
		-    INSTALL_PKGS="make gcc glibc-static zip mercurial krb5-devel bsdtar bc rsync bind-utils file jq tito createrepo openssl gpgme gpgme-devel libassuan libassuan-devel" && \
		+    INSTALL_PKGS="rpm-build python-setuptools python-devel asciidoc git automake libtool wget autoconf  make gcc unzip gcc-c++ glibc-static zip mercurial krb5-devel bsdtar bc rsync bind-utils file createrepo openssl gpgme-devel libassuan-devel" && \
			yum install -y $INSTALL_PKGS /tmp/origin-rpm/*.rpm && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
		-    curl -L https://github.com/google/protobuf/releases/download/v3.0.0-beta-4/protoc-3.0.0-beta-4-linux-x86_64.zip | bsdtar -C /usr/local -xf - && \
		-    chmod uga+x /usr/local/bin/protoc && \
		-    curl https://storage.googleapis.com/golang/go$VERSION.linux-amd64.tar.gz | tar -C /usr/local -xzf - && \
		+    curl https://storage.googleapis.com/golang/go1.7.5.linux-s390x.tar.gz | tar -C /usr/local -xzf - && \
		+    cd /usr/bin && \
		+    ln gcc s390x-linux-gnu-gcc && \
			go get golang.org/x/tools/cmd/cover golang.org/x/tools/cmd/goimports github.com/tools/godep github.com/golang/lint/golint github.com/openshift/imagebuilder/cmd/imagebuilder && \
			touch /os-build-image && \
			git config --system user.name origin-release-container && \
			git config --system user.email none@nowhere.com
		
		+#Install JQ, tito, and protobuf
		+RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz && \
		+    tar xvfz jq-1.5.tar.gz && \
		+    cd jq-1.5 && \
		+    ./configure && \
		+    make && \
		+    make install && \
		+    cd ../ && \
		+    rm -rf jq-1.5* && \
		+    cd /tmp && \
		+    git clone https://github.com/dgoodwin/tito.git && \
		+    cd tito && \
		+    ./setup.py build && \
		+    ./setup.py install && \
		+    curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py" && \
		+    python get-pip.py && \
		+    pip install blessings bugzilla python-bugzilla && \
		+    cd ../ && rm -rf tito && \
		+    cd /tmp && \
		+    git clone https://github.com/google/protobuf.git && \
		+    cd protobuf && git checkout v3.4.1 && \
		+    ./autogen.sh && ./configure && \
		+    make && make install && export LD_LIBRARY_PATH=/usr/local/lib && \
		+    cd ../ && rm -rf protobuf*
		+
		WORKDIR /go/src/github.com/openshift/origin
		LABEL io.k8s.display-name="OpenShift Origin Release Environment (golang-$VERSION)" \
			io.k8s.description="This is the standard release image for OpenShift Origin and contains the necessary build tools to build the platform."		
		```

	* `images/release/golang-1.8/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -16,18 +16,43 @@ ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin
		
		ADD *.rpm /tmp/origin-rpm/
		RUN mkdir $TMPDIR && \
		-    INSTALL_PKGS="make gcc glibc-static zip mercurial krb5-devel bsdtar bc rsync bind-utils file jq tito createrepo openssl gpgme gpgme-devel libassuan libassuan-devel" && \
		+    INSTALL_PKGS="rpm-build python-setuptools python-devel asciidoc git automake libtool wget autoconf  make gcc unzip gcc-c++ glibc-static zip mercurial krb5-devel bsdtar bc rsync bind-utils file createrepo openssl gpgme-devel libassuan-devel" && \
			yum install -y $INSTALL_PKGS /tmp/origin-rpm/*.rpm && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
		-    curl -L https://github.com/google/protobuf/releases/download/v3.0.0-beta-4/protoc-3.0.0-beta-4-linux-x86_64.zip | bsdtar -C /usr/local -xf - && \
		-    chmod uga+x /usr/local/bin/protoc && \
		-    curl https://storage.googleapis.com/golang/go$VERSION.linux-amd64.tar.gz | tar -C /usr/local -xzf - && \
		+    curl https://storage.googleapis.com/golang/go1.8.1.linux-s390x.tar.gz | tar -C /usr/local -xzf - && \
		+    cd /usr/bin && \
		+    ln gcc s390x-linux-gnu-gcc && \
			go get golang.org/x/tools/cmd/cover golang.org/x/tools/cmd/goimports github.com/tools/godep github.com/golang/lint/golint github.com/openshift/imagebuilder/cmd/imagebuilder && \
			touch /os-build-image && \
			git config --system user.name origin-release-container && \
			git config --system user.email none@nowhere.com
		
		+#Install JQ, tito, and protobuf
		+RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz && \
		+    tar xvfz jq-1.5.tar.gz && \
		+    cd jq-1.5 && \
		+    ./configure && \
		+    make && \
		+    make install && \
		+    cd ../ && \
		+    rm -rf jq-1.5* && \
		+    cd /tmp && \
		+    git clone https://github.com/dgoodwin/tito.git && \
		+    cd tito && \
		+    ./setup.py build && \
		+    ./setup.py install && \
		+    curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py" && \
		+    python get-pip.py && \
		+    pip install blessings bugzilla python-bugzilla && \
		+    cd ../ && rm -rf tito && \
		+    cd /tmp && \
		+    git clone https://github.com/google/protobuf.git && \
		+    cd protobuf && git checkout v3.4.1 && \
		+    ./autogen.sh && ./configure && \
		+    make && make install && export LD_LIBRARY_PATH=/usr/local/lib && \
		+    cd ../ && rm -rf protobuf*
		+
		WORKDIR /go/src/github.com/openshift/origin
		LABEL io.k8s.display-name="OpenShift Origin Release Environment (golang-$VERSION)" \
			io.k8s.description="This is the standard release image for OpenShift Origin and contains the necessary build tools to build the platform."		
		```

	* `images/router/haproxy/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -5,10 +5,14 @@
		#
		FROM openshift/origin
		
		-RUN INSTALL_PKGS="haproxy" && \
		+RUN INSTALL_PKGS="git java-1.8.0-openjdk gcc-c++ tar openssl openssl-devel pcre pcre-devel make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
		-    yum clean all && \
		+    yum clean all
		+
		+# Build and install HAProxy
		+RUN wget http://www.haproxy.org/download/1.6/src/haproxy-1.6.9.tar.gz && tar xzvf haproxy-1.6.9.tar.gz && \
		+cd haproxy-1.6.9 && make TARGET=linux26 USE_OPENSSL=1 && make install && cp /usr/local/sbin/haproxy /usr/sbin/ && rm -rf ../haproxy-1.6.9* && \
			mkdir -p /var/lib/haproxy/router/{certs,cacerts} && \
			mkdir -p /var/lib/haproxy/{conf,run,bin,log} && \
			touch /var/lib/haproxy/conf/{{os_http_be,os_edge_http_be,os_tcp_be,os_sni_passthrough,os_reencrypt,os_route_http_expose,os_route_http_redirect,cert_config,os_wildcard_domain}.map,haproxy.config} && \		
		```		
		
		* `images/router/haproxy/conf/haproxy-config.template`, add s390x support:  
	
        ```diff
		@@ -144,9 +144,11 @@ defaults
		
		{{ if (gt .StatsPort -1) }}
		{{ if (gt .StatsPort 0) }}
		-listen stats :{{.StatsPort}}
		+listen stats
		+   bind :{{.StatsPort}}
		{{- else }}
		-listen stats :1936
		+listen stats
		+   bind :1936
		{{- end }}
		mode http
		# Health check monitoring uri.		
		```		
		
	* `images/source/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -5,7 +5,7 @@
		#
		# The standard name for this image is openshift/origin-source
		#
		-FROM centos:7
		+FROM <your s390x/rhel7.3_base image>
		
		ADD origin-local-release.repo /etc/yum.repos.d/
		-ADD centos-paas-sig-openshift-origin36.repo /etc/yum.repos.d/
		+#ADD centos-paas-sig-openshift-origin36.repo /etc/yum.repos.d/		
		```		
		
3. Build base images 
	
    ```
	go get -u github.com/openshift/imagebuilder/cmd/imagebuilder
    cd $GOPATH/src/github.com/openshift/origin/
	git commit -am "Add s390x support"
    hack/build-base-images.sh
    ```

4. Build release 

   Install Tito as per : https://github.com/dgoodwin/tito
   
   _**Note:** If you want to build your own release, you must git commit all changes back to your git server so that no dirty version remains._    
   
   
   Build `openshift/origin-release:golang-1.7` for s390x before running `make release` command.

    ```
    docker build -t openshift/origin-release:golang-1.7 images/release/golang-1.7/
    hack/env make release
    ```

5. If you intend to use Auto-scaling feature of OpenShift Origin then OpenShift [origin-metrics](https://github.com/openshift/origin-metrics) images are required to be built:
  - Git clone origin-metrics in a directory of your choosing: 
    ```
      cd /<source_root>/
      git clone https://github.com/openshift/origin-metrics.git
      cd /<source_root>/origin-metrics
      git checkout v3.6.0
    ```

  - Create [wildfly](https://hub.docker.com/r/jboss/wildfly/) images required by origin-metrics. You will also need to build dependent Docker images for wildfly. Dockerfile of hawkular-metrics uses this docker image as base image and should look like as follows:

    ```diff
    @@ -20,7 +20,7 @@
     # This dockerfile can be used to create a Hawkular-Metrics docker
     # image to be run on Openshift.

    -FROM jboss/wildfly:10.0.0.Final
    +FROM wildfly

     #TODO: remove this section once wildfly:10.1.0.CR1 is available in a docker image
     ENV WILDFLY_SHA1 e44dffaff2ed88e834dfcb592b8473083089a56d
    @@ -80,9 +80,14 @@ COPY logging.properties $JBOSS_HOME/standalone/configuration/logging.properties

     # Install Hawkular-Metrics Python client, only available on EPEL
     USER root
    -RUN yum -y install epel-release \
    -    && yum -y install python-pip \
    -    && yum clean all \
    +
    +RUN yum install -y wget && \
    +    wget https://bootstrap.pypa.io/get-pip.py && \
    +    python get-pip.py && \
    +    yum clean all \
         && pip install --no-cache-dir 'hawkular-client==0.4.4'

    # Change the permissions so that the user running the image can start up Hawkular Metrics
    ```

  - Modify Cassandra Dockerfile to include Linux on IBM Z changes. You will need to integrate Cassandra changes as per [Apache Cassandra 3.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Cassandra)

  - Modify Heapster Base dockerfile to remove `go` dependency from 'yum install ..' command and add `gcc` dependency instead. Also modify it to replace Go installation steps by the steps mentioned in [Go 1.7](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7) recipe.

  - You will need to build dependent Docker images for Heapster Base. Heapster dockerfile uses this docker image as base image.

  - Run `hack/build-images.sh` to create origin-metrics images

  
### Optional: Run all tests including unit, integration, etc.  
  
  * Run all tests  

      ```
      cd $GOPATH/src/github.com/openshift/origin/
	  make test PERMISSIVE_GO=y
      ```

_**Notes:**_           
  _1. PERMISSIVE_GO=y argument is used to bypass a check for Go 1.6._  
  _2. Ensure that you commit all changes back to your git server so that no dirty version remains that may cause error in the `make test` command._     
  _3. If in case you require to rerun `make test` command, run `make update` first to update to clean up cache._     
  _4. If in case while running `oc cluster up` command, it starts pulling `openshift/origin:v3.6.1`, tag already created `openshift/origin:latest` image with `openshift/origin:v3.6.1`._   
  _5. When running tests you may need to run `hack/update-generated-docs.sh` in case generated man pages are out of date._  
  _6. When running tests you may need to update `test/cmd/basicresources.sh` to ensure correct git tag is included._  
  _7. When running tests you may need to install [Protobuf](https://github.com/linux-on-ibm-z/docs/wiki/Building-ProtoBuf) and [JQ](https://stedolan.github.io/jq/download/) if not present._  
  _8. `hack/test-end-to-end-docker.sh` might fail if you do not have docker.service defined._  
  _9. A failure to connect may happen during CLEANUP stage of test cases which can be ignored as it does not appear to effect the completion of tests._  
   
## Reference
https://github.com/openshift/origin