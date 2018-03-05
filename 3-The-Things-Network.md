Here you'll find out how to set up the LoRaWAN backend with [The Things Network](https://www.thethingsnetwork.org/) (TTN) in order to receive and display your data packets that are sent from your PM sensor node. 

## Setting up a new TTN account
If you don't yet have a TTN account, register a new account at [account.thethingsnetwork.org/register](https://account.thethingsnetwork.org/register).

## Setting up your TTN application
Once you're logged in, click on "Applications"

![TTN applications](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN-applications.jpg)

It is up to you whether you want to create a separate application for each sensor device or bundle multiple devices in one application.
If you want to add your device to an existing application that belongs to someone else, you'll have to ask the application owner to add you as a collaborator for that application.

To create a new application, click on "Add application"

![add application](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_add_application.jpg)

## Adding your Device to the TTN application
Your sensor device must be registered as a device in a TTN application.

First navigate to the Tab "Devices".

![Devices](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_devices.jpg)

If your device is not yet listed, you can add a new device by clicking on "Register Device"

![Register Device](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_register_device.jpg)

### Device ID
Enter a device ID without spaces, e.g. "feinstaubsensor-john"

### Device EUI
If you know your Device EUI (a serial number that is hardcoded into the LoraWAN radio module), you can enter it here.
If you don't currently have your Device EUI at hand, just click on the button
![Generate Key](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_random.jpg)
to have TTN generate a key for you. You can change this key at a later time.

### App Key
Skip this field (will be generated)

### App EUI
Skip this field

=> Click on "Register"


## Set Your Device Location (Optional)

If you like you can tell the TTN application where your device is or will be located as well as its altitude.
To do this, go to your Device page and click on "Settings" on the top right.

![Settings](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_device_settings.jpg)


Then on the left navigation bar click on "Location"

![Location](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_device_settings_location.jpg)

To set the location just move the map to your area and click on the map to set the location of your device.
Enter the approx altitude below in meters.

Click Save.

## Enter Device Description

To add a longer human readable description of your device go to your Device page and click on "Settings" on the top right.

![Settings](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_device_settings.jpg) 


In the first input field you can enter your device description. This can be especially helpful when many devices are linked to one application.


## Viewing incoming data
Once your sensor device is up and running and sending data to the TTN network over LoRaWAN you can see the data packets live in the TTN backend.
Open your device page and click on "Data" on the top right.

![Data](https://github.com/iot-basel/ttn-basel-feinstaub/blob/master/wiki/TTN_device_data.jpg)

This page doesn't store any incoming packets, so you have to keep the page open for a while until your device sends another packet to the network. If the packet was successfully received it will show up here just a few seconds after your device sent the LoRa data packet.

...
...

Or if your device is already listed (e.g. because the application owner has already created a device record for you) you can click on your device to see or edit its settings.



