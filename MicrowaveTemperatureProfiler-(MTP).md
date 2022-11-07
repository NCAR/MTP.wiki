Historically, the MTP runs on the MTP 1U mounted on the airplane, and on the MTP laptop EOL-CHLOE. Both of these computers are old and subject to failure. Therefore, EOL has acquired two new 64 bit Windows10 laptops - eol-ale and eol-atom that run WinXP under VMware. Each laptop has two virtual machines, one configured for real-time use on the aircraft  (called eol-mtp-vm1-control), and one for post-processing on the ground  (called eol-mtp-vm2-processing). The laptops are intended to be exact duplicates so the ground laptop can act as a field-swappable backup for the onboard laptop.

Both laptops are set up for Remote Desktop access. Make sure the VM Firewall is enabled then connect the ethernet cable to the internal network in the lab (see Firewall below). [**Note: As of Aug 2022, these laptops should NOT be connected to the internal network.**]

# To use the laptops to run the MTP instrument in realtime mode using the original VB6 code:
* Plug the MTP faceplate into a power strip and into the MTP instrument. 
* Boot the Windows 10 laptop, and then boot the real-time VM (eol-mtp-vm1-control). 
* After the VM boots, plug the USB cable from the MTP faceplate into the USB port on the MTP laptop. The laptop should ask where you want to mount the new hardware - choose the VM.
  * If it doesn't, or if you are not physically at the computer to re-plug in the USB, you can get the VM to mount the USB by going to Player (in the top nav), selecting removable devices from the dropdown, then *USOPTL4* -> connect. To get the USB to connect back to the Windows 10 laptop, select Player -> removable devices -> *USOPTL48 -> disconnect.
    * This may also be available as an icon on the upper right navigation bar.
* Connect the Ethernet cable to the back of the laptop. You will need this to get the IWG1 packet. If testing in the lab, start the IWG1 transmitting from the ads computer:
  * Login to the ads computer. Go to /home/local/aeros/utils/sndudp_python. Modify sndudp to send an IWG packet string. Modify the ip and port as needed. Run the script.
  * In order to receive the IWG1 packet, the firewall needs to be turned off. See below.
  * If testing on the aircraft, note that if DSMs are turned off, the IWG packet will have ,, values. This will cause the VB6 code to crash. To avoid this, use the sndudp_python emulator to generate the IWG rather than nimbus.
* Make sure the instrument is powered on and the blue connector is attached to the back of the instrument.

![MTP cabling](https://user-images.githubusercontent.com/4854954/200374018-cf88160e-2931-4c64-9899-1c8e5bec5e36.png)
