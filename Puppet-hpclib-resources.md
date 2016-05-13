``hpclib::print_config``
=========================

Print a configuration file from a hash or an array. 

Parameters
-----------

* ``style``: See below, no default, one of ``ini``, ``ini_flat``, ``keyval``, ``linebyline`` or ``yaml``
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
``data`` is a hash of sections with keys pointing to values and comments. comments are optional, the ``value`` construct can be ommited.

###``ini_flat``:
``data`` is a hash of keys pointing ot values and comments. comments are optional.

###``keyval``:
``data`` is a hash of key value pairs. No comment allowed. 

###``linebyline``:
``data`` is an array of lines dumped into the file

###``yaml``:
Dump the content of ``data`` as a YAML file.