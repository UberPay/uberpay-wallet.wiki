### BUILD  A BITCOIN NODE

## INITIAL STEPS

Before you connect your Raspberry Pi to Internet, boot it, login with the default user name pi and password raspberry and run the configuration tool [[Tutorial](http://www.raspberrypi.org/help/quick-start-guide/)]:

`sudo raspi-config`


![](http://raspnode.com/img/configmenu.png)

Use menu Expand file system to expand the file system of the Raspbian OS to the full capacity of your microSD card.


**Select Internationalization options to:**

- Change locale, make sure that at least “en_US.UTF-8 UTF-8″ is selected
- Change timezone to set your, you guessed it right, time zone

Remember to change the default password, use Change user password menu option. Make sure to chose a strong one [[guide](http://world.std.com/~reinhold/diceware.html)].

Optionally select Advanced options and enable SSH server, this will allow you to access the node remotely.

If you want to be able to SSH into your Raspnode, you can enable the SSH server here.

- Select "8 Advanced Options" then select "SSH"
- Select "Enable"

**To change hostname:** 

The default hostname is set to "raspberry". We'll change ours to "raspnode" and the rest of the tutorial will assume this. If you leave yours as "raspberry" or change it to something else, anytime you see the hostname mentioned, use that instead of "raspnode".

- Select "8 Advanced Options" then select "Hostname"

Edit the hostname to “raspnode" without quotes (or to your desired hostname)

- Select "OK"

Here you can also change the default user (which is "pi") and password (which is "raspberry"). We'll leave these as is for the tutorial. If you change your username, make sure to use that instead of "pi" when it shows up in this tutorial.

**To set your timezone:**

- Select "4 Internationalisation Options"
- Select "Change Timezone"

Go through the selection process to select your timezone, then select **"OK"**

Quit configuration tool and reboot:

`sudo reboot`

## CONFIGURE MicroSD 64GB or 128GB

ENLARGE SWAP FILE

A swap file allows the microCD card to be used as extra memory if needed. It is slower and heavy use will shorten the life of a microSD card. Raspbian defaults to a 100Mb swap file which is not actually needed to build and run Bitcoin core under normal operating conditions. However if you are expecting to download the whole blockchain on the raspnode or the blockchain gets significantly behind, the downloading of extra blocks to catch up can exceed the built in memory and cause Bitcoin core to crash. Enlarging the swap file by a little bit protects against this possibility.

Edit /etc/dphys-swap:

`pi@raspnode~$ sudo nano /etc/dphys-swapfile`

And change the default size of 100

`CONF_SWAPSIZE=100`

To 1000

`CONF_SWAPSIZE=1000`

Save and exit. Then run:

`pi@raspnode~$ sudo dphys-swapfile setup`

`pi@raspnode~$ sudo dphys-swapfile swapon`

## DOWNLOADING BITCOIN CORE DEPENDENCIES

In order to install Bitcoin Core we need to install a few tools and software packages. First let's make sure everything is up to date and update it if it isn't:

`pi@raspnode~$ sudo apt-get update`

`pi@raspnode~$ sudo apt-get upgrade -y`

This one liner will download and install the packages we will need for Bitcoin Core 0.11.1:
That should take just a couple minutes. 

`pi@raspnode~$ sudo apt-get install autoconf libtool libssl-dev libboost-all-dev libminiupnpc-dev -y`

> _If you plan on using bitcoin-qt (the GUI and wallet) then you'll have to install additional dependencies:_

> `pi@raspnode~$ sudo apt-get install qt4-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev -y`

Make a directory to download required files:

`pi@raspnode~$ mkdir ~/bin`

`pi@raspnode~$ cd ~/bin`

Bitcoin Core 0.11.1 uses version 4.8 of the Berkeley database so we'll need to download, build, and install it.

Download the Berkeley database source code, unzip it, then build the BerkeleyDB.

`pi@raspnode~/bin$ wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz`

`pi@raspnode~/bin$ tar -xzvf db-4.8.30.NC.tar.gz`

`pi@raspnode~/bin$ cd db-4.8.30.NC/build_unix/`

`pi@raspnode~/bin/db-4.8.30.NC/build_unix$ ../dist/configure --enable-cxx`

`pi@raspnode~/bin/db-4.8.30.NC/build_unix$ make -j4`

The "make -j4" command should take around 5 minutes to complete. If you get errors, then remove the "-j4" and just execute "make". This will take around 20 minutes.

`pi@raspnode~/bin/db-4.8.30.NC/build_unix$ sudo make install`

## INSTALLING BITCOIN

Download the Bitcoin Core 0.11.x (0.11.1 as of Nov 1, 2015) source code from github and build it.

 `pi@raspnode~/bin/db-4.8.30.NC/build_unix$ cd ~/bin`

 `pi@raspnode~/bin$ git clone -b 0.11 https://github.com/bitcoin/bitcoin.git`

 `pi@raspnode~/bin$ cd bitcoin/`

 `pi@raspnode~/bin/bitcoin$ ./autogen.sh`

Using bitcoin-Qt (the GUI and wallet) command:

`pi@raspnode~/bin/bitcoin$ ./configure CPPFLAGS="-I/usr/local/BerkeleyDB.4.8/include -O2" LDFLAGS="-L/usr/local/BerkeleyDB.4.8/lib" --enable-upnp-default --with-gui`

**NOTE:**
- The '`-O2`' arguments above are a capital letter **O**, not the number zero. Make sure there is a space after /include and `-O2`.
- If you don't want to use UPnP, which automatically tries to open a port on your router for incoming Bitcoin connections on 8333, then remove '`--enable-upnp-default`'.

Once that completes, then run:

`pi@raspnode~/bin/bitcoin$ make -j2`

- The "`make -j2`" command should take around 45 minutes to complete if running without including the GUI, and around 90 minutes if being run with the GUI. Don't use "`-j4`" for this build. 
- If you get errors using "`-j2`", then just run "make" and it will take around 90 minutes if building without the GUI and 3 hours if building with the GUI.

`pi@raspnode~/bin/bitcoin$ sudo make install`