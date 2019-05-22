# SolarNode Raspbian Setup Guide

This guide outlines how we create the SolarNode OS image for the Raspberry Pi, based on the 
Raspbian OS. This guide is based on the Debian 9 (Stretch) release of Raspbian.

# Requirements

You'll need the following to follow this guide:

 * a host computer with a SD card reader
 * a 2GB SD card (or larger)
 * a Raspberry Pi
 * an ethernet cable and network to connect it to
 * confidence using the command line
 * software lik `git` and `rsync` on your host computer

This guide assumes you are using a Linux based host. The commands are similar if using an OS X based
host, but there can be slight differences. This guide was created using a Raspberry Pi 3. Your
milage might vary with other Pi models.

You'll need a way to figure out the IP address of the Pi once it boots, so you can access it over
your network. If your local router has any sense whatsoever, you should be able to access it via the
`raspberrypi` hostname Raspbian defaults to. If your router is not so sensible, and you have access
to its management UI, the Pi should show up on its list of connected devices. Otherwise, your router
is totally lame and you should go buy a better one. You can try to discover its address via
[nmap](https://security.stackexchange.com/questions/36198/how-to-find-live-hosts-on-my-network).
Good luck.

**Note** it is possible to perform these steps with a WiFi network connection if your Pi has WiFi,
or without any network connection if you have a keyboard/monitor you can plug into the Pi. You'll
have to use your Pi Fu to figure out those steps yourself, as this guide won't help you.


# Get Raspbian onto a SD card

Download the <b>Raspbian Stretch Lite</b> image from the [Raspbian download
page](https://www.raspberrypi.org/downloads/raspbian/). Once downloaded, unzip the archive and
you'll end up with an image file, like `2019-04-08-raspbian-stretch-lite.img`. Write that image file
to your SD card. You can use `dd` for this, or the handy `dcfldd`:

```sh
# NOTE be sure to use the right of= for your SD card!
# NOTE be sure the SD card is not currently mounted!
$ sudo dcfldd of=/dev/sde conv=sync,noerror,notrunc bs=2M statusinterval=8 if=2019-04-08-raspbian-stretch-lite.img
```

Once that is complete, we want to create a `/boot/ssh` marker file on the SD card, so that a SSH
server is started when the OS starts up. This allows us to perform the install without any keyboard
or monitor attached to the Pi.

Mount the `/boot` partition of the SD card, which is the first partition:

```sh
# NOTE the device should match the one above, plus "1"
$ sudo mkdir /mnt/SOLARBOOT
$ sudo mount /dev/sde1 /mnt/SOLARBOOT
$ sudo touch /mnt/SOLARBOOT/ssh
$ sudo umount /mnt/SOLARBOOT
```


# Get the setup script

The [solarnode-os-images](https://github.com/SolarNetwork/solarnode-os-images) repository contains
a handy-dandy script that will take the stuffy old Raspbian OS and turn it into a shiny new 
SolarNode OS. Grab that repository now, if you don't already have it:

```sh
$ git clone https://github.com/SolarNetwork/solarnode-os-images.git
```


# Boot Raspbian

Take your freshly minted SD card and stick it ~~to~~ in your Pi. Connect the ethernet cable to the
Pi. Plug in the power cord to the Pi. _It's alive!_ (you should now say, loudly, so others look over
and wonder what you're on about). Wait a minute or so, and then the Pi should appear on your network.
**Be patient here**, especially on older/slower Pi hardware, as it can take a while for the initial 
SSH keys to get generated as it boots up. Test connectivity to the Pi using `ssh`:

```sh
$ ssh pi@raspberrypi
# NOTE the default password is `raspberry`
pi@raspberrypi's password: 
Linux raspberrypi 4.14.98-v7+ #1200 SMP Tue Feb 12 20:27:48 GMT 2019 armv7l
pi@raspberrypi:~ $
```

Ignore any of the dire warnings Raspbian might throw at you when you connect.


# Run SolarNode setup script

Now let's copy that handy-dandy setup script over to the Pi, along with some configuration files. If
you're still logged into the Pi, please `exit` back to your own computer.

```sh
$ cd solarnode-os-images/debian/pi

# transfer the script and configuration to the Pi's /var/tmp directory
$ rsync -av bin conf pi@raspberrypi:/var/tmp
```

Now we can `ssh` back to the Pi, and run the script:

```sh
$ ssh pi@raspberrypi

pi@raspberrypi:~ $ cd /var/tmp
pi@raspberrypi:/var/tmp $ sudo ./bin/setup-pi.sh
```

You should see output like the following:

```
Setting root device /dev/mmcblk0p2 label to SOLARNODE... OK
Setting hostname to solarnode...
Setting up solarnode /etc/hosts entry...
Creating user solar... OK
Deleting user pi...ERROR
You might need to log out, then back in as the solar user to continue.
```

☠️ What the heck, this script seems neither handy _nor_ dandy. But wait! This is supposed to happen.
Just follow the instructions, and `exit` and `ssh` back, this time as the new `solar` user:

```sh
pi@raspberrypi:/var/tmp $ exit
$ ssh solar@raspberrypi
# NOTE the password is `solar`
```

At this stage, we must really run the script as the `root` user, and then continue:

```sh
solar@solarnode:~ $ sudo su -
root@solarnode:~# cd /var/tmp
root@solarnode:/var/tmp# ./bin/setup-pi.sh
```

Sooner or later, you'll be presented with a configuration screen for the `localepurge` package. You
can just immediately hit the **Ok** button (use <kbd>Tab</kbd> to navigate, <kbd>Space</kbd> to
select/choose, and <kbd>Return</kbd> to dismiss). When it then asks if you want to use `dpkg
--path-exclude` you can also immediately hit the **Yes** button.

![localepurge configuration](images/Debian/localepurge-configuration.png)

At this stage, you might as well go get a 🍩 and ☕️ because it will take a wee while to perform all
the super hard tasks the script will do on your behalf. You might want to make sure your host
computer doesn't go to 😴 if you step away, which might stop the script from completing. If that
does happen, however, just `ssh` back to the Pi and start from the previous step. The script is
smart enough to pick up where it left off.

Eventually, you'll be prompted to configure the `sn-wifi` package, which is for configuring a WiFi
connection on the Pi. You'll be asked for a country code, WiFi network name, and password.

![sn-wifi configuration](images/Debian/sn-wifi-configuration.png)

If you fill in all the details, the WiFi connection will be brought up. You can skip this by just
leaving the values blank. If you ever want to re-configure the settings, just run `dpkg-reconfigure
sn-wifi`.

And then, almost as quickly as it began, the script ends. Hopefully like this:

```
Creating boot time filesystem expand marker /boot/sn-expandfs... OK
Removing swap file /var/swap... OK
```

# Now what?

Time to reboot! Only then will the transformation be complete. Gone is the stuffy, boring, plain
old Raspbian OS; enter the glorious SolarNode OS 🌞! 

```sh
root@solarnode:/var/tmp# reboot
Connection to raspberrypi closed by remote host.
Connection to raspberrypi closed.
```

**Note** the Pi will identify itself as `solarnode` on the network from now on. Give it a few
minutes to reboot, then you can visit the SolarNode GUI via [http://solarnode/](http://solarnode/).
Assuming, of course, that you replaced your lame router with a sensible one, way back at the start
of this guide. 🎉

![SolarNode GUI](images/Debian/solarnode-setup-gui.png)

# Deep dive into script internals

What, oh what is this script _doing_ anyway, you might ask? Fair question. To be honest, I'm not
100% sure, because I wrote it over many late nights. At a high level, _hopefully_ it does the
following:

 * remove all software not required by SolarNode
 * configure the OS to minimize writing to the SD card
 * make the world a better place

That's it! If you _really_ want to know more, why don't you take a look at the
[source](https://github.com/SolarNetwork/solarnode-os-images/blob/master/debian/pi/bin/setup-pi.sh)?
There are even a few comments in there, and stuff that.
