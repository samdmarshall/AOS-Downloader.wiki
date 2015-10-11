# Installing AOSD

Installation is very simple, if you run into any issues please see the [Requirements](./Requirements) page of the wiki.

## From Source

Via SSH:
```
$ git clone git@github.com:samdmarshall/AOS-Downloader.git
$ cd AOS-Downloader/
$ python setup.py install --user
```

Via HTTPS:
```
$ git clone https://github.com/samdmarshall/AOS-Downloader.git
$ cd AOS-Downloader/
$ python setup.py install --user
```

## Homebrew

Stable:
```
$ brew update
$ brew tap samdmarshall/formulae
$ brew install samdmarshall/formulae/aosd
```

Development:
```
$ brew update
$ brew tap samdmarshall/formulae
$ brew install samdmarshall/formulae/aosd --HEAD
```