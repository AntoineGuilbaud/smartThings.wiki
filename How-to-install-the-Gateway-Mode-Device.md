The Gateway Mode Device will let you control the Neviweb Home/Away modes from Smartthings.

This How-To assumes you already have a working installation of the official Sinope devices and SmartApp, by following the steps here:
[Offical Sinope Installation Guide](https://github.com/sinopetechnologies/smartThings/blob/master/readme.md)

Then you can follow these steps:


### Install the gateway mode device handler.
Log on : smartthings API
* Click on "My Device Handlers"
* Click on "Create New Device Handler"
* Click on "From Code and paste the text from the gateway mode device handler: 
[driver_device_gateway_mode.groovy](https://github.com/AntoineGuilbaud/smartThings/blob/master/driver_device_gateway_mode.groovy)
* Save/publish the file.
### Add the gateway mode device.
* Log on : smartthings API
* Click on "My Devices" and "New Device"
* Add a Sinopé Technologies Inc. Gateway Mode
* Fill "Device Network Id" with random text. This field is mandatory for SmartThings, but it's never used.
### Add the Gateway Mode Device to the Sinope Service Manager SmartApp.
* Using  the Smartthings phone app, under Automation/SmartApps you should already have a Sinopé Technologies Inc. service manager instance.
* Add your new gateway device to the "Devices To Connect" list.

![](https://raw.githubusercontent.com/sinopetechnologies/pictures_readme/master/formSmartApp.png)


