# Good News/Bad News
If you've gotten this far, congratulations!  That's a great achievement.  That's the good news.  The bad news is that all that work only got you to the point that Home Assistant knows what button you pushed on the remote.  Now you have to create all the automations and scripts so that those buttons actually do something.  You're basically recreating in Home Assistant all the things the Harmony Hub used to do.  In the "more good news" category, you'll be able to control anything you can control in Home Assistant.  And with the new IR stuff in 2026.04.0 and later, that's a lot of things.
# General Overview
I have three things I'm controlling with Home Assistant and the Harmony Companion Remote.
1. A Sony TV (via a combination of the official HomeKit integration and the [HomeKit TV Remote integration](https://github.com/nikf86/homekit-tv-remote) available in HACS.
1. An OSMC box running Kodi (via the official Kodi integration).
1. An AppleTV (via the official AppleTV integration).

I have an automation that listens for the Key Press from the Harmoino OpenHub device and routes things as needed.  I have a few helpers that store things like the device I'm controlling (so that the remote can switch which device is showing on the TV and which device HA is controlling).  And then I have a bunch of scripts for each button.  There's one "general" script for each button and then three more scripts for each button (one for each of the devices I have).
# Examples of All the Scripts
