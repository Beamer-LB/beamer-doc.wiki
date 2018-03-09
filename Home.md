Welcome to the Beamer wiki!

These pages are under construction. Please see our [paper](http://nets.cs.pub.ro/~costin/files/beamer.pdf) for details about Beamer's inner workings.

To get started using Beamer, you'll need:
 * One or more content servers (e.g. Apache Web Server)
 * One or more Muxes
 * A controller and a small ZooKeeper cluster (1 machine will also work, but won't offer fault tolerance)

First things first
==================

Before setting up a Beamer instance, you will have to decide on two parameters:
 * The Virtual IP (or VIP): the IP that clients can use to conenct to the service.
 * The number of buckets (or ring size): we suggest 100 x the maximum number of DIPs you plan to have.

These two parameters can not be changed without tearing down the instance and creating a new one.


Setting up the servers
======================

The servers need to be running a patched MPTCP kernel along with a kernel module that handles decapsulation and daisy chaining.

The patched kernel can be obtained from our repo:
~~~
git clone git@github.com:Beamer-LB/mptcp.git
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

The kernel module can be 