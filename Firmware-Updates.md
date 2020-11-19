The FreeSK8 Robogotchi is updated via bluetooth bootloader. For beta testing purposes, we are utilizing the existing [nRF Connect for Mobile app from Nordic](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile) to handle the firmware updates. 

This guide assumes you already have the FreeSK8 Mobile App installed & have previously successfully connected to & configured your Robogotchi.

> **1. Download & install [nRF Connect](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile) on your mobile device, you'll launch it at a further step.**

> **2. Launch the FreeSK8 Mobile App & Power on your Robogotchi & connect to it.**

> **3. From the Side Menu, select "Robogotchi FW Update"**

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/app-fw-update.png)

> This will place your Robogotchi into DFU Mode where it can be updated wirelessly over BLE.

> **4. Launch the nRF Connect App and it should automatically scan for devices nearby. Find the device named 'FreeSK8-DFU' and press the Connect button. **

![](https://github.com/FreeSK8/FreeSK8-Robogotchi-Hardware/blob/main/Docs/firmware-update/nrf-connect-scan.png)