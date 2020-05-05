# Welcome to the smart-fans wiki!

## Customization

Looking through the application code in services, most of the code seemed to be agnostic to the device information.  Here are the areas that need to be customized for Fans, in the approximate order that they should be addressed.

* **Telemetry** (services/telemetry/lib/index.spec.js) - The device (or simulator) needs to be able to send the fan payload
* **Command** (services/api/command/lib/command.js) - The cloud needs to send requests to the device
* **Events** (event-proxy/lib/index.spec.js and message.spec.js) - Allow events to be sent from the controller to the cloud.
* **Notifications** (notification/lib/alert.spec.js) - Allow alerts to be sent.  

Update the simulator - We will need a fork of sps-tools with updated simulator code.