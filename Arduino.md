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

* [`Automatica.ino`](https://github.com/uruloke/Automatica/wiki/Arduino#automaticaino)
* [`aws_iot_config.h`](https://github.com/uruloke/Automatica/wiki/Arduino#aws_iot_configh)

The first file is where all the magic happens and the second file is just a configuration file.

### [aws_iot_config.h](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/aws_iot_config.example.h)
The config file is fairly simple. In here we save the configuration needed for connecting to Amazon. (learn more [here](https://github.com/aws/aws-iot-device-sdk-arduino-yun/blob/master/README.md))

In this project the `aws_iot_config.h` has been replaced by `aws_iot_config.example.h`, when you have replaced your credentials in `aws_iot_config.example.h`, it should be renamed to `aws_iot_config.h`.

These are the settings we need to adjust so it matches our own settings. can also be found [here](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/aws_iot_config.example.h#L20-L29)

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

### [Automatica.ino](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino)
This is the file where all the code for the Arduino sketch (when saying sketch it refers to the Arduino code as whole) is. This code is sending the data to Amazon IoT and read the data from the sensors connected to the Arduino. <br>
You can find the whole source code [here](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino). <br>

There will be a walkthrough through the whole code of the sketch.



#### Required files
The sketch needs 3 files for working, these 3 files are

    #include <aws_iot_mqtt.h>
    #include "aws_iot_config.h"
    #include <ArduinoJson.h>

* `aws_iot_mqtt.h`
    * The first file `aws_iot_mqtt.h` is the Amazon IoT library which you can download from [here](https://github.com/aws/aws-iot-device-sdk-arduino-yun/blob/master/README.md).
* `aws_iot_config.h`
    * The second file `aws_iot_config.h` is the config file which we covered [before](#aws_iot_configh).
* `ArduinoJson.h`
    * The third file `ArduinoJson.h` is the JSON library needed to create the data format required by the [thing shadow](https://github.com/uruloke/Automatica/wiki/Thing-shadow).



#### [Device pin and configurations](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L29-L40)
In the start of the sketch we have a list of variables which can be configured so it matches how your setup is.

    const int MOTION_PIN = 2;
    const int LIGHTSENSOR_PIN = A0;
    const int RELAY_PIN = 3; 
    const int DELAY = 50;
    int SEND_DATA_TIMER = 1000;
    int MOTION_DETECT_MIN = 10;

They have all been set with a default value, but this might need to be changed so it matches your setup.

* [`MOTION_PIN`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L34)
    * This is the data pin for the motion sensor. It can use an digital port as it measures only `HIGH` and `LOW`.
* [`LIGHTSENSOR_PIN`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L35)
    * This is the data pin for the light sensor. It needs to be on an analog port, as the light sensor measures the amount of light.
* [`RELAY_PIN`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L36)
    * This is the data pin for the relay. The relay's data pin is an `HIGH` `LOW` measurement, therefor and digital port is the best choice for it.
* [`DELAY`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L38)
    * The delay is an measurement in ms which decides the interval the sensors shall read in. So for example when it is 50ms the sensors will read data each 50 ms.
* [`SEND_DATA_TIMER`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L39)
    * This variable is used to define how long it takes before the Arduino shall send data to Amazon. This variable needs to be higher than `DELAY´ and it will be rounded down to the closest `DELAY`. By this we mean if the `SEND_DATA_TIMER` is 999 and the `DELAY` is 50, then the `SEND_DATA_TIMER` will be rounded down to 950.
* [`MOTION_DETECT_MIN`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L40)
    * This is the variable which defines the percentage of motion there should be at minimum detected before it sends there is motion to Amazon. So if the `DELAY` and `SEND_DATA_TIMER` is on default it would mean that there will be 20 readings on the motion sensor before it sends to Amazon. If the value of the `MOTION_DETECT_MIN` then is 50, then 10 of the readings needs to have detected a motion before it says to Amazon that there have been detected a motion. This is done for eliminating false readings and 10 percentage should cover almost all false readings. 



#### [Temporary values](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L42-L49)
In the sketch we have some temporary values, these are made for storing some data from the loop in which we need when sending data to Amazon.

    int lightSensorTemp = 0;
    int motionDetectionTemp = 0;
    int loopCounter = 0;

These default values shall not be tempered with as it will likely result in false data being send to Amazon.

* [`lightSensorTemp`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L47)
    * This value stores the light sensor value on each loop. It will add the current light sensor value to this variable and when it is time for sending data to Amazon it will calculate the average of the light sensor value and send that instead. By doing this we eliminate sudden outburst of light or something blocking the light shortly. 
* [`motionDetectionTemp`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L48)
    * This value ticks one up for each time the motion sensor detects a motion. This is used together with [`MOTION_DETECT_MIN`](#device-pin-and-configurations), and the temporary value is reset each time data is send to Amazon. The reason for storing this value is so we can calculate if a percentage of the time there has been detected some motion. 
* [`loopCounter`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L49)
    * This is fairly simple. This one ticks one up for each round and is reset when data is being send to Amazon. This is only needed for finding out how much time has gone, so we know when it is time to send data to Amazon.

#### [Setup function](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L52-L87)
In the setup function there are some different things going on. Firstly the sensors are pin mode is being set and secondly the connection to Amazon is being made. There is also being calculated some values from the settings.
<br>
<br>
<br>
[These 3 lines](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L53-L55) are defining our 2 sensors and turning off the relay at the start. This is needed as the relay is turned on when it is `LOW` and therefor we start by turning it off by setting it to `HIGH`.

    pinMode(MOTION_PIN, INPUT_PULLUP); //Init the motion sensor as a pullup resistor.
    pinMode(RELAY_PIN, OUTPUT); //Init the relay.
    digitalWrite(RELAY_PIN,HIGH); //Turn off the relay.
<br>
<br>
[This](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L56-L57) is the part which calculates the settings to values needed in the loop.

    SEND_DATA_TIMER /= DELAY; //Translates SEND_DATA_TIMER in ms to number of rounds of delay.
    MOTION_DETECT_MIN = SEND_DATA_TIMER/MOTION_DETECT_MIN; //Translates percentage to rounds.

* [`SEND_DATA_TIMER`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L56)
    * The first line will take the time in milliseconds and convert it into number of rounds. When that number of round is then reached it will send the data to Amazon.
* [`MOTION_DETECT_MIN`](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L57)
    * This will translate the percentage of time the motion sensor has to detect movement into the number of rounds the motion sensor has to detect movement.

<br>
[This part of the code](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L59-L70) makes all the setup to Amazon. It will use the settings from [`aws_iot_config.h`](#aws_iot_configh) for connecting correctly to Amazon.
If any of the setup fails it will be stuck in an infinite loop.

    if((myClient.setup(AWS_IOT_CLIENT_ID)) != 0){
        while(true);
    }
    if((myClient.config(AWS_IOT_MQTT_HOST, AWS_IOT_MQTT_PORT, AWS_IOT_ROOT_CA_PATH, AWS_IOT_PRIVATE_KEY_PATH, AWS_IOT_CERTIFICATE_PATH)) != 0){
        while(true);
    }
    if((myClient.connect()) != 0){
        while(true);
    }
<br>
<br>
The next [part of the code](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L59-L70) is used to connect to the thing shadow. It reads the data from the [config file](#aws_iot_configh) and connects to the shadow of the thing in the config file. After it has connected to the shadow, it will make an listener for the [shadow delta](https://github.com/uruloke/Automatica/wiki/Thing-shadow#shadow-delta). When any data is posted to the shadow delta, it will execute the [delta_callback function](#delta_callback-function). In this part of the code it will also go into an infinite loop if any of them fails.

    if(myClient.shadow_init(AWS_IOT_MY_THING_NAME) !=0){
        while(true);
    }
    if(myClient.shadow_register_delta_func(AWS_IOT_MY_THING_NAME, delta_callback) != 0){
        while(true); 
    }

#### [Delta_callback function](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L89-L115)
The delta callback function is executed each time there is an update to the [thing shadow delta](https://github.com/uruloke/Automatica/wiki/Thing-shadow#shadow-delta). <br>
In this function is will read if the delta says the [desired](https://github.com/uruloke/Automatica/wiki/Thing-shadow#desired) value is not fulfilled for the relay. If the desired value is incorrect, then it will turn on/off the relay and send the new value of the relay to the [reported object](https://github.com/uruloke/Automatica/wiki/Thing-shadow#reported) of the shadow.
<br>
<br>
<br>
The first lines of [code](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L90-L93) is an if-statement, this statement checks if the message is corrupted, and if it is, it cancels the function call.

    if(flag != STATUS_NORMAL) {
        return;
    }
<br>
The next block of [code](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L95-L100) checks if the value for our relay is in the delta array. If it cannot find out relay in the array, it cancels the function call, but if it finds the relay it binds the new state of the relay to a string.

  char JSON_buf[100]; //bufer
  if(myClient.getDeltaValueByKey(src, "Power\"1\"state", JSON_buf, 100) != 0){
    return; 
  }
  String json_received = JSON_buf;

The next block of codes check if the received state is false or true, and accordingly to what the new state of the switch is, it will turn on/off the relay and update the shadow reported state of the relay with the new state we just set. The code is almost identical for on and off, therefor we are just showing the code for 1 of the cases, to see the whole code click [here](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L102-L115).

    if(json_received == "false"){
        digitalWrite(RELAY_PIN,HIGH); //Turn off the relay.
        String json = "{\"state\":{\"reported\":{\"Power\":{\"1\":{\"state\":false}}}}}";
        json.toCharArray(JSON_buf, 100);
        myClient.shadow_update(AWS_IOT_MY_THING_NAME, JSON_buf, strlen(JSON_buf), NULL, 5);
    }

#### [Loop function](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L121-L180)
The loop is separated in two parts. The part which runs on each loop and the part which runs when [`SEND_DATA_TIMER`](#device-pin-and-configurations) is reached.

* [Sensor reading](#sensor-reading)
* [Data sending](#data-sending)

##### [Sensor reading](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L122-L142)
This part of the code will read the values from the sensors on each loop and add those values to their respective [temporary variables](#temporary-values). 
When it is done with updating the temporary values it will tick the loop counter 1 up so the requirements for getting to the [data sending part](#data-sending) can be fulfilled, if that is not fulfilled it will start the loop over.

    if (digitalRead(MOTION_PIN) == LOW) {
        motionDetectionTemp++;
    }
    lightSensorTemp += analogRead(LIGHTSENSOR_PIN);
    loopCounter++;
    delay(DELAY); 
    if (loopCounter < SEND_DATA_TIMER) {
        return;
    }

##### [Data sending](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L144-L179)
If the [`loopCounter`](#temporary-values) is high enough so the [if statement](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L139-L142) is not fulfilled, the code will go into the data sending part. The [`loopCounter`](#temporary-values) is counting 1 up for each loop, and when it hit's the amount needed to satisfy [`SEND_DATA_TIMER`](#device-pin-and-configurations) the processing and sending of the data to Amazon will be executed.
<br>
<br>
<br>
The following [two lines](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L152-L154) are calculating the values which we are sending to Amazon. <br>
The first line calculates if the motion sensor has detected motion more times than the required minimum which are defined by [`MOTION_DETECT_MIN`](#device-pin-and-configurations). <br>
The second line calculates the average light. It does this by simply using the temporary light sensor storage and divice it by the number of readings.

    int motionDetected = motionDetectionTemp >= MOTION_DETECT_MIN; //Check if MOTION_DETECT_MIN is met.
    lightSensorTemp /= SEND_DATA_TIMER; //Calculates the average light over the given SEND_DATA_Timer time.
<br>
The next [following lines](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L156-L164) creates the JSON array with the new reported values which has to be stored in the Amazon. This is also the JSON array there will be posted to Amazon later in the code. When the JSON array has been completed it stores the JSON array in an char array, as the Amazon function for sending data requires it to be an char array. That part is done by these lines of [code](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L166-L168).

    //Creates the JSON object.
    StaticJsonBuffer<100> jsonBuffer;
    JsonObject& root = jsonBuffer.createObject();
    JsonObject& state = root.createNestedObject("state");
    JsonObject& reported = state.createNestedObject("reported");
    JsonObject& lightSensor = reported.createNestedObject("LightSensor");
    JsonObject& motionSensor = reported.createNestedObject("MotionSensor");
    lightSensor.set("Value", lightSensorTemp);
    motionSensor.set("Value", motionDetected);
    //Creates the JSON buffer
    char buffer[root.measureLength() + 1];
    root.printTo(buffer, sizeof(buffer));
<br>
The next [line](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L170-L171) are the code which sends the data to the Amazon shadow. It uses the char array creates before for sending and the Thing name for knowing where to send the data to. 

    myClient.shadow_update(AWS_IOT_MY_THING_NAME, buffer, sizeof(buffer), NULL, 5);
<br>
The following [line](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L173-L174) is the yield function for Amazon. This function empties the Amazon buffer storage and runs all the commands associated with the data received from Amazon IoT. In our case the data which we are receiving is only the delta shadow. So each time the yield command is run, it will check the buffer for any new message from the delta shadow, and if there is a new message it will run the [`delta_callback` function](#delta_callback-function).

    myClient.yield();
<br>
The last [lines of codes](https://github.com/uruloke/Automatica/blob/master/Arduino/Automatica/Automatica.ino#L176-L179) resets all the temporary variables, so the process can repeat with no problems. To read more about what the different temporary variables do, check [here](#temporary-values).

    lightSensorTemp = 0;
    motionDetectionTemp = 0;
    loopCounter = 0;