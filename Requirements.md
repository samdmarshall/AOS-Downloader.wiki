# Requirements

AOSD should not require any additional configuration of your default Python installation, however I think it is important to make this as transparent as possible so this is a list of all of the modules and other requirements needed for this software to function.

## Operating Systems

This software is written on and for OS X systems, it does run on other Unix and Linux based systems. I don't know if this will function correctly on Windows systems.

## Python Version

I write this software against Python 2.7.x on OS X 10.9.5 and 10.10.5 using the system version of Python. I test this against Python 3.4.x on my server running Ubuntu 14.04.3. I have tried to make this 100% compatible with Python 2 and 3 out of the box but sometimes I will miss things with Python 3 compatibility. If this happens please open an issue on it so I can fix it.


## Installation

This software uses the Python module `setuptools` for installation. This isn't always installed with Python, there are [detailed instructions](https://pypi.python.org/pypi/setuptools#installation-instructions) on how to install it.

## Modules

I have configured the `setup.py` file to resolve all modules it depends on and list them as required if they aren't installed but here is a list of modules used incase that fails. 

**NOTE:** All modules are required to be at least the version that ships with Python 2.7

Non-specific:
* argparse
* sys
* platform
* os
* cmd
* plistlib
* string
* subprocess
* hashlib
* logging
* gzip
* tarfile
* readline

Python 2 Specific:
* urllib2
* httplib
* urlparse

Python 3 Specific:
* urllib
* http

## Additional Requirements

There is an assumption made that you have git installed when running `setup.py`. Since the recommended method of install is via homebrew or by cloning the repo this is a fairly safe assumption. Without having git installed on your system you will need to bypass part of the `setup.py` script to remove adding the commit hash to the version for installation.  

One of the commands available requires the use of the `diff` binary to generate diffs of two versions of a package. Not having this binary installed will not prevent this software from being used, however it will cause an error in creating the diff file when the command is run. 