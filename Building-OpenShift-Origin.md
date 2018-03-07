# Building OpenShift Origin

[OpenShift Origin](https://github.com/openshift/origin) is a distribution of Kubernetes optimized for continuous application development and multi-tenant deployment. The instructions provided below specify the steps to build OpenShift Origin 3.7.1 on Linux on IBM Z for following distributions:    
*	RHEL 7.4

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building and Installing OpenShift Origin

### Step 1: Install the Dependencies

    sudo yum install git tar which wget make gcc createrepo bsdtar krb5-devel rsync go rpm-build gpgme-devel libassuan-devel
	curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
	sudo python get-pip.py
	sudo pip install blessings bugzilla python-bugzilla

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
     git checkout tags/v3.7.1 -b v3.7.1
     make clean build
```

Above steps will generate OpenShift Origin executable in the directory specified in the instructions.  You are now ready to use OpenShift Origin.

_**Note:** In order to use OpenShift Origin you must generate core OpenShift Docker images. Here we provide guidance on how to do that on RHEL 7.4. Feel free to adapt it to your environment._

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
		@@ -246,7 +246,7 @@ clean:
		official-release: build-images build-cross
		.PHONY: official-release
		
		-# Build a release of OpenShift for linux/amd64 and the images that depend on it.
		+# Build a release of OpenShift for linux/s390x and the images that depend on it.
		#
		# Example:
		#   make release
		@@ -276,7 +276,7 @@ install-travis:
		# Example:
		#   make build-rpms
		build-rpms:
		-       OS_ONLY_BUILD_PLATFORMS='linux/amd64' hack/build-rpm-release.sh
		+       OS_ONLY_BUILD_PLATFORMS='linux/s390x' hack/build-rpm-release.sh
		.PHONY: build-rpms
		
		# Build RPMs for all architectures
		```

	* `hack/build-images.sh`, add s390x support:  
	
        ```diff
		@@ -34,47 +34,38 @@ function ln_or_cp {
		}
		
		# Link or copy image binaries to the appropriate locations.
		-ln_or_cp "${OS_OUTPUT_BINPATH}/linux/amd64/hello-openshift" examples/hello-openshift/bin
		-ln_or_cp "${OS_OUTPUT_BINPATH}/linux/amd64/gitserver"       examples/gitserver/bin
		+ln_or_cp "${OS_OUTPUT_BINPATH}/linux/s390x/hello-openshift" examples/hello-openshift/bin
		+ln_or_cp "${OS_OUTPUT_BINPATH}/linux/s390x/gitserver"       examples/gitserver/bin
		
		# determine the correct tag prefix
		tag_prefix="${OS_IMAGE_PREFIX:-"openshift/origin"}"
		
		# images that depend on "${tag_prefix}-source"
		-( os::build::image "${tag_prefix}-pod"                   images/pod ) &
		-( os::build::image "${tag_prefix}-cluster-capacity"      images/cluster-capacity ) &
		-( os::build::image "${tag_prefix}-service-catalog"       images/service-catalog ) &
		-( os::build::image "${tag_prefix}-template-service-broker"  images/template-service-broker ) &
		-
		-
		-for i in `jobs -p`; do wait $i; done
		+os::build::image "${tag_prefix}-pod"                   images/pod
		+os::build::image "${tag_prefix}-cluster-capacity"      images/cluster-capacity
		+os::build::image "${tag_prefix}-service-catalog"       images/service-catalog
		+os::build::image "${tag_prefix}-template-service-broker"  images/template-service-broker
		
		# images that depend on "${tag_prefix}-base"
		-( os::build::image "${tag_prefix}"                       images/origin ) &
		-( os::build::image "${tag_prefix}-docker-registry"       images/dockerregistry ) &
		-( os::build::image "${tag_prefix}-egress-router"         images/egress/router ) &
		-( os::build::image "${tag_prefix}-egress-http-proxy"     images/egress/http-proxy ) &
		-( os::build::image "${tag_prefix}-federation"            images/federation ) &
		-
		-for i in `jobs -p`; do wait $i; done
		+os::build::image "${tag_prefix}"                       images/origin
		+os::build::image "${tag_prefix}-docker-registry"       images/dockerregistry
		+os::build::image "${tag_prefix}-egress-router"         images/egress/router
		+os::build::image "${tag_prefix}-egress-http-proxy"     images/egress/http-proxy
		+os::build::image "${tag_prefix}-federation"            images/federation
		
		# images that depend on "${tag_prefix}
		-( os::build::image "${tag_prefix}-haproxy-router"        images/router/haproxy ) &
		-( os::build::image "${tag_prefix}-keepalived-ipfailover" images/ipfailover/keepalived ) &
		-( os::build::image "${tag_prefix}-gitserver"             examples/gitserver ) &
		-( os::build::image "${tag_prefix}-deployer"              images/deployer ) &
		-( os::build::image "${tag_prefix}-recycler"              images/recycler ) &
		-( os::build::image "${tag_prefix}-docker-builder"        images/builder/docker/docker-builder ) &
		-( os::build::image "${tag_prefix}-sti-builder"           images/builder/docker/sti-builder ) &
		-( os::build::image "${tag_prefix}-f5-router"             images/router/f5 ) &
		-( os::build::image "openshift/node"                      images/node ) &
		-
		-for i in `jobs -p`; do wait $i; done
		+os::build::image "${tag_prefix}-haproxy-router"        images/router/haproxy
		+os::build::image "${tag_prefix}-keepalived-ipfailover" images/ipfailover/keepalived
		+os::build::image "${tag_prefix}-gitserver"             examples/gitserver
		+os::build::image "${tag_prefix}-deployer"              images/deployer
		+os::build::image "${tag_prefix}-recycler"              images/recycler
		+os::build::image "${tag_prefix}-docker-builder"        images/builder/docker/docker-builder
		+os::build::image "${tag_prefix}-sti-builder"           images/builder/docker/sti-builder
		+os::build::image "${tag_prefix}-f5-router"             images/router/f5
		+os::build::image "openshift/node"                      images/node
		
		# images that depend on "openshift/node"
		-( os::build::image "openshift/openvswitch"               images/openvswitch ) &
		+os::build::image "openshift/openvswitch"               images/openvswitch
		
		# extra images (not part of infrastructure)
		-( os::build::image "openshift/hello-openshift"           examples/hello-openshift ) &
		-
		-for i in `jobs -p`; do wait $i; done
		+os::build::image "openshift/hello-openshift"           examples/hello-openshift
		```

	* `hack/build-local-images.py`, add s390x support:  
	
        ```diff
		@@ -20,7 +20,7 @@ process generates. The script works by creating a temporary context
		directory for a Docker build, adding a simple Dockerfile FROM the image
		you wish to rebuild, ADDing in static files to overwrite, and building.
		
		-The script supports ADDing binaries from origin/_output/local/bin/linux/amd64/
		+The script supports ADDing binaries from origin/_output/local/bin/linux/s390x/
		and ADDing static files from the original context directories under the
		origin/images/ directories.
		
		@@ -219,7 +219,7 @@ for image in image_config:
			with open(join(context_dir, "Dockerfile"), "w+") as dockerfile:
				dockerfile.write("FROM {}\n".format(full_name(image)))
		
		-    binary_dir_args = ["_output", "local", "bin", "linux", "amd64"]
		+    binary_dir_args = ["_output", "local", "bin", "linux", "s390x"]
			config = image_config[image]
			for binary in config.get("binaries", []):
				if "vendor_dir" in config:
		```

	* `hack/build-rpm-release.sh`, add s390x support:  
	
        ```diff
		@@ -17,7 +17,7 @@ os::util::ensure::system_binary_exists tito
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
		@@ -430,14 +430,14 @@ function os::build::place_bins() {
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

  - Following Dockerfiles need to be changed to add s390x support: 

	* `images/base/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -6,7 +6,8 @@
		#
		FROM openshift/origin-source
		
		-RUN INSTALL_PKGS="bsdtar ceph-common device-mapper device-mapper-persistent-data e2fsprogs ethtool findutils git hostname iptables lsof nmap-ncat socat sysvinit-tools tar tree util-linux wget which xfsprogs" && \
		+RUN INSTALL_PKGS="bsdtar device-mapper device-mapper-persistent-data e2fsprogs ethtool findutils git hostname iptables lsof nmap-ncat socat sysvinit-tools tar tree util-linux wget which xfsprogs" && \
		+    yum remove -y findutils && \
			yum install -y ${INSTALL_PKGS} && \
			rpm -V ${INSTALL_PKGS} && \
			yum clean all && \
		```
		
	* `images/builder/docker/custom-docker-builder/Dockerfile`, add s390x support:  
	
        ```diff
		@@ -16,11 +16,15 @@
		#
		FROM openshift/origin-base
		
		-RUN INSTALL_PKGS="gettext automake make docker" && \
		+RUN INSTALL_PKGS="gettext automake make" && \
			yum install -y $INSTALL_PKGS && \
			rpm -V $INSTALL_PKGS && \
			yum clean all
		
		+# Install Docker
		+RUN  wget ftp://ftp.unicamp.br/pub/linuxpatch/s390x/redhat/rhel7.3/docker-17.05.0-ce-rhel7.3-20170523.tar.gz && \
		+    tar -xvzf docker-17.05.0-ce-rhel7.3-20170523.tar.gz && cp docker-17.05.0-ce-rhel7.3-20170523/docker* /usr/bin && rm -rf docker-17.05.0-ce-rhel7.3-20170523*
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
		@@ -14,15 +14,38 @@ COPY scripts/* /usr/local/bin/
		COPY system-container/system-container-wrapper.sh /usr/local/bin/
		COPY system-container/manifest.json system-container/config.json.template system-container/service.template system-container/tmpfiles.template /exports/
		
		-RUN INSTALL_PKGS="origin-sdn-ovs libmnl libnetfilter_conntrack conntrack-tools openvswitch \
		+RUN INSTALL_PKGS="libmnl libnetfilter_conntrack \
			libnfnetlink iptables iproute bridge-utils procps-ng ethtool socat openssl \
			binutils xz kmod-libs kmod sysvinit-tools device-mapper-libs dbus \
		-      iscsi-initiator-utils bind-utils" && \
		+      tar wget bzip2 libnfnetlink libnfnetlink-devel libmnl-devel libnetfilter_conntrack-devel libnetfilter_queue-devel gzip \
		+      iscsi-initiator-utils bind-utils wget tar make gcc openssl python perl" && \
		+    yum groupinstall "Development Tools" -y && \
			yum --enablerepo=origin-local-release install -y $INSTALL_PKGS && \
		+    wget http://netfilter.org/projects/libnetfilter_cttimeout/files/libnetfilter_cttimeout-1.0.0.tar.bz2 && \
		+    tar xvjf libnetfilter_cttimeout-1.0.0.tar.bz2 && \
		+    cd libnetfilter_cttimeout-1.0.0 && \
		+    ./configure PKG_CONFIG_PATH=/usr/local/lib/pkgconfig && make && make install && \
		+    cd .. && \
		+    wget http://netfilter.org/projects/libnetfilter_cthelper/files/libnetfilter_cthelper-1.0.0.tar.bz2 && \
		+    tar xvfj libnetfilter_cthelper-1.0.0.tar.bz2 && \
		+    cd libnetfilter_cthelper-1.0.0 && \
		+    ./configure PKG_CONFIG_PATH=/usr/local/lib/pkgconfig && make && make install && \
		+    cd .. && \
		+    wget http://www.netfilter.org/projects/conntrack-tools/files/conntrack-tools-1.4.2.tar.bz2 && \
		+    tar xvjf conntrack-tools-1.4.2.tar.bz2 && cd conntrack-tools-1.4.2 && \
		+    ./configure PKG_CONFIG_PATH=/usr/local/lib/pkgconfig && make && make install && \
		+    cd .. && rm -rf conntrack* libnetfilter* && \
		+    mkdir openvswitch && cd ./openvswitch && wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz && \
		+    tar -xvf openvswitch-2.4.0.tar.gz && cd openvswitch-2.4.0/ && ./configure && make && make install && rm -rf ../openvswitch-2.4.0* && rm -rf /openvswitch && \
		+    yum --enablerepo=origin-local-release install -y origin-sdn-ovs -y && \
			rpm -V $INSTALL_PKGS && \
			yum clean all && \
			mkdir -p /usr/lib/systemd/system/origin-node.service.d /usr/lib/systemd/system/docker.service.d
		
		+# Install Docker
		+RUN  wget ftp://ftp.unicamp.br/pub/linuxpatch/s390x/redhat/rhel7.3/docker-17.05.0-ce-rhel7.3-20170523.tar.gz && \
		+    tar -xvzf docker-17.05.0-ce-rhel7.3-20170523.tar.gz && cp docker-17.05.0-ce-rhel7.3-20170523/docker* /usr/bin && rm -rf docker-17.05.0-ce-rhel7.3-20170523*
		+
		# Copy the cni plugins to the host file system when they are present, so that they can be shared with cri-o
		RUN if test -e /opt/cni/bin; then mkdir -p /exports/hostfs/opt/cni/bin/ && cp -r /opt/cni/bin/* /exports/hostfs/opt/cni/bin/; fi
		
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
		
	* `images/source/Dockerfile`, add s390x support:  (Note that you must use your own RHEL image here)
	
        ```diff
		@@ -5,6 +5,6 @@
		#
		# The standard name for this image is openshift/origin-source
		#
		-FROM centos:7
		+FROM s390x/rhel7.4_base
		
		-COPY *.repo /etc/yum.repos.d/
		+COPY origin-local-release.repo /etc/yum.repos.d/
		```		

	* `/origin.spec`, add s390x support:  
	
        ```diff
		@@ -74,7 +74,6 @@ ExclusiveArch:  x86_64 aarch64 ppc64le s390x
		Source0:        https://%{import_path}/archive/%{commit}/%{name}-%{version}.tar.gz
		BuildRequires:  systemd
		BuildRequires:  bsdtar
		-BuildRequires:  golang >= %{golang_version}
		BuildRequires:  krb5-devel
		BuildRequires:  rsync
		Requires:       %{name}-clients = %{version}-%{release}
		@@ -120,14 +119,12 @@ Summary: %{product_name} Test Suite
		%package node
		Summary:        %{product_name} Node
		Requires:       %{name} = %{version}-%{release}
		-Requires:       docker >= %{docker_version}
		Requires:       tuned-profiles-%{name}-node = %{version}-%{release}
		Requires:       util-linux
		Requires:       socat
		Requires:       nfs-utils
		Requires:       ethtool
		Requires:       device-mapper-persistent-data >= 0.6.2
		-Requires:       conntrack-tools
		Requires(post):   systemd
		Requires(preun):  systemd
		Requires(postun): systemd
		@@ -177,7 +174,6 @@ Summary:        %{product_name} Pod
		
		%package sdn-ovs
		Summary:          %{product_name} SDN Plugin for Open vSwitch
		-Requires:         openvswitch >= %{openvswitch_version}
		Requires:         %{name}-node = %{version}-%{release}
		Requires:         bridge-utils
		Requires:         bind-utils
		```		
		
	* `/test/end-to-end/core.sh`, add s390x support:  (Please note that lot of test cases pull in x86 images while executing tests. These test cases are not applicable on zLinux unless appropriate images are built. Selection of those test cases are commented below but you may need to modify more accordingly)
	
        ```diff
		@@ -395,36 +395,36 @@ os::cmd::expect_success 'oc whoami'
		#os::cmd::expect_success_and_text "cat '${LOG_DIR}/kubectl-with-token.log'" 'Using in-cluster configuration'
		#os::cmd::expect_success_and_text "cat '${LOG_DIR}/kubectl-with-token.log'" 'kubectl-with-token'
		
		-os::log::info "Testing deployment logs and failing pre and mid hooks ..."
		+#os::log::info "Testing deployment logs and failing pre and mid hooks ..."
		# test hook selectors
		-os::cmd::expect_success "oc create -f ${OS_ROOT}/test/testdata/complete-dc-hooks.yaml"
		-os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-pre  -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		-os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-mid  -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		-os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-post -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		+#os::cmd::expect_success "oc create -f ${OS_ROOT}/test/testdata/complete-dc-hooks.yaml"
		+#os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-pre  -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		+#os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-mid  -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		+#os::cmd::try_until_text 'oc get pods -l openshift.io/deployer-pod.type=hook-post -o jsonpath={.items[*].status.phase}' '^Succeeded$'
		# test the pre hook on a rolling deployment
		-os::cmd::expect_success 'oc create -f test/testdata/failing-dc.yaml'
		-os::cmd::try_until_success 'oc get rc/failing-dc-1'
		-os::cmd::expect_failure 'oc rollout status dc/failing-dc'
		-os::cmd::expect_success_and_text 'oc logs dc/failing-dc' 'test pre hook executed'
		-os::cmd::expect_success_and_text 'oc get po failing-dc-1-deploy -o jsonpath={.spec.activeDeadlineSeconds}' '3600'
		-os::cmd::try_until_text 'oc rollout latest failing-dc --again -o revision' '2'
		-os::cmd::expect_success_and_text 'oc logs --version=1 dc/failing-dc' 'test pre hook executed'
		-os::cmd::expect_success_and_text 'oc logs --previous dc/failing-dc'  'test pre hook executed'
		+#os::cmd::expect_success 'oc create -f test/testdata/failing-dc.yaml'
		+#os::cmd::try_until_success 'oc get rc/failing-dc-1'
		+#os::cmd::expect_failure 'oc rollout status dc/failing-dc'
		+#os::cmd::expect_success_and_text 'oc logs dc/failing-dc' 'test pre hook executed'
		+#os::cmd::expect_success_and_text 'oc get po failing-dc-1-deploy -o jsonpath={.spec.activeDeadlineSeconds}' '3600'
		+#os::cmd::try_until_text 'oc rollout latest failing-dc --again -o revision' '2'
		+#os::cmd::expect_success_and_text 'oc logs --version=1 dc/failing-dc' 'test pre hook executed'
		+#os::cmd::expect_success_and_text 'oc logs --previous dc/failing-dc'  'test pre hook executed'
		# Make sure --since-time adds the right query param, and actually returns logs
		-os::cmd::expect_success_and_text 'oc logs --previous --since-time=2000-01-01T12:34:56Z --loglevel=6 dc/failing-dc 2>&1' 'sinceTime=2000\-01\-01T12%3A34%3A56Z'
		-os::cmd::expect_success_and_text 'oc logs --previous --since-time=2000-01-01T12:34:56Z --loglevel=6 dc/failing-dc 2>&1' 'test pre hook executed'
		-os::cmd::expect_success 'oc delete dc/failing-dc'
		+#os::cmd::expect_success_and_text 'oc logs --previous --since-time=2000-01-01T12:34:56Z --loglevel=6 dc/failing-dc 2>&1' 'sinceTime=2000\-01\-01T12%3A34%3A56Z'
		+#os::cmd::expect_success_and_text 'oc logs --previous --since-time=2000-01-01T12:34:56Z --loglevel=6 dc/failing-dc 2>&1' 'test pre hook executed'
		+#os::cmd::expect_success 'oc delete dc/failing-dc'
		# test the mid hook on a recreate deployment and the health check
		-os::cmd::expect_success 'oc create -f test/testdata/failing-dc-mid.yaml'
		-os::cmd::try_until_success 'oc get rc/failing-dc-mid-1'
		-os::cmd::expect_success 'oc logs -f dc/failing-dc-mid'
		-os::cmd::expect_failure 'oc rollout status dc/failing-dc-mid'
		-os::cmd::expect_success_and_text 'oc logs dc/failing-dc-mid' 'test mid hook executed'
		+#os::cmd::expect_success 'oc create -f test/testdata/failing-dc-mid.yaml'
		+#os::cmd::try_until_success 'oc get rc/failing-dc-mid-1'
		+#os::cmd::expect_success 'oc logs -f dc/failing-dc-mid'
		+#os::cmd::expect_failure 'oc rollout status dc/failing-dc-mid'
		+#os::cmd::expect_success_and_text 'oc logs dc/failing-dc-mid' 'test mid hook executed'
		# The following command is the equivalent of 'oc deploy --latest' on old clients
		# Ensures we won't break those while removing the dc status update from oc
		-os::cmd::expect_success "oc patch dc/failing-dc-mid -p '{\"status\":{\"latestVersion\":2}}'"
		-os::cmd::expect_success_and_text 'oc logs --version=1 dc/failing-dc-mid' 'test mid hook executed'
		-os::cmd::expect_success_and_text 'oc logs --previous dc/failing-dc-mid'  'test mid hook executed'
		+#os::cmd::expect_success "oc patch dc/failing-dc-mid -p '{\"status\":{\"latestVersion\":2}}'"
		+#os::cmd::expect_success_and_text 'oc logs --version=1 dc/failing-dc-mid' 'test mid hook executed'
		+#os::cmd::expect_success_and_text 'oc logs --previous dc/failing-dc-mid'  'test mid hook executed'
		
		os::log::info "Run pod diagnostics"
		# Requires a node to run the origin-deployer pod; expects registry deployed, deployer image pulled
		@@ -433,71 +433,71 @@ os::log::info "Run pod diagnostics"
		#os::cmd::expect_success_and_text 'oc adm diagnostics DiagnosticPod --images='"'""${USE_IMAGES}""'" 'Running diagnostic: PodCheckDns'
		os::cmd::expect_success_and_not_text "oc adm diagnostics DiagnosticPod --images='${USE_IMAGES}'" ERROR
		
		-os::log::info "Applying STI application config"
		-os::cmd::expect_success "oc create -f ${STI_CONFIG_FILE}"
		+#os::log::info "Applying STI application config"
		+#os::cmd::expect_success "oc create -f ${STI_CONFIG_FILE}"
		
		# Wait for build which should have triggered automatically
		-os::cmd::try_until_text "oc get builds --namespace test -o jsonpath='{.items[0].status.phase}'" "Running" "$(( 10*TIME_MIN ))"
		-BUILD_ID="$( oc get builds --namespace test -o jsonpath='{.items[0].metadata.name}' )"
		+#os::cmd::try_until_text "oc get builds --namespace test -o jsonpath='{.items[0].status.phase}'" "Running" "$(( 10*TIME_MIN ))"
		+#BUILD_ID="$( oc get builds --namespace test -o jsonpath='{.items[0].metadata.name}' )"
		# Ensure that the build pod doesn't allow exec
		-os::cmd::expect_failure_and_text "oc rsh ${BUILD_ID}-build" 'forbidden'
		-os::cmd::expect_success "oc logs build/${BUILD_ID} --namespace test -f > '${LOG_DIR}/test-build.log'"
		-os::cmd::try_until_text "oc get builds --namespace test -o jsonpath='{.items[0].status.phase}'" "Complete" "$(( 1*TIME_MIN ))"
		-wait_for_app "test"
		+#os::cmd::expect_failure_and_text "oc rsh ${BUILD_ID}-build" 'forbidden'
		+#os::cmd::expect_success "oc logs build/${BUILD_ID} --namespace test -f > '${LOG_DIR}/test-build.log'"
		+#os::cmd::try_until_text "oc get builds --namespace test -o jsonpath='{.items[0].status.phase}'" "Complete" "$(( 1*TIME_MIN ))"
		+#wait_for_app "test"
		
		# logs can't be tested without a node, so has to be in e2e
		-POD_NAME=$(oc get pods -n test --template='{{(index .items 0).metadata.name}}')
		-os::cmd::expect_success "oc logs pod/${POD_NAME} --loglevel=6"
		-os::cmd::expect_success "oc logs ${POD_NAME} --loglevel=6"
		-
		-BUILD_NAME=$(oc get builds -n test --template='{{(index .items 0).metadata.name}}')
		-os::cmd::expect_success "oc logs build/${BUILD_NAME} --loglevel=6"
		-os::cmd::expect_success "oc logs build/${BUILD_NAME} --loglevel=6"
		-os::cmd::expect_success 'oc logs bc/ruby-sample-build --loglevel=6'
		-os::cmd::expect_success 'oc logs buildconfigs/ruby-sample-build --loglevel=6'
		-os::cmd::expect_success 'oc logs buildconfig/ruby-sample-build --loglevel=6'
		-echo "logs: ok"
		+#POD_NAME=$(oc get pods -n test --template='{{(index .items 0).metadata.name}}')
		+#os::cmd::expect_success "oc logs pod/${POD_NAME} --loglevel=6"
		+#os::cmd::expect_success "oc logs ${POD_NAME} --loglevel=6"
		+
		+#BUILD_NAME=$(oc get builds -n test --template='{{(index .items 0).metadata.name}}')
		+#os::cmd::expect_success "oc logs build/${BUILD_NAME} --loglevel=6"
		+#os::cmd::expect_success "oc logs build/${BUILD_NAME} --loglevel=6"
		+#os::cmd::expect_success 'oc logs bc/ruby-sample-build --loglevel=6'
		+#os::cmd::expect_success 'oc logs buildconfigs/ruby-sample-build --loglevel=6'
		+#os::cmd::expect_success 'oc logs buildconfig/ruby-sample-build --loglevel=6'
		+#echo "logs: ok"
		
		os::log::info "Starting build from ${STI_CONFIG_FILE} with non-existing commit..."
		os::cmd::expect_failure 'oc start-build test --commit=fffffff --wait'
		
		# Remote command execution
		-os::log::info "Validating exec"
		-frontend_pod=$(oc get pod -l deploymentconfig=frontend --template='{{(index .items 0).metadata.name}}')
		+#os::log::info "Validating exec"
		+#frontend_pod=$(oc get pod -l deploymentconfig=frontend --template='{{(index .items 0).metadata.name}}')
		# when running as a restricted pod the registry will run with a pre-allocated
		# user in the neighborhood of 1000000+.  Look for a substring of the pre-allocated uid range
		-os::cmd::expect_success_and_text "oc exec ${frontend_pod} id" '1000'
		-os::cmd::expect_success_and_text "oc rsh pod/${frontend_pod} id -u" '1000'
		-os::cmd::expect_success_and_text "oc rsh -T ${frontend_pod} id -u" '1000'
		+#os::cmd::expect_success_and_text "oc exec ${frontend_pod} id" '1000'
		+#os::cmd::expect_success_and_text "oc rsh pod/${frontend_pod} id -u" '1000'
		+#os::cmd::expect_success_and_text "oc rsh -T ${frontend_pod} id -u" '1000'
		
		-os::log::info "Check we can get access to statefulset container via rsh"
		-os::cmd::expect_success_and_text "oc create -f test/testdata/statefulset.yaml" 'statefulset "testapp" created'
		-os::cmd::try_until_text "oc get pod testapp-0 -o jsonpath='{.status.phase}'" "Running" "$(( 2*TIME_MIN ))"
		-os::cmd::expect_success_and_text "oc rsh sts/testapp echo 1" "1"
		-os::cmd::expect_success_and_text "oc delete sts/testapp" 'statefulset "testapp" deleted'
		+#os::log::info "Check we can get access to statefulset container via rsh"
		+#os::cmd::expect_success_and_text "oc create -f test/testdata/statefulset.yaml" 'statefulset "testapp" created'
		+#os::cmd::try_until_text "oc get pod testapp-0 -o jsonpath='{.status.phase}'" "Running" "$(( 2*TIME_MIN ))"
		+#os::cmd::expect_success_and_text "oc rsh sts/testapp echo 1" "1"
		+#os::cmd::expect_success_and_text "oc delete sts/testapp" 'statefulset "testapp" deleted'
		
		# test that rsh inherits the TERM variable by default
		# this must be done as an echo and not an argument to rsh because rsh only sets the TERM if
		# no arguments are supplied.
		-os::cmd::expect_success_and_text "echo 'echo \$TERM' | TERM=test_terminal oc rsh ${frontend_pod}" test_terminal
		+#os::cmd::expect_success_and_text "echo 'echo \$TERM' | TERM=test_terminal oc rsh ${frontend_pod}" test_terminal
		# and does not inherit it when the user provides a command.
		-os::cmd::expect_success_and_not_text "TERM=test_terminal oc rsh ${frontend_pod} echo '\$TERM'" test_terminal
		+#os::cmd::expect_success_and_not_text "TERM=test_terminal oc rsh ${frontend_pod} echo '\$TERM'" test_terminal
		
		# Wait for the rollout to finish
		-os::cmd::expect_success "oc rollout status dc/frontend --revision=1"
		+#os::cmd::expect_success "oc rollout status dc/frontend --revision=1"
		# Test retrieving application logs from dc
		-os::cmd::expect_success_and_text "oc logs dc/frontend" 'Connecting to production database'
		-os::cmd::expect_success_and_text "oc deploy frontend" 'deployed'
		+#os::cmd::expect_success_and_text "oc logs dc/frontend" 'Connecting to production database'
		+#os::cmd::expect_success_and_text "oc deploy frontend" 'deployed'
		
		# Port forwarding
		-os::log::info "Validating port-forward"
		-os::cmd::expect_success "oc port-forward -p ${frontend_pod} 10080:8080  &> '${LOG_DIR}/port-forward.log' &"
		-os::cmd::try_until_success "curl --max-time 2 --fail --silent 'http://localhost:10080'" "$((10*TIME_SEC))"
		+#os::log::info "Validating port-forward"
		+#os::cmd::expect_success "oc port-forward -p ${frontend_pod} 10080:8080  &> '${LOG_DIR}/port-forward.log' &"
		+#os::cmd::try_until_success "curl --max-time 2 --fail --silent 'http://localhost:10080'" "$((10*TIME_SEC))"
		
		# Rsync
		-os::log::info "Validating rsync"
		-os::cmd::expect_success "oc rsync examples/sample-app ${frontend_pod}:/tmp"
		-os::cmd::expect_success_and_text "oc rsh ${frontend_pod} ls /tmp/sample-app" 'application-template-stibuild'
		+#os::log::info "Validating rsync"
		+#os::cmd::expect_success "oc rsync examples/sample-app ${frontend_pod}:/tmp"
		+#os::cmd::expect_success_and_text "oc rsh ${frontend_pod} ls /tmp/sample-app" 'application-template-stibuild'
		
		#os::log::info "Applying Docker application config"
		#oc create -n docker -f "${DOCKER_CONFIG_FILE}"
		@@ -540,20 +540,20 @@ os::log::info "Validating routed app response..."
		# 172.17.42.1 is no longer the default ip of the docker bridge as of
		# docker 1.9.  Since the router is using hostNetwork=true, the router
		# will be reachable via the ip of its pod.
		-router_ip=$(oc get pod "${router_pod}" --template='{{.status.podIP}}')
		-CONTAINER_ACCESSIBLE_API_HOST="${CONTAINER_ACCESSIBLE_API_HOST:-${router_ip}}"
		-os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://www.example.com" "Hello from OpenShift" "$((10*TIME_SEC))"
		+#router_ip=$(oc get pod "${router_pod}" --template='{{.status.podIP}}')
		+#CONTAINER_ACCESSIBLE_API_HOST="${CONTAINER_ACCESSIBLE_API_HOST:-${router_ip}}"
		+#os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://www.example.com" "Hello from OpenShift" "$((10*TIME_SEC))"
		# Validate that oc create route edge will create an edge terminated route.
		-os::cmd::expect_success 'oc delete route/route-edge -n test'
		-os::cmd::expect_success "oc create route edge --service=frontend --cert=${MASTER_CONFIG_DIR}/ca.crt \
		-                                              --key=${MASTER_CONFIG_DIR}/ca.key                     \
		-                                              --ca-cert=${MASTER_CONFIG_DIR}/ca.crt                 \
		-                                              --hostname=www.example.com -n test"
		-os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://www.example.com" "Hello from OpenShift" "$((10*TIME_SEC))"
		+#os::cmd::expect_success 'oc delete route/route-edge -n test'
		+#os::cmd::expect_success "oc create route edge --service=frontend --cert=${MASTER_CONFIG_DIR}/ca.crt \
		+#                                              --key=${MASTER_CONFIG_DIR}/ca.key                     \
		+#                                              --ca-cert=${MASTER_CONFIG_DIR}/ca.crt                 \
		+#                                              --hostname=www.example.com -n test"
		+#os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://www.example.com" "Hello from OpenShift" "$((10*TIME_SEC))"
		# Ensure mixedcase requests work properly for edge/reencrypt routes (SNI-enabled)
		-os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://wWw.ExAmPlE.cOm" "Hello from OpenShift" "$((10*TIME_SEC))"
		+#os::cmd::try_until_text "curl -s -k --resolve 'www.example.com:443:${CONTAINER_ACCESSIBLE_API_HOST}' https://wWw.ExAmPlE.cOm" "Hello from OpenShift" "$((10*TIME_SEC))"
		# Ensure mixedcase requests work properly for edge/reencrypt routes (SNI-disabled)
		-os::cmd::try_until_text "curl -s -k -H 'Host: wWw.ExAmPlE.cOm' https://${CONTAINER_ACCESSIBLE_API_HOST}" "Hello from OpenShift" "$((10*TIME_SEC))"
		+#os::cmd::try_until_text "curl -s -k -H 'Host: wWw.ExAmPlE.cOm' https://${CONTAINER_ACCESSIBLE_API_HOST}" "Hello from OpenShift" "$((10*TIME_SEC))"
		# TODO: Ensure mixedcase requests work properly for passthrough routes
		
		# Pod node selection
		@@ -597,28 +597,28 @@ os::cmd::expect_success 'oc adm policy add-cluster-role-to-user system:image-pru
		os::cmd::try_until_text 'oc adm policy who-can list images' 'system:serviceaccount:cache:builder'
		
		# run image pruning
		-os::cmd::expect_success_and_not_text "oc adm prune images --token='$(oc sa get-token builder -n cache)' --keep-younger-than=0 --keep-tag-revisions=1 --confirm" 'error'
		+#os::cmd::expect_success_and_not_text "oc adm prune images --token='$(oc sa get-token builder -n cache)' --keep-younger-than=0 --keep-tag-revisions=1 --confirm" 'error'
		
		# record the storage after pruning
		-os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.after.txt'"
		+#os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.after.txt'"
		
		# make sure there were changes to the registry's storage
		-os::cmd::expect_code "diff ${LOG_DIR}/prune-images.before.txt ${LOG_DIR}/prune-images.after.txt" 1
		+#os::cmd::expect_code "diff ${LOG_DIR}/prune-images.before.txt ${LOG_DIR}/prune-images.after.txt" 1
		
		# prune a mirror, external image that is no longer referenced
		-os::cmd::expect_success "oc import-image nginx --confirm -n cache"
		-nginxblob="$(oc get istag -o go-template='{{range .image.dockerImageLayers}}{{if gt .size 4096.}}{{.name}},{{end}}{{end}}' "nginx:latest" -n cache | cut -d , -f 1)"
		+#os::cmd::expect_success "oc import-image nginx --confirm -n cache"
		+#nginxblob="$(oc get istag -o go-template='{{range .image.dockerImageLayers}}{{if gt .size 4096.}}{{.name}},{{end}}{{end}}' "nginx:latest" -n cache | cut -d , -f 1)"
		# directly hit the image to trigger mirroring in case the layer already exists on disk
		-os::cmd::expect_success "curl -H 'Authorization: bearer $(oc sa get-token builder -n cache)' 'http://${DOCKER_REGISTRY}/v2/cache/nginx/blobs/${nginxblob}' 1>/dev/null"
		+#os::cmd::expect_success "curl -H 'Authorization: bearer $(oc sa get-token builder -n cache)' 'http://${DOCKER_REGISTRY}/v2/cache/nginx/blobs/${nginxblob}' 1>/dev/null"
		# verify the blob exists on disk in the registry due to mirroring under .../blobs/sha256/<2 char prefix>/<sha value>
		-os::cmd::try_until_success "oc exec --context='${CLUSTER_ADMIN_CONTEXT}' -n default -p '${registry_pod}' du /registry | tee '${LOG_DIR}/registry-images.txt' | grep '${nginxblob:7:100}' | grep blobs"
		-os::cmd::expect_success "oc delete is nginx -n cache"
		-os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.before.txt'"
		-os::cmd::expect_success_and_not_text "oc adm prune images --token='$(oc sa get-token builder -n cache)' --keep-younger-than=0 --confirm --all --registry-url='${DOCKER_REGISTRY}'" 'error'
		-os::cmd::expect_failure "oc exec --context='${CLUSTER_ADMIN_CONTEXT}' -n default -p '${registry_pod}' du /registry | tee '${LOG_DIR}/registry-images.txt' | grep '${nginxblob:7:100}' | grep blobs"
		-os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.after.txt'"
		-os::cmd::expect_code "diff '${LOG_DIR}/prune-images.before.txt' '${LOG_DIR}/prune-images.after.txt'" 1
		-os::log::info "Validated image pruning"
		+#os::cmd::try_until_success "oc exec --context='${CLUSTER_ADMIN_CONTEXT}' -n default -p '${registry_pod}' du /registry | tee '${LOG_DIR}/registry-images.txt' | grep '${nginxblob:7:100}' | grep blobs"
		+#os::cmd::expect_success "oc delete is nginx -n cache"
		+#os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.before.txt'"
		+#os::cmd::expect_success_and_not_text "oc adm prune images --token='$(oc sa get-token builder -n cache)' --keep-younger-than=0 --confirm --all --registry-url='${DOCKER_REGISTRY}'" 'error'
		+#os::cmd::expect_failure "oc exec --context='${CLUSTER_ADMIN_CONTEXT}' -n default -p '${registry_pod}' du /registry | tee '${LOG_DIR}/registry-images.txt' | grep '${nginxblob:7:100}' | grep blobs"
		+#os::cmd::expect_success "oc exec -p ${registry_pod} du /registry > '${LOG_DIR}/prune-images.after.txt'"
		+#os::cmd::expect_code "diff '${LOG_DIR}/prune-images.before.txt' '${LOG_DIR}/prune-images.after.txt'" 1
		+#os::log::info "Validated image pruning"
		
		# with registry's re-deployment we loose all the blobs stored in its storage until now
		os::log::info "Configure registry to accept manifest V2 schema 2"
		@@ -657,9 +657,9 @@ os::cmd::expect_success_and_text "curl -I -u 'schema2-user:${schema2_user_token}
		os::log::info "Manifest V2 schema 2 successfully converted to schema 1"
		
		os::log::info "Verify image size calculation"
		-busybox_calculated_size="$(oc get -o go-template='{{.dockerImageMetadata.Size}}' image "${busybox_name}" --context="${CLUSTER_ADMIN_CONTEXT}")"
		-os::cmd::expect_success_and_text "echo '${busybox_calculated_size}'" '^[1-9][0-9]*$'
		-os::log::info "Image size matches"
		+#busybox_calculated_size="$(oc get -o go-template='{{.dockerImageMetadata.Size}}' image "${busybox_name}" --context="${CLUSTER_ADMIN_CONTEXT}")"
		+#os::cmd::expect_success_and_text "echo '${busybox_calculated_size}'" '^[1-9][0-9]*$'
		+#os::log::info "Image size matches"
		
		os::test::junit::declare_suite_end
		unset VERBOSE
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

   Build and tag openshift/origin-release:golang-1.8 for s390x before running make release command based on following Dockerfile:
	```
	#
	# This is the image that controls the standard build environment for releasing OpenShift Origin.
	# It is responsible for performing a cross platform build of OpenShift.
	#
	# The standard name for this image is openshift/origin-release
	#
	FROM openshift/origin-base
	
	ENV VERSION=1.8.1 \
		GOARM=5 \
		GOPATH=/go \
		GOROOT=/usr/local/go \
		OS_VERSION_FILE=/go/src/github.com/openshift/origin/os-version-defs \
		TMPDIR=/openshifttmp
	ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin
	
	RUN yum install glibc-static.s390x  -y
	RUN mkdir $TMPDIR && \
		INSTALL_PKGS="rpm-build python-setuptools python-devel asciidoc git automake libtool wget autoconf  make gcc unzip gcc-c++ zip mercurial krb5-devel bsdtar bc rsync bind-utils file createrepo openssl gpgme-devel libassuan-devel" && \
		yum install -y $INSTALL_PKGS /tmp/origin-rpm/*.rpm && \
		rpm -V $INSTALL_PKGS && \
		yum clean all && \
		curl https://storage.googleapis.com/golang/go1.8.1.linux-s390x.tar.gz | tar -C /usr/local -xzf - && \
		cd /usr/bin && \
		ln gcc s390x-linux-gnu-gcc && \
		go get golang.org/x/tools/cmd/cover golang.org/x/tools/cmd/goimports github.com/tools/godep github.com/golang/lint/golint github.com/openshift/imagebuilder/cmd/imagebuilder && \
		touch /os-build-image && \
		git config --system user.name origin-release-container && \
		git config --system user.email none@nowhere.com
	
	#Install JQ, tito, and protobuf
	RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz && \
		tar xvfz jq-1.5.tar.gz && \
		cd jq-1.5 && \
		./configure && \
		make && \
		make install && \
		cd ../ && \
		rm -rf jq-1.5* && \
		cd /tmp && \
		git clone https://github.com/dgoodwin/tito.git && \
		cd tito && \
		./setup.py build && \
		./setup.py install && \
		curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py" && \
		python get-pip.py && \
		pip install blessings bugzilla python-bugzilla && \
		cd ../ && rm -rf tito && \
		cd /tmp && \
		git clone https://github.com/google/protobuf.git && \
		cd protobuf && git checkout v3.4.1 && \
		./autogen.sh && ./configure && \
		make && make install && export LD_LIBRARY_PATH=/usr/local/lib && \
		cd ../ && rm -rf protobuf*
	
	WORKDIR /go/src/github.com/openshift/origin
	LABEL io.k8s.display-name="OpenShift Origin Release Environment (golang-$VERSION)" \
		io.k8s.description="This is the standard release image for OpenShift Origin and contains the necessary build tools to build the platform."
	
	# Expect the working directory to be populated with the repo source
	CMD hack/build-cross.sh
	```	 
    
	Build the golang-1.8 zLinux image
	
	```docker build -t openshift/origin-release:golang-1.8 <directory where your Dockerfile resides>/```
   
   	Build the release
    ```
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
	  make test TEST_END_TO_END=direct
      ```

_**Notes:**_           
  _1. TEST_END_TO_END=direct argument is used to run test cases against local binaries_  
  _2. Ensure that you commit all changes back to your git server so that no dirty version remains that may cause error in the `make test` command._     
  _3. If in case you require to rerun `make test` command, run `make update` first to update to clean up cache._     
  _4. If in case while running `oc cluster up` command, it starts pulling `openshift/origin:v3.7.1`, tag already created `openshift/origin:latest` image with `openshift/origin:v3.7.1`._   
  _5. A failure to connect may happen during CLEANUP stage of test cases which can be ignored as it does not appear to effect the completion of tests._  
  _6. Lot of test cases pull in x86 images while executing tests. These test cases are not applicable on zLinux unless appropriate images are built. Selection of those test cases are commented above but you may need to modify them accordingly._   
  _7. When rerunning test cases you may have to delete old containers left over from a prior run followed by `docker system prune` (specifically 172.x based)._
   
## Reference
https://github.com/openshift/origin