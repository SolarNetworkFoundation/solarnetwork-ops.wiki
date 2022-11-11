# OpenDNP3 Debian packaging

This guide outlines how we package [OpenDNP3][opendnp3] for use on Debian based SolarNodes. See
the [OpenDNP3 setup guide][setup-guide] for information on how to get and compile OpenDNP3. This
document assumes that guide has been followed already.

## Packaging requirements

Packaging done via [fpm][fpm]. To install `fpm`:

```sh
$ sudo apt-get install ruby ruby-dev build-essential

# For Ruby < 2.6
$ sudo gem install --no-ri --no-rdoc fpm

# For Ruby 2.6+
$ sudo gem install --no-document fpm
```

## Create package

Use `fpm` to package the library. To package, first copy the Debian [package scripts][pkg-scripts]
to a new `../debian` directory. Then:

```sh
# Build the main package
$ fpm -s dir -t deb -m 'packaging@solarnetwork.org.nz' \
	--vendor 'SolarNetwork Foundation' \
	-n opendnp3 -v 2.2.0 \
	--description 'Shared libraries for OpenDNP3' \
	--license 'Apache License 2.0' \
	--url https://github.com/automatak/dnp3 \
	-f -C local \
	-d 'libssl1.0.2' \
	--deb-activate noawait \
	--after-install ../debian/opendnp3.postinst \
	--before-remove ../debian/opendnp3.prerm \
	--after-remove ../debian/opendnp3.postrm \
	--deb-config ../debian/opendnp3.config \
	--deb-templates ../debian/opendnp3.templates \
	usr/lib

# Build the developer package
$ fpm -s dir -t deb -m 'packaging@solarnetwork.org.nz' \
	--vendor 'SolarNetwork Foundation' \
	-n opendnp3-dev -v 2.2.0 \
	--description 'Development headers for OpenDNP3' \
	--license 'Apache License 2.0' \
	--url https://github.com/automatak/dnp3 -f -C local \
	-d 'libssl1.0-dev' \
	usr/include
```


[fpm]: https://github.com/jordansissel/fpm
[opendnp3]: https://github.com/automatak/dnp3
[pkg-scripts]: https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/develop/packages/opendnp3/debian
[setup-guide]: https://github.com/SolarNetwork/solarnetwork/wiki/OpenDNP3-Raspbian-Setup
[sn-jbindings]: https://github.com/SolarNetwork/solarnetwork-external/tree/develop/net.solarnetwork.external.opendnp3-bindings
