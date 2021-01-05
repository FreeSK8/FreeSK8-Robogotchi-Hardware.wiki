The FreeSK8 Robogotchi is updated via bluetooth bootloader. For beta testing purposes, we are utilizing the existing [nRF Connect for Mobile app from Nordic](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile) to handle the firmware updates. 

This guide assumes you already have the FreeSK8 Mobile App installed & have previously successfully connected to & configured your Robogotchi.

> **1. Download & install [nRF Connect](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile) on your mobile device; you'll launch it at a future step.** 

> **2. On the same mobile device, please download the latest signed [Robogotchi Firmware v0.7.0 ZIP Distribution.](https://drive.google.com/file/d/1CyWKtwAo0yNvzCjmv5jj1rNjpE7u1O5k/view?usp=sharing)** (You may need to Right-Click/Options > Save As/Download)

> **3. Launch the FreeSK8 Mobile App & Power on your Robogotchi & connect to it.**

> **4. From the Side Menu, select "Robogotchi FW Update"**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/app-fw-update.png)

> This will place your Robogotchi into DFU Mode where it can be updated wirelessly over BLE.

> **5. Launch the nRF Connect App and it should automatically scan for devices nearby. Find the device named 'FreeSK8-DFU' and press the Connect button.**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/nrf-connect-scan.png)

> **6. This will bring you to a device status screen. Press the 'DFU' button in the upper right.**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/nrf-connect-dfu.png)

> **7. A 'Select File Type' dialog window will pop up, the default selection 'Distribution packet (ZIP)' is correct. Press OK to proceed.**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/dfu-select.png)

> **8. Select the Robogotchi Firmware ZIP file that you downloaded at the start, keep your mobile device close to the Robogotchi during the update, which should take under 30 seconds total. You will see a transfer screen appear with the update status.** 

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/dfu-transfer.png)

> **9. When completed, you will see a notification pop-up & the Robogotchi will reboot. You should hear the startup melody and the Robogotchi will startup & function normally running its updated firmware. If you do not hear the startup melody, power-cycle the Robogotchi and it should restart normally.**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/dfu-transfer-complete.png)

> Upon reconnection to the FreeSK8 Mobile App, you should see the updated firmware version shown for the Robogotchi. 

Hurray, you did it! Gold star!