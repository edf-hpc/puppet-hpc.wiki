``hpclib::print_config``
=========================

Print a configuration file from a hash or an array. 

Parameters
-----------

* ``style``: See below, no default, one of ``ini``, ``keyval``, ``linebyline`` or ``yaml``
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

### entries

For ``ini`` and ``keyval``, an entry is a structure that can have the following forms:

#### Direct string

~~~
"key" => "value"
~~~

If the separator is ``=``, it will be written as:

~~~
key=value
~~~

#### Commented value

~~~
"somekey" => { 
  "comment" => "Some Comment",
  "value"   => "somevalue",
}
~~~

If the separator is ``=``, it will be written as:

~~~
#Some Comment
somekey=somevalue
~~~

Comment can be undefined or ommited.

###``ini``:
``data`` is a hash of sections pointing to an array of entries

~~~
"SectionA" => {
  "key1" => {
     "value"   => "a,b,c,d",
     "comment" => "Ordered letters",
   },
  "key2" => {
     "value"   => "1,2,3,4",
     "comment" => "Ordered numbers",
   }
},
"SectionB" => {
  "key1" => {
     "value"   => "a,c,d",
     "comment" => "Ordered letters",
  },
  "key3" => {
     "value"   => "1,2",
     "comment" => "Ordered numbers",
   },
}

~~~ 

If the separator is ``=``, it will be written as:

~~~ini
[SectionA]
#Ordered letters
key1=a,b,c,d
#Ordered numbers
key2=1,2,3,4

[SectionB]
#Ordered letters
key1=a,c,d
#Ordered numbers
key3=>1,2

~~~


###``ini_flat``:
``data`` is a hash of entries.

###``keyval``:
``data`` is a hash of key value pairs. No comment allowed. 

###``linebyline``:
``data`` is an array of lines dumped into the file

###``yaml``:
Dump the content of ``data`` as a YAML file.