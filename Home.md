Welcome to the AOS-Downloader wiki!


### What is this?

AOSD is a project I started to grant easier access to the open source packages that Apple posts on https://opensource.apple.com. Originally started as a simple python script, it is now a fully featured command line utility that allows for fetching all known releases on Apple's open source site. 


### Features

* Caches package metadata, only requires a single network request per download
* Customizable download locations for packages
* Supports downloading over HTTP and HTTPS (defaults to HTTPS)
* Validates the downloaded packages via sha256 hash to ensure source is genuine
* Can fetch updates to the release lists without upgrading or reinstalling the software

### More Information

* [Installation Instructions](./Installing)
* [Tutorial](./Tutorial)
* [Submitting Updates](./Submitting-Updates)
* [Future Plans](./Future-Plans)