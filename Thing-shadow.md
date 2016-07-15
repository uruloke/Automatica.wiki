The thing shadow is an service from Amazon in the AWS IoT.

The thing shadow gives the power for storing data in the Amazon cloud when you are working with the IoT from Amazon.

_read more at: [Amazon docs](http://docs.aws.amazon.com/iot/latest/developerguide/iot-thing-shadows.html)_
***

##How it works
The way thing shadow works is by saving some data in the Amazon cloud. but the data has to be formatted as a JSON object. (read more about the format [here](https://github.com/uruloke/Automatica/wiki/Thing-shadow#json-format))

When using the thing shadow there are multiple topics which are updated automatically, by subscribing to the different topics you can get the information which you need.

The different topics are:

* $aws/things/myLightBulb/shadow/update/accepted
* $aws/things/myLightBulb/shadow/update/rejected
* $aws/things/myLightBulb/shadow/update/delta
* $aws/things/myLightBulb/shadow/get/accepted
* $aws/things/myLightBulb/shadow/get/rejected

##JSON format

###Reported
###Desired


##Shadow delta