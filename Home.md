Welcome to the Beamer wiki!

These pages are under construction. Please see our [paper](http://nets.cs.pub.ro/~costin/files/beamer.pdf) for details about Beamer's inner workings.

To get started using Beamer, you'll need:
 * One or more content servers (e.g. Apache Web Server)
 * One or more Muxes
 * A controller and a small ZooKeeper cluster (1+ machines)

First things first
==================

Before setting up a Beamer instance, you will have to decide on two parameters:
 * The Virtual IP (or VIP): the IP that clients can use to conenct to the service.
 * The number of buckets (or ring size): we suggest 100 x the maximum number of DIPs you plan to have.

These two parameters can not be changed without tearing down the instance and creating a new one.

Beamer has a small caveat: packets exiting the muxes are slightly larger due to IPIP encapsulation. This can be worked around by slightly increasing the MTU on muxes and servers (instructions below) or by setting up MSS clamping. 


Setting up the servers
======================

The servers need to be running a patched MPTCP kernel along with a kernel module that handles decapsulation and daisy chaining.

Building and installing the kernel
----------------------------------

The patched kernel can be obtained from our repo:
~~~
git clone git@github.com:Beamer-LB/mptcp.git --depth 1
~~~
Run `make menuconfig` and configure it as follows:
 * Enable "Networking support->Networking options->TCP/IP networking->MPTCP protocol (MPTCP)"
 * Enable "MPTCP: advanced path-manager control"
Compile and install the kernel:
~~~
make modules
make modules_install
make install
~~~

Building and installing the module
----------------------------------

Next, obtain the kernel module:
~~~
git clone git@github.com:Beamer-LB/beamer-mod.git
~~~
Edit the makefile and have `KDIR` point to your kernel source tree. Then:
~~~
make
make install
~~~
Finally, pick a unique id for the machine (greater than 1024) and configure the machine:
~~~
# Insert the module
modprobe beamer vip=<VIP> ring_size=<ring size> dip=<server's direct IP> id=<ID>
# Specify what service is subject to load balancing
echo <service port> > /sys/beamer/add_srv
# Set the MTU to a slightly higher value
ifconfig <interface> mtu 1600
# Configure daisy chaining
sysctl -w net.ipv4.ip_forward=1
echo 240 > /sys/beamer/daisy_timeout
# Add MPTCP load balancing support (optional)
echo beamer > /proc/sys/net/mptcp/mptcp_path_manager
~~~

Setting up the control plane
============================

Setting up ZooKeeper
--------------------

You can obtain ZooKeeper from [here](http://apache.javapipe.com/zookeeper/zookeeper-3.4.10/zookeeper-3.4.10.tar.gz). (Beamer was tested with version 3.4.10, but other ZooKeeper versions are very likely to work as well.)

You can deploy a one-node ZooKeeper cluster with the default configuration. Simply run:
~~~
bin/zkServer.sh start
~~~
See [this page](https://zookeeper.apache.org/doc/r3.4.10/zookeeperAdmin.html#sc_zkMulitServerSetup) if you would like to setup a multi-node ZooKeeper cluster.

Initial controller setup
------------------------

The controller can be obtained as follows:
~~~
git clone git@github.com:Beamer-LB/beamer-ctrl.git
~~~

Edit `nbproject/project.properties` and set the jar references. The required jars are part of the ZooKeeper distribution, e.g.:
~~~
zookeeper-3.4.10/zookeeper-3.4.10.jar
zookeeper-3.4.10/lib/netty-3.10.5.Final.jar
zookeeper-3.4.10/lib/slf4j-log4j12-1.6.1.jar
zookeeper-3.4.10/lib/log4j-1.2.16.jar
zookeeper-3.4.10/lib/slf4j-api-1.6.1.jar
zookeeper-3.4.10/lib/jline-0.9.94.jar
~~~

Build the controller:
~~~
ant
~~~

Setup the initial ZooNode hierarchy:
~~~
java -jar dist/beamer.jar bootstrap <ZooKeeper IPs> <VIP> <ring size>
~~~

Adding/removing servers
-----------------------

You can use the controller's  CLI to add or remove servers.
~~~
java -jar dist/beamer.jar bootstrap <ZooKeeper IPs> cli
~~~

Adding a server can be done as follows:
~~~
add <DIP> <ID> <weight>
commit
~~~

Removing a server can be done as follows:
~~~
remove <DIP>
commit
~~~

DIP additions and removals can be batched; the commands have no effect until `commit` is called.

Setting up a software mux
=========================

This section describes how to build and run a software Mux on top of netmap.

Building and installing netmap
------------------------------

You can use whatever kernel and netmap version you want. For convenience, we have provided a fork of netmap that builds against and works well with our patched mptcp kernel:
~~~
git clone git@github.com:Beamer-LB/netmap.git
git clone git@github.com:Beamer-LB/mptcp.git --depth 1
~~~

Make sure that the driver for the dataplane NIC is not be built into your kernel (e.g. CONFIG_IXGBE=n or CONFIG_IXGBE=m). Enable DCA for best performance, if your NIC supports it.

Next, build netmap:
~~~
cd LINUX
./configure --kernel-dir=<path to kernel source>
make
make install
~~~

Finally load the modules and configure the NIC:
~~~
modprobe netmap
modprobe <NIC driver>
ethtool -K <interface> lro off
ethtool -K <interface> gro off
ethtool -K <interface> gso off
ethtool -A <interface> rx off
ethtool -A <interface> tx off
ifconfig <interface> mtu 1600
~~~

Building the mux
----------------

The code for the mux can be obtained as follows:
~~~
git clone git@github.com:Beamer-LB/fastclick.git
cd fastclick/elements/local/
git clone git@github.com:Beamer-LB/clickityclack.git
git clone git@github.com:Beamer-LB/beamer-click.git
~~~

You will also need the multithreaded C ZooKeeper library. The package is likely to be called "libzookeeper-mt-dev(el)" on most distros.

Finally, configure FastClick and build it:
~~~
./configure --with-netmap=<path to netmap> --enable-netmap-pool --enable-multithread --disable-linuxmodule --enable-intel-cpu --enable-user-multithread --verbose --enable-select=poll CFLAGS="-O3" CXXFLAGS="-std=gnu++11 -O3"  --disable-dynamic-linking --enable-poll --enable-bound-port-transfer --enable-local --enable-zerocopy --enable-batch --enable-local
make elemlist
make
~~~

Running the Mux
---------------

Finally, you will need a Click config file to run the mux. The element that loadbalances and encapsulates incoming packets is called BeamerMux. It must be placed downstream of an element that checks and marks the packets' IP header.

A simple config with a static ARP table would look like this:

~~~
FromNetmapDevice(netmap:<interface>, BURST 256) -> MarkMACHeader -> CheckIPHeader2(14) -> mux::BeamerMux(ZK <ZooKeeper IP>:2181) -> ethFix::EtherFixer(IP 1.2.3.4, ETH <interface MAC>) -> ToNetmapDevice(netmap:<interface>);

ControlSocket("TCP", 3425);
~~~

You can run it as follows:
~~~
<path to FastClick>/userlevel/click <filename>
~~~

After starting Click, populate the ARP table:
~~~
echo "write ethFix.insert <DIP IP> <DIP MAC>" | ncat 127.0.0.1 3425
~~~
