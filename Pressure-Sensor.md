## Overview

A pressure sensor was attached to the device to detect whether the user is fighting with the device during an interaction. This is accomplished by using a DAQ device from Measurement Computing and a pair of pressure sensors.

## Components

The two components of the device consist of the DAQ device and the pressure sensors that are connected to it for readingss.

DAQ device that were used: [MCC USB-200 Series](https://digilent.com/shop/mcc-usb-200-series-single-gain-multifunction-usb-daq-devices/)

Pressure Sensors used: [Force Sensitive Resistor Thin Film Pressure Sensor](https://www.amazon.com/Sensitive-Resistor-Pressure-Diameter-Resistance-Type/dp/B07MP4RL9Q/ref=sr_1_21?crid=23B3A61VESCE6&dib=eyJ2IjoiMSJ9.8KuS_VHWUajHbFhrviYhKNVrhIbssyTsAws3Wa3_ewcRAWKZfdpGCSR-8Mlm_WZC-Ut-GwvRq9X22bHkopgRQj6gdOvKNNFZA0lo01_7GYyBOn9bUzN-Ndk4HFU-ejWjtGb7-dvcbP8DLlenOWSeaLh3myzE3FzrwT3wJeCX387sCU_E37zWv6K3NQ_cRbUH.uT2FrluzT5_v86p1MC_r9oD7ES9Dqb48NiK8bW4GPko&dib_tag=se&keywords=pressure+sensors&qid=1723475645&sprefix=pressure+sensors%2Caps%2C150&sr=8-21)

## Software

[DAQami](https://digilent.com/shop/software/mcc-software/daqami/): Used for calibration of sensor placements and making sure the device is set up properly.

[Myopro Library](https://github.com/cjcocokrisp/m3x-data-streaming): Used to collect data from the DAQ with the base device.

## Placement

The two sensors are placed so they are making contact with the radius and ulna bones on the forearm. This makes it so if the device is not moving while the user is trying to move there will be more contact on the sensor.

The placement can be seen in this image.
![Pressure sensor placement location.](https://media.discordapp.net/attachments/1195772667148652667/1272582195760070706/image.png?ex=66bb8006&is=66ba2e86&hm=170b0f36f297d332ce6c7db2db0132eef29cd541209514b50464b0f95c9f62d2&=&format=webp&quality=lossless&width=1177&height=662)

It is recommended that you prop up the tricep sensor to help make better contact.
If you would like to see more on the placement check out the [demonstration video](https://www.youtube.com/watch?v=yRiI4b3mBeQ).

## Common Issues

- If the reading is staying at around -3.2 and not responding to input make sure that the wires did not get disconnected while moving.