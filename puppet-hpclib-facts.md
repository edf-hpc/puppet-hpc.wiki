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