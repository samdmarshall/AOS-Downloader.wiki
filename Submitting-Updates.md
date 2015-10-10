## Submitting Updates

### Release Updates

Unlike the previous version, the code of `aosd` does not need to be updated to support new open source releases. Releases are now cateloged in plist files that ship with each distribution. To update these files to the latest version, you can run the `update` command in the command console. You can also point `aosd` at your own versions of the plists by modifying the `core_url` setting in the config.

* Releases: https://github.com/samdmarshall/AOS-Downloader/tree/master/aosd/data/releases.plist
* OS X: https://github.com/samdmarshall/AOS-Downloader/tree/master/aosd/data/mac.plist
* iOS: https://github.com/samdmarshall/AOS-Downloader/tree/master/aosd/data/ios.plist
* Developer Tools: https://github.com/samdmarshall/AOS-Downloader/tree/master/aosd/data/dev.plist
* OS X Server: https://github.com/samdmarshall/AOS-Downloader/tree/master/aosd/data/server.plist

The `releases.plist` dictates what release types there are. 

* Key: `package_name` 
* Value: This must be the same as the release index plist name. 

* Key: `display_name`
* Value: This is the name shown on the command console when selecting a release type.

Each of the release type plists (`mac`, `ios`, `dev`, `server`) consists of an array that is ordered from newest (first index) to oldest (last index). Each element in the array is a dictionary that contains 3 key-value pairs:

* Key: `name`
* Value: Display name of the release, this should correspond with the human readable number on main page of opensource.apple.com

* Key: `version`
* Value: The version number used for the release. To find this, please check the URL of the package list link for the specific release.

* Key: `prefix`
* Value: This is the prefix to the specific release version based on the release type. To find this, please check the URL of the package list link for the specific release.


Example:

	https://opensource.apple.com/release/developer-tools-63/


	https://opensource.apple.com/release/<prefix>-<version>/


In this case:

* `prefix`=`developer-tools` 
* `version`=`63`
* `name`=`6.3`


When you are submitting a release update, please also update the [hashes.plist](https://github.com/samdmarshall/AOS-Downloader/blob/master/asod/data/hashes.plist) file to include the sha256 (`shasum -a 256 <file>`) of the `.tar.gz` file.


### Code Updates

Please see the [CONTRIBUTING.md](../blob/master/CONTRIBUTING.md) file for guidelines of how to make pull requests and submit changes to the code. 