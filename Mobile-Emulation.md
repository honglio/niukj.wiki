# About
Every new PR is required to be working on all resolutions down to `320px`, mobile as well as desktop
If you don't have a device to test with, you could use **Mobile Emulation Mode in Chrome**

# Requirements
You’ll need latest Chrome version (37 at the time of writing this).

# How to
Start Chrome, navigate to the web page you want to test and open the **Developer Tools** (Menu > Tools > Developer Tools, Cmd+Opt+I on Mac or F12 / Ctrl+Shift+I on Windows and Linux).

Click the Mobile icon in the top-left.

![image](https://cloud.githubusercontent.com/assets/1814900/4309648/a7df01f0-3e9e-11e4-975b-31846d8ddb0a.png)

You should see an Emulation tab in the Console Drawer

![image](https://cloud.githubusercontent.com/assets/1814900/4309671/d925ac50-3e9e-11e4-8cf2-6ce5b8f600ea.png)

# Testing
The Device section provides several dozen presets for popular mobile devices including iPhones, iPads, Kindles, Nexus tablets, Samsung Galaxy phones, etc. Choosing one will define appropriate defaults in the following panels.

you can as well customize
- device resolution
- the pixel ratio, i.e. 2 for Apple Retina displays where the real resolution is twice the viewport resolution
- the font-scaling factor
- User Agent

Enabling touch emulation switches the mouse cursor to a chunkier finger-sized shadow:

![image](https://cloud.githubusercontent.com/assets/1814900/4309780/1ff6f3e0-3ea0-11e4-918a-2e3eb39c06e1.png)

#Returning to Browser Mode

To end device emulation, click the Mobile icon again.

# Does my PR still need real device testing?

Chrome’s emulator is useful, but it’s no substitute for interacting with your website or app on a real touch-screen device to evaluate the full user experience.

You should also be aware that the emulator isn’t perfect:

- You may encounter a few quirky bugs
- It’s not real emulation; the page is rendered by Chrome regardless of whether the actual device supports all the features you’re using. if not sure check http://caniuse.com