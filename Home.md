PI Board
===========

Requirements

rrdtool

Start browser at boot
======
-Script: startbrowser
- add the script in /etc/rc.local

Run node at start
======
https://thomashunter.name/blog/running-a-node-js-process-on-debian-as-an-init-d-service/

- install npm forever
- create init.d script
- make this file executable
- sudo update-rc.d xxxxxxx defaults

Stop service
==
- sudo /etc/init.d/pinode stop
- sudo service pinode start


Avoid screen saver
====
edit file /etc/kbd/config

- BLANK_TIME=0
- BLANK_DPMS=off
- POWERDOWN_TIME=0

sudo nano /etc/lightdm/lightdm.conf

Add the following lines to the [SeatDefaults] section:


# don't sleep the screen
xserver-command=X -s 0 dpms

Display
==

http://forums.pimoroni.com/t/official-7-raspberry-pi-touch-screen-faq/959

Idea
===
javaFX
https://wiki.openjdk.java.net/display/OpenJFX/OpenJFX+on+the+Raspberry+Pi