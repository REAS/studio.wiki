_Draft 17 January 2016_

### Configure the Computer (OS X 10)

These OS X instructions were adapted from an excellent list from Jan Vantomme ([@vormplus](https://github.com/vormplus)):
http://vormplus.be/blog/article/configuring-mac-os-x-for-interactive-installations

#### Display

Unless otherwise noted in the documentation, each work has a specific pixel resolution. Open the _Displays_ options in System Preferences and ensure the pixel resolution is the same as defined for the work.

#### Disable Screen Saver and Set Desktop

Open _Desktop & Screen Saver_ in System Preferences. In the Desktop settings, select Solid Colors from the Apple folder and select "Solid Gray Pro Ultra Dark". In the Screen Saver settings, set the screen save to "Start After: Never" in the lower-left corner. These settings ensure a clean desktop and avoid a screen saver interrupting the work.

#### Disable Energy Saver

Open _Energy Saver_ in System Preferences. Set the "Computer Sleep" and "Display Sleep" options to "Never" for both the Battery and Power Adapter power options. 

#### Schedule Automatically Start Up and Shut Down

It's recommending that you have the computer shut down each night and start up each morning to give the computer a rest. Select the times based on the desired schedule for the work to be "on" or "off". To implement the schedule, open _Energy Saver_ in System Preferences and click on the "Schedule..." button in the lower-right corner. Define the "Start up or wake" time and click on the pull-down to select "Shut Down" to set the time the computer will power down.

#### Open Software at Start Up

To come...

#### Login Options

To come...

#### Disable Network

To come...

#### Disable Bluetooth

To come...

#### Disable Universal Access

To come...

#### Disable Dashboard

To come...

#### Disable Spotlight

To come...

### Audio

_This is only needed for works that have audio_

Install Supercollider from http://supercollider.github.io/download.html
* Open Supercollider
* Click File -> Open startup file
* Open the “Supercollider_.txt” file for the application
* Paste all text from “Supercollider_.txt” in the startup file, then save 

Install Soundflower from http://soundflower.en.softonic.com/mac/download#downloading
* Open the Sound window in System Preferences and set Soundflower (2 channel) as input and output 
* Make sure the Built-in Output volume of the computer is muted 

![Sound Input](https://github.com/REAS/studio/blob/master/images/installation-os-x-10/reas-install-sound-input.png)
![Sound Output](https://github.com/REAS/studio/blob/master/images/installation-os-x-10/reas-install-sound-output.png)

Be sure to add both the application and Supercollider in the “Automatically Start Your Application” instructions. 

![Login Items](https://github.com/REAS/studio/blob/master/images/installation-os-x-10/reas-install-login.png)

### Troubleshooting Audio 

If sound is not running, check the Supercollider window. If you see this error: 

`input and output sample rates do not match. 44100 != 48000`    
`could not initialize audio.`  
`ERROR: server failed to start `

Open Audio MIDI settings and make sure both Soundflower and Built-in Output are set to 48000.0 Hz. 

![Audio Devices](https://github.com/REAS/studio/blob/master/images/installation-os-x-10/reas-install-audio-devices.png)

To change the volume, do not use the computer’s built-in output volume. Instead, open the Supercollider file and find the line of code that reads: 

`s.volume.volume=10;`

Change the value of 10 to a higher or lower number depending on whether you want the piece to be louder or quieter. After entering a number, highlight only this line and press command+enter. 

![Supercollider Volume](https://github.com/REAS/studio/blob/master/images/installation-os-x-10/reas-install-supercollider-volume.png)