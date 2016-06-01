Installing the configuration will depend of your cluster topology. This page only describes most simple.

Shared ``/admin``
=================

In this setup, a storage space is mounted on every nodes of the cluster and the configuration is applied directly from this storage space. By default this space is mounted on ``/admin``, using another mount point should not be difficult.

On simple systems, it is possible to use an NFS server to make ``/admin`` available on all nodes. It is also possible to bootstrap the cluster with a ``/admin`` on the *Admin Server* exported by NFS and later move it to a more resilient location (HA NFS, CephFS or GPFS).

Directory layout
----------------

The layout setup should be done on the first node with ``/admin`` available. This is generally the *Admin Server*.

* ``/admin``
  * ``restricted``
    * ``puppet-hpc`` (A git clone of the puppet-hpc repository)
       * ``puppet-config``
       * ``hieradata``
    *  ``hpc-privatedata`` (Frequently another git repository)
       * ``hieradata``
       * ``files``
    * ``hieradata``
       * ``generic`` (Symbolic link to ``/admin/restricted/puppet-hpc/hieradata``)
       * ``private`` (Symbolic link to ``/admin/restricted/hpc-privatedata/hieradata``)
    * ``privatefiles`` (Symbolic link to ``/admin/restricted/hpc-privatedata/files``)
  * ``public``
    * ``http``