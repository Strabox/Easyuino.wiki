# Easyuino

**Disclaimer!!!: I am not an Electrotechnical Engineer, not even an expert, I'm a simple enthusiastic hobbyist as probably the users of the Easyuino library so my knowledge in electronics is very limited.**

In this wiki, I will try to maintain a set of examples for each supported device with a simple electronic scheme on how to mount the circuit using Arduino Uno and an example of the code using the Easyuino API with common use cases. After the examples are done if my time allows it I will try to write/maintain a more detailed API specification.

## Getting Started

1. Copy the folder *Easyuino/Easyuino* of the repository to the Arduino Libraries folder (usually the destination folder copy to is something like this "C:\Program Files (x86)\Arduino\libraries") 
2. Put *#include <Easyuino.h>* in your sketch file.
3. In the top of the file where you want some of library code put, below the include of step 2, *using Easyuino::Relay* to use for example the relay API.
4. Now you can use the Relay class in your file that offers the API to interact with a relay.

Advice: See the section of [Examples](https://github.com/Strabox/Easyuino/wiki#api-usage-examples) to catch the usage idea easily together with a set of common usages for each sensor/device.

## API Usage Examples

Links for the usage examples per device:

* Relay examples ([Relay](https://github.com/Strabox/Easyuino/wiki/Relay-examples), [Named Relay](https://github.com/Strabox/Easyuino/wiki/Named-Relay-Examples), ...)
* Displays examples ([OLED Lcd](https://github.com/Strabox/Easyuino/wiki/OLED-lcd-examples), [Seven Segments Display](https://github.com/Strabox/Easyuino/wiki/Seven-Segments-Display-examples) , ...)
* Infra-Red Receiver examples ([Simple Infra Red receiver](https://github.com/Strabox/Easyuino/wiki/InfraRedReceiver-examples), ...)
* Leds examples ([RGB led](https://github.com/Strabox/Easyuino/wiki/RGBLed-examples), ...)
* Water Detector examples ([Simple Rain Detector](https://github.com/Strabox/Easyuino/wiki/RainDetector-examples), ...)
* Ultrasonic module ([Ulrasonic as Distance Meter](https://github.com/Strabox/Easyuino/wiki/Distance-Meter-examples) , ...)

Note: These Examples are the same that are in the examples folder of Easyuino library.

## Important Features (Advanced)

### Static Memory Allocation

One of the most important thing in low level programming is efficiency and small memory usage (e.g: Arduino Uno Rev3 has 2KB of SRAM to run the program).

So I decided to use static memory allocation whenever possible to maintain heap fragmentation at bay. Whenever possible I decided to allocate the resources statically and only in special cases use dynamic allocation. This decision limits the API but it is a trade-off to maintain safe programs especially for beginners and at the same time try to use the minimum memory possible. If someone needs more resources can adjust the self-explanatory constants in header files.

### Modular API

Most of Arduinos have a very little ROM memory to store code (e.g: Arduino Uno Rev3 has 28KB available to store code). To reduce the library footprint I made the API modular explained below with a simple example:

```cpp 
Relay simpleRelay();
simpleRelay.doCommonFunction();
//...
RelayAdvanced advancedRelay();
advancedRelay.doCommonFunction();
advancedRelay.doAdvancedFunction();
```

In the example, we can see that the RelayAdvanced can do the same and more than Relay but will have more methods and need more memory. The user only needs to choose the one that offers the minimum functionality it needs.

## API Version System

vMajor.Middle.Minor (e.g: v1.1.2)

The rules for the 3 digit version system are simple and described next:
1. The first version launched was the v1.0.0 (It was a bit incomplete when launched)
2. The Major number is incremented when there are made huge changes in the library or something is changed and breaks the compatibility with previous versions
3. The Middle number is incremented when new functionalities are added (e.g: Relay API supports a new feature)
4. The Minor number is incremented when bugs are fixed or very small and unnoticed changes are made to the library
