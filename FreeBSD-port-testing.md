SolarNetwork Foundation relies on some FreeBSD ports that it also has contributed to. This guide discusses how that process works.

# Poudriere machine

We use [Poudriere][poudriere] to build and test the ports. The Porters Handbook has [great documentation][podriere-testing] on getting this set up. A FreeBSD virtual machine can be used for this purpose.

For this guide, the examples will demonstrate building the `databases/timescaledb` port. To start, create a Poudriere jail for the builds, for example:

```
poudriere jail -c -j tsdb_dev_111x64 -v 11.1-RELEASE
```

Once the build jail is created, you will need to configure `make.conf` options for it. In this example the configuration would be `/usr/local/etc/poudriere.d/tsdb_dev_111x64-make.conf` and might look like:

```
DEFAULT_VERSIONS+=pgsql=9.6 ssl=openssl python=2.7

OPTIONS_UNSET+= DOCS EXAMPLES TEST
```

# Manual ports tree

SNF maintains a [fork of the ports tree][ports-tree-fork] for testing out changes. This can be used with poudriere for testing ports easily. First you must create this ports tree in Poudriere, for example:

```
poudriere ports -c -m null -M /porters/matt/ports -p development
```

This will create the empty directory `/porters/matt/ports` and now we can replace that with a clone of the SNF repo, followed by setting up the `upstream` branch to keep up-to-date with FreeBSD's git repo:

```
cd /porters/matt
rmdir ports
git clone git@github.com:SolarNetwork/freebsd-ports.git ports

# configure upstream
cd ports
git remote add upstream https://github.com/freebsd/freebsd-ports.git
git fetch upstream

# pull latest upstream into local master
git checkout master
git merge upstream/master
```

# Testing a port

After making modifications to a port, then `poudriere testport` can build that port to test that it builds correctly. For example:

```
poudriere testport -j tsdb_dev_111x64 -p development -o databases/timescaledb
```

To leave the jail running after the build, i.e. to tweak and or solve build problems, add a `-I`. 
Or add `-i` to enter the jail in interactive mode.

# Submitting port patch

Patches for ports are submitted into FreeBSD's [Bugzilla][bugzilla] database. A patch can be created from git and attached to the bug report, for example:

```
git diff -p master . >/tmp/timescaledb.diff
```


 [poudriere]: https://www.freebsd.org/doc/handbook/ports-poudriere.html
 [poudriere-testing]: https://www.freebsd.org/doc/en/books/porters-handbook/testing-poudriere.html
 [ports-tree-fork]: https://github.com/SolarNetwork/freebsd-ports
 [bugzilla]: https://bugs.freebsd.org/bugzilla/
