### BUILD  A BITCOIN NODE

INITIAL STEPS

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