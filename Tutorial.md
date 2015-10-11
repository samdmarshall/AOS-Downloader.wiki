## Installation

You can find basic installation instructions as part of the main [README](../blob/master/README.md) file. If you are looking for more detailed instructions you can check the [Installing](./Installing) section of the wiki.


## Guided Tutorial

AOSD has two interfaces: 

* an interactive command console
* flags passed on the command line

### Interactive Console

To launch into AOSD's interactive console you must launch it without passing it any additional command line flags:

`$ aosd`

On the first time you run this software you will be greeted by this message:

```
[INFO]: This appears to be the first time this has been run, you should run the "cache setup" command 
or pass "--buildcache" on the command line. This command will download several megabytes of plist 
files from "https://opensource.apple.com" so that packages can be looked up without querying the server.
```

When Apple publishes a new set of package releases on opensource.apple.com they will also publish metadata about the contents of the release. These gets published in the form of plist and txt files that have names and versions of the packages for the corresponding release. AOSD uses these files to build a map of what packages are available and uses them to generate the URLs to download the tarballs from. While it isn't required that you run the command to generate this cache to use the interactive console, it is recommended that you do because functionality will be limited. You will not be able to use the command line flag interface without allowing it to create an offline cache first. You can pass the flag `--buildcache` in addition to other flags on the first run of AOSD from the command line.

As mentioned this cache will download several megabytes of data, and this message will only appear after AOSD is installed or the cache is cleared by the user. 


You should now be greeted by this prompt:

```
:> 
```


#### Selecting a Release Type

Apple categorizes package releases based on the product the package is associated with. As of right now there are 4 release categories/types:

* OS X
* iOS
* Developer Tools
* OS X Server

Selecting a release type is required for accessing any package information. To select a release type, use the `type` command:

```
:> type
```

All of the commands in AOSD have tab-completion and will suggest and complete arguments to these commands. This can be accessed at any time by using pressing the tab key twice. 

```
:> type mac

Type: OS X
:> 
```

Once you select a release type, there will be a new line of information above your currently active prompt. This will provide context to what release type/version/package/build you are currently accessing. This contextual information does not carry between release types. You can reset this at any time by using the `type` command. You can also use the `type` command to reselect the type you have already selected. This will cause any other selected information to be cleared.

#### Selecting a Version

Each release type is versioned based on the corresponding public release. This associates what open sourced software packages were used in that particular release. The list of versions can be accessed via the `list` command once a release type is selected. The list of available versions can also be accessed via the auto-complete and suggestions feature of the `version` command.

```
Type: OS X
:> version 10.
10.10.5     10.9        10.7.1      10.5.8      10.4.10.ppc 10.4.5.x86  10.3.5      10.2.4      10.0.4     
10.10.4     10.8.5      10.7        10.5.7      10.4.10.x86 10.4.4.ppc  10.3.4      10.2.3      10.0.3     
10.10.3     10.8.4      10.6.8      10.5.6      10.4.9.ppc  10.4.4.x86  10.3.3      10.2.2      10.0.2     
10.10.2     10.8.3      10.6.7      10.5.5      10.4.9.x86  10.4.3      10.3.2      10.2.1      10.0.1     
10.10.1     10.8.2      10.6.6      10.5.4      10.4.8.ppc  10.4.2      10.3.1      10.2        10.0       
10.10       10.8.1      10.6.5      10.5.3      10.4.8.x86  10.4.1      10.3        10.1.5     
10.9.5      10.8        10.6.4      10.5.2      10.4.7.ppc  10.4        10.2.8.G5   10.1.4     
10.9.4      10.7.5      10.6.3      10.5.1      10.4.7.x86  10.3.9      10.2.8      10.1.3     
10.9.3      10.7.4      10.6.2      10.5        10.4.6.ppc  10.3.8      10.2.7      10.1.2     
10.9.2      10.7.3      10.6.1      10.4.11.ppc 10.4.6.x86  10.3.7      10.2.6      10.1.1     
10.9.1      10.7.2      10.6        10.4.11.x86 10.4.5.ppc  10.3.6      10.2.5      10.1       
:> version 10.6
10.6.8 10.6.7 10.6.6 10.6.5 10.6.4 10.6.3 10.6.2 10.6.1 10.6  
:> version 10.6.8
10.6.8
:> version 10.6.8
[INFO]: Downloading version manifest (mac-os-x-1068.plist)...
====================

Type: OS X
Version: 10.6.8
:>
```

You will note that there is an informational logging line here:

```
[INFO]: Downloading version manifest (mac-os-x-1068.plist)...
```

This will appear if the manifest file for the requested release version isn't found as part of the cache. If you have already run the `cache setup` command or passed `--buildcache` on the command line then you will most likely not see these messages. If you do see them then it is downloading the manifest  because it couldn't be found on disk. 

Once you have selected a release version, the contextual information above the active prompt now includes that as well. 


#### Selecting a Package

There are two ways you can select a specific package:

* By version of the release type
* By build number of the package

To select a package by name use the `package` command.

##### By Version

Selecting a package by the version of release type is the most efficient way to get a specific package release without having to look up which build of the package corresponds to the public release version. 

```
Type: OS X
Version: 10.6.8
:>  
```

Starting from this selected release type and version, using the `package` command will suggest (use the tab-completion) packages that were released with this version. Selecting a package when a release version is selected will automatically select the build of that package for that release version.

```
Type: OS X
Version: 10.6.8
:> package CF

Type: OS X
Version: 10.6.8
Package: CF
Build: 550.43
:> 
```


##### By Build Number

Packages can also be selected by their build number, without having to know which public release it was part of. After selecting a release type you can use the `list` command to display a list of all packages that have been released as part of the currently selected release type

```
Type: OS X
:> list
Packages for mac:
Apple16X50Serial
Apple3Com3C90x
AppleAC97Audio
AppleADBButtons
...
zip
zlib
zsh
====================
```

Any of these packages can be selected by using the `package` command. This will work the same way as described in selecting a package by release version except now you will have to specify the build number.

```
Type: OS X
:> package CF

Type: OS X
Package: CF
:> list
Builds for package CF:
1153.18
1152.14
1151.16
855.17
855.16
...
299.35
299.33
299.32
299.31
299.3
299
====================
```

To select the specific release of a package use the `build` command. This will provide the the same list of suggestions as was displayed via the `list` command.

```
Type: OS X
Package: CF
:> build 
1153.18 855.16  744.18  635.19  550.42  550     476.15  368.28  368.18  299.35  299.3  
1152.14 855.14  744.12  635.15  550.29  476.19  476.14  368.27  368.11  299.33  299    
1151.16 855.11  744     635     550.19  476.18  476.13  368.25  368.1   299.32 
855.17  744.19  635.21  550.43  550.13  476.17  476.10  368.26  368     299.31 
:> build 115
1153.18 1152.14 1151.16
:> build 1153.18

Type: OS X
Package: CF
Build: 1153.18
:> 
```


#### Downloading a Package

Once you have selected a specific package release to download (the contextual information above the prompt must show at least the Type, Package, and Build) you can use the `download` command to download a tarball of the released source code.

```
Type: OS X
Package: CF
Build: 1153.18
:> download
[INFO]: Downloaded "CF-1153.18" to "/Users/Samantha/Downloads/CF-1153.18.tar.gz"
[INFO]: The package "CF-1153.18" has been downloaded to "/Users/Samantha/Downloads".
====================
```

You will see some informational messages logged about what was downloaded and to where. When AOSD downloads a package it will download the tarball then it will check the hash (sha256) of the file against a list of recorded hashes to validate the file's authenticity. If the hash doesn't match then AOSD will leave the tarball compressed and display information about the conflicting hashes. If you encounter this please file an issue about it so the hash can be updated or radar filed about it.

**NOTE:** The list of hashes is user generated (primarily by me). This is to validate file authenticity and to ensure that releases don't get altered if they disappear off the server (this has happened, no files were altered). 

#### Updating

Since Apple does not announce open source releases and there is no feed that publishes when the open source page gets updated, AOSD has an updating mechanism that allows for this information to be downloaded from a hosted source. The `update` command will pull down new versions of the core plist files it uses to track open source releases and the hashes for the specific packages. The address this points at is user-configurable however it is recommended that you use the default address.

#### Configuration

There are a couple of user-configurable settings in AOSD. They can be accessed via the `config` command. This command takes a secondary command:

* display
* set
* defaults

##### Display

The `config display` command will print out a representation of the full configuration for this install of AOSD. It takes no additional arguments.

```
:> config display
[INFO]: Current Configuration:
"download_directory": "~/Downloads"
"core_url": "https://raw.githubusercontent.com/samdmarshall/AOS-Downloader/master/aosd/data/"
"requests_via_https": "True"
"first_run": "False"
"verbose_logging": "False"
====================
```

##### Set

The set command is used to alter any of the existing settings. It takes two additional arguments, first being the key of the setting and the second being the new value for that key.

Read+Write Keys:

* `core_url` : This key is used to specify the url address of a directory that should be accessed to update the release information and package hashes that AOSD stores on disk. 
* `download_directory` : This key allows you to change the default directory that packages are downloaded to. When setting this key you can use a tilde "~" as part of the path. Paths will be expanded to the full path when used.
* `verbose_logging` : This is a boolean flag to enable additional logging when using AOSD. Much of the additional logging is related to downloading and decompressing the package tarballs.
* `requests_via_https` : This key is a boolean flag that allows the user to set if they want to access opensource.apple.com via `https` or `http`. By default this is enabled and will use `https` connections.

```
:> config set core_url https://raw.githubusercontent.com/samdmarshall/AOS-Downloader/master/aosd/data/

:> config set download_directory ~/Downloads/AOSD/

:> config set verbose_logging True

:> config set requests_via_https FALSE
```

Note: Boolean flags will respond to "True", "TRUE", and "true" to enable and "False", "FALSE", "false" to disable.

Readonly keys:
* first_run : This is a boolean flag that will display if the release manifest files have been cached to disk. This can only be reset by running the `config defaults` command.

##### Defaults

The defaults command is used to restore AOSD to the original default settings configuration. Running this command will reset the state of the "first_run" key but will not remove the on-disk cache. To clear the message about not having a cache please run the `cache rebuild` command.

