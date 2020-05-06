# Welcome to the smart-fans wiki!

## Customization

Looking through the application code in services, most of the code seemed to be agnostic to the device information.  Here are the areas that need to be customized for Fans, in the approximate order that they should be addressed.

* **Telemetry** (services/telemetry/lib/index.spec.js) - The device (or simulator) needs to be able to send the fan payload
* **Command** (services/api/command/lib/command.js) - The cloud needs to send requests to the device
* **Events** (event-proxy/lib/index.spec.js and message.spec.js) - Allow events to be sent from the controller to the cloud.
* **Notifications** (notification/lib/alert.spec.js) - Allow alerts to be sent.  

Update the simulator - We will need a fork of sps-tools with updated simulator code.

### Telemetry
Not much to this.  It takes in a message, and adds attributes with temperatures converted and/or times in UTC.
I removed the temp conversion, since we always transmit Celsius.
I'll change these tests to look like controller messages with fans and call it done for now.

### Api/Device
For the most part, the Device API is agnostic about state (at least the tests are). This may be more of a problem when we start looking at the console pages.