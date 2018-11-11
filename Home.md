# Basic requiremens for the temperature sensor

* Prio1: the device shall be modular. It shall be very easy to exchange any component. TBD The plastic case can be initially done using a 3D printer. 
* The temperature/humidity module will act as a slave and send the temperature to the central gateway in the following conditions:
   * on demand- the gateway checks the sensor status by asking for a set of information (UDS like DIDs)
   * on temperature change - request to the gateway to control the heat

* The temperature/humidity software will support startup checks that will verify the microcontroller's and sensor's capability of performing.

## List of materials

CC2540 seems to be perfect for the job. 
How to use it: The CC253x/CC254x User's guide I/O Ports provides the details on configuring the port pins. http://www.ti.com/lit/swru191

Inside the BLE-stack, the USB HostTestRelease and KeyFob examples have a section of the code that configures the pins for inputs from the buttons and outputs for the LEDs. You will have to look at schematic for the USB Dongle found in the zip file to see which port pins are available and then make the appropriate changes to the code.http://www.ti.com/tool/cc2540usb-rd

The USB Dongle can be programmed and debugged using the CCDebugger and the IAR IDE. You can also load the .hex and bin files directly into it using the SmartRF Programmer. The details are found in the User's Guide swru270 http://www.ti.com/lit/ug/swru270c/swru270c.pdf

Changing the Linker file - over the air update of the application software: https://e2e.ti.com/support/wireless-connectivity/bluetooth/f/538/t/332381?cc2541-memory-mapping-in-linker-file

