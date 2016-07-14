In this page I will talk about how the Arduino code works and how the Arduino is connected.

There will be schematics drawings for helping building the setup yourself and understanding how it works.
The schematics are made with [Fritzing](http://fritzing.org/home/)

## Schematics

This is a simple schematic for how the setup looks like. The schematic are made with [Fritzing](http://fritzing.org/home/).

The components which have been used are 
* Arduino Yún
* Light sensor ([Only tested with Groove Light sensor v1.1](http://www.seeedstudio.com/wiki/Grove_-_Light_Sensor))
* PIR sensor ([Only tested with PIR Motion Sensor (JST)](https://www.sparkfun.com/products/13285))
* Relay single port

Please be aware that your sensors might connect differently! <br>
Always look at the datasheet of your sensor before hooking it up so you don't destroy the sensor or the Arduino. <br>
For example i my PIR sensor differently wired, mine goes

1. Alarm
2. - (Ground)
3. + (Positive)

Whereas in the schematics it's an PIR sensor that goes

1. - (Ground)
2. Alarm
3. + (Positive)

![Made with Fritzing](https://github.com/uruloke/Automatica/raw/master/Fritzing/automatica_breadboard.png)

## Code
In the code for the project we have two files.

* [`Automatica.ino`](https://github.com/uruloke/Automatica/wiki/_new#automaticaino)
* [`aws_iot_config.h`](https://github.com/uruloke/Automatica/wiki/_new#aws_iot_configh)

The first file is where all the magic happens and the second file is just a configuration file.

### aws_iot_config.h
The config file is fairly simple. In here we save the configuration needed for connecting to Amazon. (learn more [here](https://github.com/aws/aws-iot-device-sdk-arduino-yun/blob/master/README.md))

In this project the `aws_iot_config.h` has been replaced by `aws_iot_config.example.h`, when you have replaced your credentials in `aws_iot_config.example.h`, it should be renamed to `aws_iot_config.h`.

These are the settings we need to adjust so it matches our own settings.

    //===============================================================
    #define AWS_IOT_MQTT_HOST "<CUSTOMER ENDPOINT HERE>"            // your endpoint
    #define AWS_IOT_MQTT_PORT 8883                                  // your port
    #define AWS_IOT_CLIENT_ID	"My_ClientID"			    // your client ID
    #define AWS_IOT_MY_THING_NAME "My_Board"		            // your thing name
    #define AWS_IOT_ROOT_CA_FILENAME "aws-iot-rootCA.crt"           // your root-CA filename
    #define AWS_IOT_CERTIFICATE_FILENAME "cert.pem"                 // your certificate filename
    #define AWS_IOT_PRIVATE_KEY_FILENAME "privkey.pem"              // your private key filename
    //===============================================================

They are really self explanatory, so there is no need to tell what the different variables are. <br>
When you press the `connect a device` button on Amazon IoT when you have selected a Thing, there will be a step by step guide and when you are done with the guide it will give you an copy/paste text to put into the config file.

### Automatica.ino

