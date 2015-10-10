### Automated Download and Patching

I would like to get to a point where another project of mine ([OS X Private SDK](https://github.com/samdmarshall/OSXPrivateSDK)) is no longer necessary. Instead I would like to have a repo that contains patches for Apple's open source packages. This would allow for automated download and validation of packages via AOSD and then apply code patches to allow for them to be built out of the box.

I have a [repo](https://github.com/samdmarshall/homebrew-apple-open-source) that I am using to host these patches to run via [homebrew](https://github.com/Homebrew/homebrew).

To get access you will need to run

```
$ brew update
$ brew tap samdmarshall/apple-open-source
```

then run `brew install` on the package you wish to retrieve and build.