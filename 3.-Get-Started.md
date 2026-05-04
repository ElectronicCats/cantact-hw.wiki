# Get Started

## Updating the firmware

To use the tools discussed in the following sections, you must ensure that the CANtact is running the CandleLight firmware. The latest version of the firmware can be downloaded from the original repository: [linklayer/candleLight_fw](https://github.com/linklayer/candleLight_fw/releases/tag/cantact-8b2b2b4). You must download the binary file to the main board.

In general the procedure involves the following steps:

1. Unplug the CANtact’s main board from the PC.

2. Use a cable to temporarily shortcut the boot pins, as shown in the image below. (CANtact_shortBootPins.png).

 <p align="center">
  <img src="https://github.com/user-attachments/assets/ac21b9e9-4766-454a-a4bc-66ade62333f1" height="300" /> CAMBIAR
 </p>

3. While the pins are connected, plug the CANtact into the PC using a USB cable.

4. The CANtact device is now in DFU mode.

5. Execute the dfu-util command to upload the binary to the target.

Now, depending on your PC’s Operating System, you may need to install additional software, so the DFU is recognized and usable.


### Pre-requisites and process for Windows

1. Install the latest version of the [Arduino IDE](https://www.arduino.cc/en/software/#ide) software.

2. Once installed, go to _Tools > Board > Boards Manager_, and install the package for any of the following boards: Portenta H7, Arduino Giga R1 WiFi, Nicla Vision. Since these boards are also based on STM microcontrollers, any of them are useful to install the dfu-util tool.

3. Once installed, you may close the Arduino IDE software.

4. Open the following directory: `C:\Users\<YOUR_USER>\AppData\Local\Arduino15\packages\arduino\tools\dfu-util`. If there are any additional folders for different dfu-versions, you can get into any of them.

5. Right-click on any blank space of this window, then select _Open in Terminal_.

6. Run the following command `dfu-util -a 0 -d 0483:df11 -s 0x08000000:leave -D “Route_to_the_binary\gsusb_cantact_8b2b2b4.bin`.

7. Wait until the process is complete.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/b9334608-7cce-4522-bced-49e11e99006f" height="350" />
 </p>

### Pre-requisites and process for Linux (Ubuntu)

1. Install the dfu-util tool using the command `sudo apt install dfu-util`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/8389cc01-8cda-42a0-895c-c71c9f6b1c5f" height="400" />
 </p>

2. Verify that the PC recognizes the main board as a DFU device. You can use the command `lsusb`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/df940ba9-2704-4df0-a603-699858211bee" height="400" />
 </p>

3. Run the following command `sudo dfu-util -a 0 -d 0483:df11 -s 0x08000000:leave -D “Route_to_the_binary\gsusb_cantact_8b2b2b4.bin`. and wait until the process is complete.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/3c6469f2-ed22-42a5-9054-a09561ce46e9" height="500" />
 </p>

Once the firmware has been updated, CANtact will be able to work with:

The SocketCAN app (for Linux systems)

The CANtact CLI (for all systems).

> **Note:**
> Linux systems require permissions to allow the CANtact device to communicate with the computer.

### Configuring permissions on Linux

By default, root privileges are required to interact with the CANtact device. To allow other users to access the device, follow these steps:

1. Create a cantact rules file using the command `sudo nano /etc/udev/rules.d/99-cantact.rules`

2. A new screen will appear in the terminal. Paste the following contents: `SUBSYSTEM=="usb", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="6070", MODE="0666"`

 <p align="center">
  <img src="https://github.com/user-attachments/assets/86872ce9-0d2e-4d89-9630-0fe1e2f80482" height="400" />
 </p>

3. Write and save the contents by pressing _Ctrl + O_.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/119828ed-7bd2-4563-bfd3-1d34a04a1958" height="400" />
 </p>
 <p align="center">
  <img src="https://github.com/user-attachments/assets/30462e9c-f28d-4ff0-ade7-6835c1b54f2b" height="400" />
 </p>

4. Press _Ctrl + X_ to exit the text editor.

5. Reload the udev rules using the command `sudo udevadm control –reload-rules && sudo udevadm trigger`.

## CANtact CLI Tool

The CANtact Command Line Interface (CLI) is a cross-platform tool with basic CAN functionality. CANtact CLI can be used to send and receive frames on Windows, macOS, and Linux.

To install the CANtact CLI, follow these steps.

1. Install [rustup](https://rustup.rs/).

 <p align="center">
  <img src="https://github.com/user-attachments/assets/d7017b2c-a203-4da9-9bcf-c015db92b8e9" height="400" />
 </p>
 <p align="center">
  <img src="https://github.com/user-attachments/assets/37c093a0-a8c1-401a-937f-3985f4feff30" height="400" />
 </p>
 <p align="center">
  <img src="https://github.com/user-attachments/assets/e01b603f-1a45-4331-94ff-5e4c43eab004" height="420" />
 </p>
 <p align="center">
  <img src="https://github.com/user-attachments/assets/7b5b27af-f009-476a-b6c2-47ef7659cb5c" height="420" />
 </p>

2. Clone the [vcpkg](https://github.com/microsoft/vcpkg) repository in your local area. Use the `C:\` directory to store the folder.

3. Go to the route `C:\vcpkg-master` and open a terminal from there.

4. Run the command `.\bootstrap-vcpkg.bat`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/a9565a8a-fc8c-45b1-ae0a-77713c714e18" height="420" />
 </p>

5. On Windows, search for the “Edit the system environment variables”. A pop-up window will open.

6. Click on “Environment Variables”. A pop-up window will open. 

 <p align="center">
  <img src="https://github.com/user-attachments/assets/fe941a26-39e3-42b9-85ed-1b396da506c4" height="400" />
 </p>

7. On User Variables, create two new variables. You can assign a descriptive name. For the first one you can use the name “VCPKG_ROOT”, and the value must be the same directory where the folder was saved: `C:\vcpkg-master`. For the second one, let us use the name “VCPKG_DEFAULT_TRIPLET”, and the value must be `x64-windows-static-md`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/2359a43b-049c-40ab-9a3e-7d3f2f111616" height="200" />
 </p>

8. Save and confirm that the variables appear under _User Variables_.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/48d7c58f-4d4d-413a-a03e-872403c0084f" height="400" />
 </p>

9. Keep on the route `C:\vcpkg-master` and install `libusb`using the command `.\vcpkg.exe install libusb:x64-windows-static-md`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/2fa9627e-740a-4b8b-8043-1460779acb43" height="400" />
 </p>
 <p align="center">
  <img src="https://github.com/user-attachments/assets/b280a4a2-71a0-4846-8172-99d07f5a1716" height="400" />
 </p>

10. Create a new folder for _cargo_ in the `C:\` directory.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/ceaf9003-451f-48f8-a014-9fc2533ebb4f" height="200" />
 </p>

11. Create a new variable in the Environment variables, in the User Variables. Assign a name you can recognize for _cargo_.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/4fe915fa-f9f8-443f-81b5-6e15094a081f" height="400" />
 </p>

12.  Once runstup and libusb have been installed, open a new terminal and run the command `cargo install cantact`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/2ac7a0e5-af8e-4292-918f-b43719f7d12b" height="400" />
 </p>

13. Verify the installation using the command `can –version`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/709f2f11-46f1-4a4c-8993-5c20bb59c032" height="300" />
 </p>

14. Use the command `can –help` to verify the available commands.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/994cbba3-84bf-419d-a859-03ff7e9ae954" height="300" />
 </p>

### CANtact CLI commands

These are the available commands for this tool:

- **cfg:** This command will help you configure the device before starting the sniffing. You can select the channel, set the bitrate, enable or disable a channel, monitor a channel, enable or disable CAN-FD mode, among others. To see the available options type `can cfg –help` in the terminal.

- **dump**: Use this command to receive and display CAN frames. You will be able to select the channel to dump and apply filters for id and mask, so you can read specific information from specific devices. To see the available options type `can dump  –help` in the terminal.

- **help**: Shows a help menu for any option you have questions about.To see the available options type `can help` in the terminal.

- **send**: Send a single CAN frame. You can select the channel to transmit on, use a CAN identifier to transmit and write the CAN frame. To see the available options type `can send –help` in the terminal.

## SocketCAN Tool

SocketCAN is a software tool that works out-of-the-box in Linux systems. CANtact can be connected to a PC running a Linux distribution (Ubuntu or Debian) and the CAN interfaces will appear. 

To use SocketCAN you must install the can utils package using the command `sudo apt-get install can-utils`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/0c8004ff-e148-40a9-a5fb-b50386b89967" height="370" />
 </p>

### SocketCAN utilities

The _candleLight_ firmware running on the CANtact provides the device with the facility to be recognized by Linux systems as a network interface, instead of a serial device. Hence, the best way to confirm if the computer recognizes CANtac is by executing the command `ip link show`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/5cfbd28a-f2ff-4c97-b08f-20abc46759a4" height="400" />
 </p>

You may see a _can_ device and the channel. In this case, the fourth element in the list is _can0_.

**Hardware Devices**

A hardware device is required to connect to a real CAN bus. When using hardware SocketCAN devices, each hardware CAN channel is given a number based on the order which the devices were connected in. The first device's first channel will be _can0_.

To set up a hardware device use the command `sudo ip link set <can_channel_> type can bitrate <bitrate>`, and then `sudo ip link set up can0`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/3b90ab81-7ff4-49f5-8fd5-5aa1e32abb9f" height="400" />
 </p>

**Virtual Devices**

Virtual CAN devices, or vcan devices, can be used to simulate a CAN bus without any hardware. This is useful for simulation, testing, and bridging. It also lets you try out can-utils without having an actual CAN device.

To create a virtual can device use the command `sudo ip link add name <vcan_channel_> type vcan`, and then `sudo ip link set up vcan0`.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/eb1a5ea3-16cd-4ebb-b543-501d4bea3d6a" height="400" />
 </p>

### SocketCAN commands

- **candump:** dumps CAN bus traffic on a specified CAN bus device. To see the available options type `candump` in the terminal.

- **cansend:** sends a single CAN-frame on the bus using the specified identifier and data bytes via CAN_RAW sockets. To see the available options type `cansend` in the terminal.

- **cangen:** generates random CAN data, which can be useful for testing. To see the available options type `cangen` in the terminal.

- **cansniffer:** displays frames that are currently on the bus, but filters out frames with data that is not changing. To see the available options type `cansniffer` in the terminal.
