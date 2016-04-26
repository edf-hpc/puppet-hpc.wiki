``hpclib::print_config``
=========================

Print a configuration file from a hash or an array. 

Parameters
-----------

* ``style``: See below, no default, one of ``ini``, ``ini_flat``, ``keyval`` or ``linebyline``
* ``data``: Content of the file in Hash or Array form (see Styles), no default
* ``target``: Path of the file to write, default to the name of the resource
* ``separator``: Character separating the key and value, default: ``=``
* ``comments``: Character to begin a comment line, default: ``#``
* ``mode``: Permissions mode of the file, default: ``0644``
* ``owner``: User owner of the file, default: ``root``
* ``exceptions``: Key that do not use the ``separator``, default: ``[]``
* ``excep_separator``: Separator to use for ``exceptions`` keys, default: ``' '``

Styles
------

###``ini``:

###``ini_flat``:

###``keyval``:

###``linebyline``:
