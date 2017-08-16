## Linux VM

It is highly recommended to setup a Linux VM (Ubuntu preferred) to make sure that we don't end up messing the host system. 

## Getting the sources

First make sure that you don't have `radare2` package preinstalled from other sources (in case you are not using a VM). 

Fetch the sources from the forked repository. 

    git clone ssh://git@github.com/rkrp/radare2.git

Install the following dependencies for building the Python bindings

    sudo apt install valabind swig

## Building

This is a one time process. But, this will consume sometime. From the root of the radare2 sources, execute

    sys/install.sh

This will automatically start building `radare2` in your system and install it. 

## Python Plugin Bindings

We have decided to go with Python2 for the plugin development. There are issues with Python3 support upstream and so, this is the best we have got so far. 

    r2pm -gi lang-python2

## Test

To make sure that everything is setup properly, make a python script `test.py`

```
import r2lang
print("Python Bindings installation successful!")
```

To test it out run, 

    r2 -i test.py /bin/ls 

if r2 doesn't complain that `r2lang` is not found and if you are able to read the success message, you are good to go 😁 