Proudly maintained by the Rocket.Chat on RaspberryPi  (_RockOnPi_)  Community 

**_Q:   Can Rocket.Chat run on Pi One - model B,  model B+, or model A_**

A:   YES!   Community member @dashan (in https://demo.rocket.chat/ ) has reported success.  Hopefully he/she will share the steps shortly.

**_Q:  I am getting this error -  /home/server/Rocket.Chat/programs/server/npm/npm-bcrypt/node_modules/bcrypt/build/Release/bcryptlib.node wrong ELF class: ELFCLASS6_**

A:   Please make sure you follow the instruction here:  https://github.com/RocketChat/Rocket.Chat.RaspberryPi   It is the fastest (but not the only) way to get Rocket.Chat running on your Pi 2.


**_Q:  I am getting a GLIBC_2.15 error - /root/meteor/dev_bundle/bin/node: /lib/arm-linux-gnueabihf/libc.so.6: version `GLIBC2.15' not found (required by /root/meteor/dev_bundle/bin/node)...._**

A:  Please make sure you are working with a fresh install of the latest *Raspbian Jessie*!   This error indicates that you are working with the older Raspbian Wheezy OS image.

**_Q:  Can I run mongodb on the Pi also?  I'd like to keep everything together._**

A:  From experience of running Mongo on Pi for a few months - I would not recommend it.  Mainly the probability of data corruption is rather high.  If the Pi voltage suddenly dip - SD card corruption can often happen.  Having said this, there are community projects that trickle charge an inexpensive USB power pack as a Uninterruptable Power Supply (UPS).   And our own community member   @julien.reichardt in https://demo.rocket.chat  is forging new frontier  in an attempt to port Mongo 3 to run on the Pi for Rocket.Chat ! 
  

**_Q:  Everything is working, except mobile apps.  My mobile app shows only a blue and white screen when connecting to my RockOnPi ?!_**

A:  Known issue https://github.com/RocketChat/Rocket.Chat.Cordova/issues/59  , hopefully fixed soon.  Meanwhile, the bypass is to write down your ngrok URL - don't kill ngrok to maintain same URL.  Then restart the server, using the `ROOT URL` set to the correct ngrok URL.  That should bypass the bug.
  

_<b> Q:  Video and audio chat, plus screensharing are not working?  Is it because of the RockOnPi being a low power server? If it is, I understand :(  </b>_

A:  NO!   It is because you shared the `http://` ngrok link instead of `https://` ngrok link.  Share the `https://` ngrok link and video chat, audio chat, and screensharing will all work.

_<b> Q:  Come'on, you're joking!  This must be a PR stunt?!   A $30 on-premise server handling a hundred users and thousands of messages?  Can't be real -  I'm paying cloudy Smack thousands a month for the same sorta service. </b>_

A:  Well, welcome to RockOnPi 2016!  Judge for yourself.  Come talk to some RockOnPi community members at https://demo.rocket.chat/channel/raspberrypi  or check out our currently available [list of globally available community servers](https://github.com/RocketChat/Rocket.Chat.RaspberryPi/wiki/RockOnPi-Community-Servers).


_**Q:  Luv this hacking ... where do you guys hangout?**_

A: Come on over!   Join the fun.    We're in https://demo.rocket.chat/ .... go into public channel #raspberrypi   See you soon!


