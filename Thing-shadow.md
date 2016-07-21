THIS PAGE IS NOT DONE!

The thing shadow is an service from Amazon in the AWS IoT.

The thing shadow gives the power for storing data in the Amazon cloud when you are working with the IoT from Amazon.

_read more at: [Amazon docs](http://docs.aws.amazon.com/iot/latest/developerguide/iot-thing-shadows.html)_
***

##How it works
The way thing shadow works is by saving some data in the Amazon cloud. but the data has to be formatted as a JSON object. (read more about the format [here](https://github.com/uruloke/Automatica/wiki/Thing-shadow#json-format))

When using the thing shadow there are multiple topics which are updated automatically, by subscribing to the different topics you can get the information which you need.

The different topics are

* $aws/things/myLightBulb/shadow/update/accepted
* $aws/things/myLightBulb/shadow/update/rejected
* $aws/things/myLightBulb/shadow/update/delta
* $aws/things/myLightBulb/shadow/get/accepted
* $aws/things/myLightBulb/shadow/get/rejected

In this project we use these topics

* $aws/things/myLightBulb/shadow/update/accepted
* $aws/things/myLightBulb/shadow/update/delta
* $aws/things/myLightBulb/shadow/get/accepted


##JSON format
The shadow needs an JSON array, and this needs some special elements in it.

The JSON array will look like this

```
{
  "desired": {
    "example" : false
  },
  "reported": {
    "example" : true
  }
}
```
This is an simple example on how the array can look like, inside the array we have two elements, the `desired` and the `reported`. These are what the shadow is build around and it uses these two arrays when it broadcast to the different topics on the MQTT connection.

###Reported
The reported part of the array is where you post all the data you wan't to store. <br>
An example would be to post the state of an LED to the reported array. For doing that your array would look like this and post the data to `$aws/things/myLightBulb/shadow/update`
```
{
  "reported": {
    "LED" : true
  }
}
```

This would result in the shadow would update the reported part of the array with the new values.<br>
The shadow does however not delete old values, by this I mean it if there was an value before in the `reported` array called for example `"LED2" : false` then this value would still be there, but the new value we just added would also be there. On the other hand if there was an value before called `"LED" : false`, then this value would have been overwritten.
###Desired


##Shadow delta