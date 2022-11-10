The MTP instrument is run from one of two 64 bit Windows10 laptops - eol-ale and eol-atom. The laptops are intended to be exact duplicates so the ground laptop can act as a field-swappable backup for the onboard laptop.

## Run the MTP in realtime mode
To use the laptops to run the MTP instrument in *realtime mode* using the new Python code:
* Plug the MTP faceplate into a power strip and into the MTP instrument. 

* Boot the Windows 10 laptop. 

* Plug the USB cable from the MTP faceplate into the USB port on the MTP laptop.

* Start and IWG feed.
  * For testing in the lab, there is an IWG emulator script on the Windows10 desktop. Just click on it.
  * Or to use the real IWG feed:
    * Connect the Ethernet cable to the back of the laptop. You will need this to get the IWG1 packet. 
      * For testing in the lab, start the IWG1 transmitting from the ads computer:
        * Login to the ads computer.
        * Go to /home/local/aeros/utils/sndudp_python.
          * Modify sndudp to send an IWG packet string. Modify the ip and port as needed.
        * Run the script.
    * If testing on the aircraft, note that if DSMs are turned off, the IWG packet will have ,, values. To avoid this, use the sndudp_python emulator to generate the IWG rather than nimbus.
    * In order to receive the IWG1 packet, the firewall needs to be turned off. See below.

* Make sure the instrument is powered on and the blue connector is attached to the back of the instrument.

![MTP cabling](https://user-images.githubusercontent.com/4854954/200374018-cf88160e-2931-4c64-9899-1c8e5bec5e36.png)
![MTP cabling 2](https://user-images.githubusercontent.com/4854954/200374260-92baf4b4-7c23-4d45-8295-3f8e598e172e.png)

* Start MTPcontrol and MTPviewer using the icons on the Windows10 desktop.

* Set up a project directory. See: https://github.com/NCAR/MTP/blob/master/config/README.md

* Toggle the MTP switch on the front of the MTP faceplate so the instrument will begin scanning.

## Firewall
The VMs on the MTP laptops should always have the firewall turned on, per UCAR policy. The firewall should only be turned off when you need to receive an IWG1 packet in the lab or on the airplane. Make sure the laptop is plugged in to the AC router network.
![network Routing](https://user-images.githubusercontent.com/4854954/200374784-bcb7f319-803e-40c6-8a17-7171246b9bc3.png)
* The VMs run COMODO as their firewall. It appears as an icon in the lower right of the VM. Right click the icon, select "Firewall" and then select "Enabled" or "Disabled" as needed.
