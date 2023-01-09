## GUI Release QA Checklist

The OpenBCI GUI is the official tool for getting started with OpenBCI hardware. It is used to validate the signals coming from the device, visualize data, help users learn about OpenBCI hardware and basic signal processing, make recordings, and help users prototype pipelines via the Networking widget.


### System Requirements

Hardware:
* 1.6 GHz or faster processor
* 2 GB of RAM
* 400 MB of hard drive space (minimum)

OpenBCI GUI has been tested on the following platforms:
* OS X 10.8.5 or later
* Windows 8.1 and 10 (64-bit)
* Linux Ubuntu Desktop 18

OpenGL acceleration is required.


### GUI Data Location

**All Console Logs, Recordings, and Settings files are located in the same location on all operating systems:**
* **[Your User Name]/Documents/OpenBCI_GUI/**


### The GUI Control Panel

	When the GUI starts up, it will display the current version. This version will also be displayed in the title bar of the application. The Control Panel class and .pde file is the most exhaustive for this project. This is where we select our options for how we would like to start a session.

Available Data Modes:
* Cyton
* Cyton + WiFi
* Cyton + Daisy
* Cyton + Daisy + WiFi
* Ganglion + BLED112 Dongle
* Ganglion + Native Bluetooth (In Development)
* Ganglion + WiFi
* Playback Mode
    * Only plays back CSV files made by the GUI. BDF files can be played back using EDFBrowser (another application).
* Synthetic Mode
    * 4, 8, and 16 channel modes
* BrainFlow Streaming Board
    * This is an advanced feature. Example: You can connect to a Cyton using a Python script while specifying a streaming board over local IP and a port. Then, you can access the device data from Python as the primary thread, and also receive and visualize data in the GUI as a secondary thread. \


For each Data Source, there is also the option for a BrainFlow Streamer. This allows users to stream data to either a file or over the network, independently of the networking widget. The difference here is that it is formatted to work directly with BrainFlow. By default, we will save data in the same location as GUI CSV data but in the BrainFlow format. This means we are saving data in two formats at the same time.


### GUI Widgets

	The GUI has a Widget framework which allows users to accomplish a variety and combination of tasks. Visit the [GUI Widget Guide](https://docs.openbci.com/Software/OpenBCISoftware/GUIWidgets/) for more information. Also, here is a full list of the Widgets in the GUI. Please note, some widgets can only be accessed depending on the data mode selected.

 \
All GUI Widgets listed in the order of instantiation:
* Time Series
* FFT Plot
* Accelerometer
    * AccelerometerCapableBoard
* Cyton Signal Check
    * BoardCyton
* Playback History
    * DataSourcePlayback
* Ganglion Impedance
    * BoardGanglion
* Focus Widget
* Networking
* Band Power
* Head Plot
* EMG
* Spectrogram
* Pulse Sensor
    * AnalogCapableBoard
* Digital Read
    * DigitalCapableBoard
* Analog Read
    * AnalogCapableBoard
* Packet Loss
    * Board class
* Template Widget


### GUI Console Log
![Screen Shot 2023-01-09 at 9 42 00 AM](https://user-images.githubusercontent.com/25914123/211359194-690d79d2-352f-47cc-b19a-30ed376c2da1.png)


### Third Party Integrations via Networking

Important documents for working with or testing the Networking Widget:
* [​​GUI Widget Guide - Networking](https://docs.openbci.com/Software/OpenBCISoftware/GUIWidgets/#networking)
* [Networking Guide listing all outputs](https://docs.google.com/document/d/e/2PACX-1vR_4DXPTh1nuiOwWKwIZN3NkGP3kRwpP4Hu6fQmy3jRAOaydOuEI1jket6V4V6PG4yIG15H1N7oFfdV/pub)
* [GUI Networking Test Kit](https://github.com/OpenBCI/OpenBCI_GUI/tree/master/Networking-Test-Kit) (Used to validate every data output and mode)

Networking Protocols and use cases:
* Serial
    * This can be used to connect to an Arduino or other device.
* UDP
    * A standard protocol that sends data over a local or remote device.
* OSC
    * Essentially UDP but used more by artists and musicians for programs such as PureData, MaxMSP, Touch Designer, or Resolume..
* LSL or Lab Streaming Layer
    * This is the most complicated streaming protocol. It is used by many labs to sync data from multiple devices.


### Towards QA Testing the OpenBCI GUI

	You should now understand that the number of combinations of features to test is quite daunting. As of GUI 5.1.0, there are no major issues with any individual features that handle data. If you think there is an issue, please [review the open issues on GitHub](https://github.com/OpenBCI/OpenBCI_GUI/issues). If it does not exist, please make a new issue or feature request. \
	Even though there are many options, there are still a few tests that can be done to test the overall stability of crucial functions of the application. **Please understand that issues connecting to a board are usually not related to issues with the GUI. **Example: BOARD_NOT_READY error when trying to connect to a Cyton or Ganglion. This does not mean that the GUI is “crashed” or “broken”. This particular error probably means the board needs to physically be turned off and back on, as it is not listening. _This is the most important concept to understand when QA testing the GUI: hardware issues are not equal to software issues._

In addition to the GUI Console Log file, there are BrainFlow-specific log files which save data related to the connection between the GUI and an OpenBCI Board. You will find this next to the recording files in a given session folder.

Before beginning any tests, please close other resource-heavy applications such as web browsers (aka the 100 tabs you have open in Chrome) or the Arduino IDE serial monitor (this blocks the serial port).** Processing uses mostly the CPU and memory. We need at least 30 frames per second for the GUI to operate properly. This value is displayed in the title bar of the application.**

Finally, please make sure that you have a fully charged battery plugged into your OpenBCI board(s). Also, please use a USB extender to move the Cyton Dongle away from the computer and try to maintain line-of-sight between Cyton and Dongle.


### Basic QA Tests for the OpenBCI GUI


#### Cyton and Cyton + Daisy using Dongle
1. Plug in Cyton Dongle.
2. Leave Cyton Off.
3. Start GUI.
4. Click “Cyton (live)” under Data Source in the System Control Panel.
5. Click “Serial (from Dongle)” under Pick Transfer Protocol.
6. Click “Start Session” or “Auto-Connect.”
7. The GUI will try to Auto-Connect to Cyton.
8. Auto-Connect should fail and show a red message at the bottom of the GUI.
9. Turn the Cyton On.
10. Click “Start Session” or “Auto-Connect.”
11. The GUI will try to Auto-Connect to Cyton.
12. Auto-Connect should be successful and start a new Session.


#### Ganglion using BLED112 Dongle
1. Plug in Ganglion Dongle.
2. Leave Ganglion Off.
3. Start GUI.
4. Click “Ganglion (live)” under Data Source in the System Control Panel.
5. Click “Bluetooth (BLED112 Dongle)” under Pick Transfer Protocol.
6. The GUI Helpers Dependency will attempt to search for a Ganglion using the BLED112 dongle. It will show any visible dongles in the “BLE Devices” panel. No Ganglions should show and there should be no errors when attempting to search.
7. Turn the Ganglion On.
8. The Ganglion should appear in the “BLE Devices” panel. If it does not, plug in the dongle to another USB port and repeat steps 3 through 5. You may need to restart the computer if you are doing advanced testing and the serial port is “stuck”. This can happen sometimes on older Macs.
9. Select the Ganglion in the “BLE Devices” menu list panel.
10. Click “Start Session.”
11. The GUI will try to connect to Ganglion.
12. If successful, the GUI will start a new session.