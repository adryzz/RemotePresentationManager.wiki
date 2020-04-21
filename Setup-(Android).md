# Setup (Android)
Since the goal of this program is that it can be controlled by an Android phone via Bluetooth, this wiki page will be **always** up to date
## What you will need
1. An **Android device** with at least **Android 5.0** and **Bluetooth SPP** (Serial Port Profile) **enabled**. Most Android phones meet these requirements so it should not be a problem.

2. A **Windows PC** with **.NET Framework 4.7** installed. This will be our server, and this is the machine **we want to control**. A Windows version below 7 **might** work but i won't provide bugfixes for older Windows versions.

3. A **Bluetooth adapter** for the PC (Yes, built-in adapters work as long as they aren't broken.

      If you don't have one or yours is broken, you can get a dongle for cheap on Amazon or any other store.)

      It is reccommended to use an adapter that supports **at least Bluetooth 2.0**. I debug this program on a 2$ Bluetooth 2.0 dongle from China so You should be good to go.

      Having a newer Bluetooth version (on both the PC and on the Android device) means faster transmission and a more stable connection.

4. [The latest version of RemotePresentationManager](https://github.com/adryzz/RemotePresentationManager/releases/latest) (at the moment of writing it is v4.2.0) It works on both x86 and x64 platforms although it is compiled for x86.

      If you want it compiled specifically for x64, [compile it yourself](https://github.com/adryzz/RemotePresentationManager/wiki/Compiling), the source code is right [here](https://github.com/adryzz/RemotePresentationManager)

[**IMPORTANT NOTICE IF YOU USE AN OLDER VERSION OF ANDROID**](https://github.com/adryzz/RemotePresentationManager/wiki/Android-notice)

 **Same advice goes for Windows versions as well**
## 1 - Setting up the Windows PC
1. Connect the dongle to the PC
2. Open up the Bluetooth settings and pair the Android phone to the PC.
3. Go to "Other bluetooth settings" on Windows 10 (on Win7 and 8 you can find them by right clicking the BT icon)
4. Go to "COM Ports" as shown in this image

![](http://www.collideabq.com/wp-content/uploads/2016/04/BlueToothSettings.png)

5. Click on "Add"
6. Select "Incoming connection"
7. Click "Apply" or "OK"
8. Take note of the COM port name. (COM1, COM2...) We will need it soon!
You're done! This process needs to be done only one time.
# 2 - Setup RemotePresentationManager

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
