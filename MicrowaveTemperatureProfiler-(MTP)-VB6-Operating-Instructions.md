Historically, the MTP ran on the MTP 1U mounted on the airplane, and on the MTP laptop EOL-CHLOE. Both of these computers are old and subject to failure. Therefore, EOL has acquired two new 64 bit Windows10 laptops - eol-ale and eol-atom that run WinXP under VMware. Each laptop has two virtual machines, one configured for real-time use on the aircraft  (called eol-mtp-vm1-control), and one for post-processing on the ground  (called eol-mtp-vm2-processing). The laptops are intended to be exact duplicates so the ground laptop can act as a field-swappable backup for the onboard laptop.

Both laptops are set up for Remote Desktop access. Make sure the VM Firewall is enabled then connect the ethernet cable to the internal network in the lab (see Firewall below). [**Note: As of Aug 2022, these laptops should NOT be connected to the internal network.**]

## Run the MTP in realtime mode
To use the laptops to run the MTP instrument in *realtime mode* using the original VB6 code:
* Plug the MTP faceplate into a power strip and into the MTP instrument. 

* Boot the Windows 10 laptop, and then boot the real-time VM (eol-mtp-vm1-control). 

* After the VM boots, plug the USB cable from the MTP faceplate into the USB port on the MTP laptop. The laptop should ask where you want to mount the new hardware - choose the VM.
  * If it doesn't, or if you are not physically at the computer to re-plug in the USB, you can get the VM to mount the USB by going to Player (in the top nav), selecting removable devices from the dropdown, then *USOPTL4* -> connect. To get the USB to connect back to the Windows 10 laptop, select Player -> removable devices -> *USOPTL48 -> disconnect.
    * This may also be available as an icon (shaped like a purse) on the upper right navigation bar.

* Start and IWG feed.
  * For testing in the lab, there is an IWG emulator script on the Windows10 desktop. Just click on it.
  * Or to use the real IWG feed:
    * Connect the Ethernet cable to the back of the laptop. You will need this to get the IWG1 packet. 
      * For testing in the lab, start the IWG1 transmitting from the ads computer:
        * Login to the ads computer.
        * Go to /home/local/aeros/utils/sndudp_python.
          * Modify sndudp to send an IWG packet string. Modify the ip and port as needed.
        * Run the script.
    * If testing on the aircraft, note that if DSMs are turned off, the IWG packet will have ,, values. This will cause the VB6 code to crash. To avoid this, use the sndudp_python emulator to generate the IWG rather than nimbus.
    * In order to receive the IWG1 packet, the firewall needs to be turned off. See below.

* Make sure the instrument is powered on and the blue connector is attached to the back of the instrument.

![MTP cabling](https://user-images.githubusercontent.com/4854954/200374018-cf88160e-2931-4c64-9899-1c8e5bec5e36.png)
![MTP cabling 2](https://user-images.githubusercontent.com/4854954/200374260-92baf4b4-7c23-4d45-8295-3f8e598e172e.png)

When the VM boots, it will start MTPH_control.exe and MTPbin.exe automatically. If it doesn't, open the "MTP" folder on the desktop and start them both.

* In order to run in realtime mode, you will need to copy RCF files to C:/MTP/RCF/REF. See operating instructions for how to generate these.
  * Under Data/NGV, you will also need to copy the NGYYYYMMDD.REF file from a previous <PROJECT>/<date> dir to the Data/NGV/<PROJECT>/<date> dir for the current project/date you are working with, and rename the date to be correct. The code doesn't actually use this file for anything, but if it's missing, the code won't work.

* Toggle the MTP switch on the front of the MTP faceplate so the instrument will begin scanning.

To add a new project, you will have to get out of realtime mode. To do this, run VBP/Misc/MTPsetup/MTPsetup.exe. Don't forget to turn realtime back on when you are done.

## To use the laptops to process the MTP data
* Boot the MTP laptop, and then boot the realtime VM (eol-mtp-vm1-control)
* Copy the project dir from C:/MTP/Data/NGV to a USB drive (or maybe just the most recent flight?)
* Shut down the realtime VM
* Boot the post-processing VM (eol-mtp-vm2-processing)
* Copy the project/flight dir from the USB to C:/MTP/Data/NGV
* Start MTPbin in immediate mode by going into the MTP folder and clicking MTPbin.vbp
  * The code is in VB6/VBP/Main/MOAP/MTPbin.vbp
* Select flight under “Flight” tab in the lower right window
* In the upper window, in the tabs on the right click **Open RNG**, then **Retrieve**
* When the retrieval completes, you will be able to step forward and back through profiles, or select a specific profile by number using the “Go To Record” box in lower-middle of upper window.

## Firewall
The VMs on the MTP laptops should always have the firewall turned on, per UCAR policy. The firewall should only be turned off when you need to receive an IWG1 packet in the lab or on the airplane. Make sure the laptop is plugged in to the AC router network.
![network Routing](https://user-images.githubusercontent.com/4854954/200374784-bcb7f319-803e-40c6-8a17-7171246b9bc3.png)
* The VMs run COMODO as their firewall. It appears as an icon in the lower right of the VM. Right click the icon, select "Firewall" and then select "Enabled" or "Disabled" as needed.
