**TODO**: Add the rest of the cool hacks out there.

#### DIY Console Serial Connections & Dataloggers - Console Firmware < 3.0
[The post that started it all!](http://madscientistlabs.blogspot.ca/2011/01/davis-weatherlink-software-not-required.html "MadScientistLabs").  Use a 3.3V USB to Serial Adapter to interface your Davis VP2 or Vue console to your PC / Raspberry Pi / whatever.  Here is the Expansion Connector pinout from that post

![Console Expansion Connector Pinout](http://2.bp.blogspot.com/_Nvf6aanA8XE/TTzcIXs-aJI/AAAAAAAAAKQ/SFMqAEJXWZY/s1600/VP2+Expansion.jpg)

That soon led to this [Wireless Zigbee interface by af4ex on WXForum](http://www.wxforum.net/index.php?topic=10721.msg104689#msg104689 "WXForum")
![XBee Console Interface](http://www.qsl.net/a/af4ex/images/Finished.png)

That was followed a little while later with a [DIY datalogger hack](http://madscientistlabs.blogspot.ca/2011/10/build-your-own-davis-console-datalogger.html "MadScientistLabs") using the same Atmel AT45DB011 flash chip used in the Davis design.

![DIY Davis Datalogger](http://3.bp.blogspot.com/-vgu8s3Ldc7Y/Tr9AHWjmc4I/AAAAAAAAARg/EILHHnookzg/s400/Logger+Breadboard.jpg)

#### DIY Data Logger - Console Firmware 3.0+
Davis Console Firmware 3.0+ included a "feature" that disabled direct serial connections to the console as well as third party data loggers.  For a little while, anyway.  The combined efforts of a number of people are summarized in [JoeBean's WXForum writeup](http://www.wxforum.net/index.php?topic=18110.msg235399#msg235399 "WXForum") showing how to build a datalogger that works with this newer firmware.
It includes belfryboy's PCB design, a parts list, and some Arduino code that you'll need to program the security register in the Atmel flash chip.  This last bit is needed to fool the console into thinking you've got a genuine Davis logger attached.

#### Bluetooth Connectivity and DataLogging for the VantagePro2
This epic hack comes from Ingineer on WXForm, who noticed that the Davis VP2 Console circuit board already has a spot for a datalogger EEPROM on it.  After soldering that on, he went the extra mile and added Bluetooth connectivity via a low cost Bluetooth to Serial adapter.  [Check it out!](http://www.wxforum.net/index.php?topic=16937.msg163431#msg163431 "WXForum").  Note that you are going to have to program the serial register in the Atmel flash chip if you are going to try this with Firmware 3.0+ as described in the previous hack.
![Bluetooth Console Interface](http://ingineerix.com/pic/?davishack2sm)