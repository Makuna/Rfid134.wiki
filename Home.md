Please consider donating to the cause.  
[![Donate](https://img.shields.io/badge/paypal-donate-yellow.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AA97KE54UJR4)

For quick questions jump on Gitter and ask away.  
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Makuna/Rfid134?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

# Overview
This library allows your Arduino project to read packets from the RFID WL-134 module.  It supports both hardware serial and software serial.

[Please see the FAQ for common questions and answers](https://github.com/Makuna/Rfid134/wiki/faq).  

## Connecting the Device
The module will only need its TX connected to the RX pin on the Arduino.  Depending on the actual Arduino board and if hardware or software serial is used, the RX pin will change.  
[Arduino reference on hardware serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/)  
[Arduino reference on software serial](https://www.arduino.cc/en/Reference/SoftwareSerial)  

The WL-134 module will also require power.  Make sure that VCC is connected to the proper voltage that your device requires, usually 9v.  The GND must be connected to the Arduino GND so the serial communications will work; but do not interconnect the VCC!

## [Rfid134 object](https://github.com/Makuna/Rfid134/wiki/Rfid134-object)
This object will be used to get the RFID information that is read from the RFID tags.
