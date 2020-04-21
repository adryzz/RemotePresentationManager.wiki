# Setup (Android)
Since the goal of this program is that it can be controlled by an Android phone via Bluetooth, this wiki page will be **always** up to date
## What you will need
1. An Android phone with at least **Android 5.0** and **Bluetooth SPP** (Serial Port Profile) **enabled**. Most Android phones meet these requirements so it should not be a problem.

[**IMPORTANT NOTICE IF YOU USE AN OLDER VERSION OF ANDROID**](https://github.com/adryzz/RemotePresentationManager/wiki/Android-notice)

**This software was specifically made to include old versions of Android as well so it _might_ work. I won't provide specific help for those versions.**

2. A Windows PC with **.NET Framework 4.7** installed. This will be our server, and this is the machine **we want to control**. A Windows version below 7 **might** work but i won't provide bugfixes for older Windows versions.









![](http://www.collideabq.com/wp-content/uploads/2016/04/BlueToothSettings.png)
* Click on Add...
* Select Incoming
* Click on Ok
* Remember the port name: we are going to use it now
2. Setup RemotePresentationManager
* extract the .zip file
* open the .exe

Note: this image is outdated and needs to be re-uploaded

![](https://i.imgur.com/HxjfPKc.png)
* Select the port set up in the previous section
* click on connect
* **Note that if the program freezes after doing this, you are doing OK. you can now go to the step 3**
3. Finalizing setup
* Open the android app

* in the devices list select your pc
* type the password when asked (default is `dbe6a4b729ff`)

Now you can go to the [Commands page](https://github.com/adryyyy/RemotePresentationManager/wiki/Commands)

4. (Optional) Setup the program so that runs at startup on the same port where you are connected
* Use the command `STARTUP`. It will do everything by itself
(if you want to disable this, go to the autostart folder and delete `RPM.bat`)
