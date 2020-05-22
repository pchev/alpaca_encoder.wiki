# Alpaca Encoder telescope driver

This driver can be use with encoder controller using the Tangent protocol like the Ouranos , AAM or NGC-MAX box.<br/>
It use a floating two stars alignment method based on the article by [Toshimi Taki](https://web.archive.org/web/20180521013949/http://www.geocities.jp/toshimi_taki) in [February 1989 S&T](https://skyandtelescope.org/).

The [Alpaca server](https://ascom-standards.org/Developer/Alpaca.htm) is embedded in this driver, allowing to connect any client application such planetarium using the ASCOM Remote Client on Windows, or by using the internal Alpaca client feature of the application like [HNSKY](https://www.hnsky.org/software.htm) or [Cartes du Ciel](https://www.ap-i.net/skychart/start) on Windows, Linux or macOS.<br/>
The Alpaca Encoder driver itself can run on Windows, Linux (intel or arm) and macOS.<br/> 
Because of the networking capability of the Alpaca protocol you can use different operating system for the driver and client. For example run the driver on Linux in a Raspberry Pi and connect from an application on Windows.

## Using the driver

Please refer to the encoder controller manufacturer information to connect the encoder controller to the computer.<br/>
Then start the program alpaca_encoder. The following window is displayed :

![main screen](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/encoder1.png)


The first time the program is started you need to provide some [configuration information](#config).

After the configuration is complete, click the "Connect button", the light must change to green and the encoder count are displayed at the top of the screen.

Perform the following alignment procedure :

* If you select 90 degree initialization :
  * point the telescope vertically for an altaz mount or parallel to the polar axis for an equatorial mount. It is important to understand that you must not point to the real zenith or pole but to the direction of your mount axis. Use of a fixed graduated circle or a stop piece can be of great help, see also the discussion about the [Z3](#Z3) parameter below.
  * Click the "Init 90°" button.
* If you select 0 degree initialization :
  * point the telescope horizontally for an altaz mount or perpendicular to the polar axis for an equatorial mount. The above note also apply in this case.
  * Click the "Init 0°" button.
* Point the telescope to a star, use a reticle eyepiece and enough power to precisely center the star.
* From the planetarium application, select this star and Sync to the telescope driver.
* Repeat the procedure for a second star. Beware to choice a star with enough difference along the both axis from the first star.

The position of the telescope is now displayed using equatorial and azimuthal coordinates. 

After you move to another position in the sky you can refine the local precision by sending again a Sync for a new star. You are not limited with the number of initialization stars. The program always use the best pair to compute the telescope position.<br/>
The couple of star used for the part of the sky the telescope is actually pointed is marked by a '*'.

The Clear button delete all the stars in the initialization list and return the interface in uninitialized mode.<br/>
A mouse right click in the list allow to delete only one star from the list.

If you send a new Sync at the same encoder position, the new coordinates replace the previous point.

If your encoder controller return status information this can be indicated just below the coordinates.

### Main cause of error

Sometime the position show on the chart is not the one you observe in the telescope, there is many cause of possible error here is a short list:

* Configuration error :
  * Encoder steps number is incorrectly set. You can get this error principally if you gear the encoder. To find the real value, use a full mount rotation with a fixed remote reference to count the exact number.
  * Mount fabrication error is large and not set.
  * Mismatch between azimuthal and equatorial mount.
* The precision for a two stars alignment is dependent of a precise first direction initialization (init at 0 or 90 degree). You can use the Z3 parameter to correct a systematic error. There is however no need for a precise polar alignment or mount leveling.
* Unadapted reference stars, the first two alignment stars must have enough difference along the two axis and be far enough in the sky.
* Also avoid to select an alignment star in the direction of the polar axis, Polaris is good for an azimuthal mount but not for an equatorial.
* Missing encoder count by the controller box, this may occur if you move the mount too rapidly or if the battery is low.
* Misidentification of a reference star.

<a name="config"/>

## Interface configuration

![config screen](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/encoder2.png)

Select the encoder type you use, if your model is not listed consult your documentation to find a compatible model, if you find none select the generic Tangent model.

Set the encoder count for a full rotation for both axis.

The read interval is the amount of time that elapse between two position query to the interface box. Use a smaller value for a smoother cursor movement if your controller box accept higher traffic. Use a higher value to use less computer resource or if your interface box as a limited output rate.

Check the mount type (equatorial or Alt-Az) you use and if you prefer to do the first initialization vertically (90°) or horizontally (0°).

<a name="Z3">

The mount fabrication error angle Z1, Z2, Z3 in degree are the one defined in Taki article :

* Z1 is the amount by which the elevation axis is offset from the perpendicular to the horizontal axis.
* Z2 is the pointing error of the telescope optical axis in the same plane.
* Z3 can be considered a correction to the zero setting of the elevation circle.

Measuring Z1 and Z2 can be a difficult task, but Z3 is of great interest to help to initialize the mount.<br/>
As an example imagine your Dobson mount as a security stop 5 degrees above the horizon to avoid to flip the primary mirror. You can set Z3=5 and do the initialization at 0 degree. To initialize the mount simply put the telescope horizontally to the security stop and click the "Init 0°" button, that's all.<br/>
You can imagine the same if the stop is 15 degrees after the zenith but in this case use the "Init 90°" button.

You need to set the observatory coordinates. This can also be send by the planetarium using the Alpaca interface.

If the program is running unattended on another computer (a RPi without screen) it can be difficult to access the "Init" button to start the alignment.<br/> 
To help with this use you can check the option "Allow unattended initialization". In this case the 0 or 90 initialization is done when you connect from the remote client application. So be sure to place the telescope in the correct initialization position before to connect. When this option is checked it also make the interface to really disconnect from the hardware when you disconnect from the application. If you use the ASCOM Remote Client you must be sure the Connect/Disconnect option is set to Manage Remotely.

In the case of problem with the controller interface you can trace the protocol to a file by checking "Record protocol to a trace file".

## Communication port configuration

![port config](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/encoder3.png)

Select the serial port (COM, tty, or other) where the encoder controller is connected.

Set the  other options (speed, data, parity and stop) according to the manufacturer instructions.

Change the timeout values only if you encounter communication problem and after identifying the problem with the trace file. Do not set the timeout to a value greater than the refresh rate in the preceding screen.

Click the Save Setting button to keep your configuration for the next run.

### Specific Intelliscope instruction

Orion Intelliscope support was added by Gary Carpenter<br>
Intelliscope  procedure is :

1. Set up Port Configuration
   * 9600,8,N,1
   * Timeout 1000 mS
   * Interval Timeout 1000mS
1. Set up encoder configuration
   * Type Intelliscope
   * Steps for Alpha : 9216
   * Steps for Delta : 9216
   * Read Interval : 1000 ( other values may work too )
   * Mount Type : Alt-Az
   * Encoder Init  Angle : 90 
1. Turn on Intelliscope, and press enter at least once.
   * Note 1: You can go through the alignment procedure for the Intelliscope or not, the alignment of this driver is independent of the Intelliscope.
   * Note 2: You must press a key on the Intelliscope once in every 15 mins or it will go to sleep, and you will have to realign! 
1. Press connect and follow the normal vertical initialization and two star alignment.

## Alpaca interface configuration

![alpaca config](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/encoder4.png)

This configure the internal Alpaca server that manage the communication with the client application.

Set the IP address and port the server will listen on. It is best to set the port higher than 10000 to prevent any system restriction on lower values.

You can use the IP of the network interface the client computer is connected on, or one of the following special IP address:

* 0.0.0.0 : Make the server to listen on all the available network interface.
* 127.0.0.1 : Listen only on the internal loop-back interface, no other computer can connect to the server.

You need to restart the program to apply the change because the server is only restarted with the program.

Below you see the server status, it show the port actually in use. Beware this can be different than the configured port if it cannot be used, in this case the reason is show in the log.

Error message are always logged. You can check "Show trace" to see the detail of the communication between the Alpaca client and server. 

## Cartes du Ciel configuration

Cartes du Ciel include a direct Alplaca connection you can use from Windows, Mac or Linux.

In Cartes du Ciel open the menu Setup/General/Telescope, select the ASCOM interface.

Then open the menu Telescope/Connect telescope, select the Alpaca tab, and fill the information to connect to the driver.

![cdc telescope](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/cdc_encoder.png)

Do the encoder initialization as described above, then click the Connect button in the CdC interface. Sync at least two stars to see the telescope cursor moving on the chart.

## ASCOM configuration

To connect a Windows ASCOM application you need to install the [ASCOM platform](https://ascom-standards.org/) version 6.5 or later.

In the ASCOM chooser open the menu Alpaca/Create Alpaca driver. Accept to run this function as administrator.
![cdc telescope](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/ascom1.png)

Give a name for this driver so you can easily recognize it. Click OK.
![cdc telescope](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/ascom2.png)

Click the Properties button to set the driver parameters.
![cdc telescope](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/ascom3.png)

Set the IP address and port the same as in the driver configuration. At the moment Discovery and IP6 is not supported. 
![cdc telescope](https://raw.githubusercontent.com/wiki/pchev/alpaca_encoder/ascom4.png)

Before to connect from the ASCOM application do the encoder initialization as described above, then from the application and sync at least two stars to have the telescope coordinates available to the application.




