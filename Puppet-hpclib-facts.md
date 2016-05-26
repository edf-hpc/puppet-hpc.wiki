This page documents custom facts defined by the hpclib module.

Context
=======

``mycontext``
-------------

String giving the current execution context, possible values are:

* ``installer``, in the OS installer system before the first boot (debian-installer or anaconda)
* ``ondisk``, the system has been installed on disk and is running
* ``diskless-preinit``, first run on a diskless system before downloading the system image
* ``diskless-postinit``, the system has been booted from a diskless image and is running

Network
=======

Define the network configuration, the data are coming from hiera (``net_topology`` and ``master_network``).

``netconfig``
-------------

Hash defining for each interface the IP address to configure.

Same on all nodes.

Example:

~~~
    netconfig: 
      eth0: 
        - "10.100.4.1/255.255.248.0"
      bond1: 
        - "192.168.42.47/255.255.255.0"
        - "192.168.42.57/255.255.255.0"
~~~

``dhcpconfig``
--------------

Hash defining for each node in the HPC cluster a pair macaddress/ipaddress.

Same on all nodes.

Example:

~~~
    dhcpconfig: 
      genadmin1: 
        macaddress: "52:54:00:c1:c4:9c"
        ipaddress: "10.100.0.1"
      gencritical1: 
        macaddress: "52:54:00:65:e5:74"
        ipaddress: "10.100.2.11"
      gencritical2: 
        macaddress: "52:54:00:48:63:38"
        ipaddress: "10.100.2.12"
~~~

``hostfile``
------------

For each node give the hostname/ip address association. 

Same on all nodes.

Example:

~~~
    hostfile: 
      genadmin1: "10.100.0.1"
      extgenadmin1: "192.168.42.41"
      gencritical1: "10.100.2.11"
      gencritical: "10.100.2.10"
      extgencritical1: "192.168.42.43"
      extgencritical: "192.168.42.53"
      gencritical2: "10.100.2.12"
      extgencritical2: "192.168.42.44"
~~~

``ifaces_target``
-----------------

``mymasternet``
---------------

Broken down master_network line for the current node.

Example:

~~~
    mymasternet: 
      - "52:54:00:07:5b:ac,52:54:00:d8:97:45,52:54:00:88:aa:38,52:54:00:8a:07:d3"
      - "bond0,bond1,eth0,eth1,eth2,eth3"
      - "genmisc1,genmisc,extgenmisc1,extgenmisc"
      - "10.100.2.21,10.100.2.20,192.168.42.45,192.168.42.55"
      - "255.255.248.0,255.255.255.0"
      - "0@0@0"
      - "0@0@0,0@1@0,1@2@1,1@3@1"
      - "0@0,1@1,2@2,3@3"

~~~

``mynet_topology``
------------------

Network topology from the perspective of the current node, gives where each network is connected on the current node (``interfaces``) and the name of the network.

Example:

~~~
    mynet_topology: 
      clusterloc: 
        interfaces: 
          - eth0
        name: CLUSTER
        firewall_zone: clstr
      wan: 
        interfaces: 
          - bond1
        name: EXT
        firewall_zone: wan

~~~

Profiles
========

The profiles corresponding to each roles are defined in hiera.

``myprofiles``
--------------

Array of active profiles on the current node.

``profiles``
------------

Hash with roles as keys and array of active profiles for this node type as value.

``my_XXXXXX_{server,relay,mirror}``
-----------------------------------

Those facts give for each profile ``profiles::XXXXXX::{server,relay,mirror}`` which role has the profile defined. This value can then be used elsewhere in the configuration to configure the clients.

Example:

~~~
    my_conman_server: misc
    my_ntp_server: critical
    my_dns_server: critical
    my_postfix_relay: misc
~~~

Roles
=====


``puppet_role``
---------------

Roles are derived from the name of the node: ``<cluster_prefix><role><numerical_id>``. The ``cluster_prefix`` is read from hiera. If nothing matches, the role is ``default``. 

``hosts_by_role``
-----------------

Hash giving a list of hostnames by role, the source is the ``hostfile`` fact (see above). All host names matching the rule of ``puppet_role`` will be included, ``default`` role is not included.

~~~
    hosts_by_role: 
      admin: 
        - genadmin1
      critical: 
        - gencritical1
        - gencritical2
      misc: 
        - genmisc1
        - genmisc2
      batch: 
        - genbatch1
        - genbatch2
      front: 
        - genfront1
      cn: 
        - gencn01
~~~
