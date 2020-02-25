This wiki is kinda outdated but i'm updating it. all the steps here are for v1.0, and the current one (now) is v3.0
The setup part isn't that different but there are tons of new features.

Ok
You will need:

* A windows PC with at least Bluetooth 2
* An Android phone associated with the pc
* The latest release of [RemotePresentationManager](https://github.com/adryyyy/RemotePresentationManager/releases/latest)
* A way to send serial bluetooth commands from the phone to the pc (i reccommend using [this app](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=it))

1. Set up a new BLUETOOTH SERIAL PORT on the pc
* Open Bluetooth Settings on the pc
* go to COM ports

![](http://www.collideabq.com/wp-content/uploads/2016/04/BlueToothSettings.png)
* Click on Add...
* Select Incoming
* Click on Ok
* Remember the port name: we are going to use it now
2. Setup RemotePresentationManager
* extract the .zip file
* open the .exe

![](https://i.imgur.com/HxjfPKc.png)
* Select the port set up in the previous section
* click on connect
* **Note that if the program freezes after doing this, you are doing OK. you can now go to the step 3**
3. Finalizing setup
* Open the android app
* go to settings

![](https://i.imgur.com/RubwrYA.png)
* select send
* set the settings as these

![](https://i.imgur.com/6An5vnN.png)
* go back: in the devices list select your pc
* type the password when asked (default is `dbe6a4b729ff`

Now you can go to the [Commands page](https://github.com/adryyyy/RemotePresentationManager/wiki/Commands)

4. (Optional) Setup the program so that runs at startup
* Use the command `STARTUP`. it will do all by itself
(if you want to disable this, go to the autostart folder and delete `RPM.bat`
