


# Install Instructions

## AVR Environment

Step by step instructions with Atmel Studio 6 are [here](as6.md).

## Arduino Environment

Install instructions for the Arduino environment.

  1. Install graphics subsystem if required.
    1. "lc": `LiquidCrystal`: Part of Arduino Environment
    1. "u8g": u8g library, http://code.google.com/p/u8glib/
    1. "glcd": glcd library, http://code.google.com/p/glcd-arduino/
    1. "dogm128": dogm128 library, http://code.google.com/p/dogm128/
  1. [Download](http://code.google.com/p/m2tklib/downloads/list) M2TKLIB for the correct subsystem.
  1. Unzip `m2tklib_arduino_..._X.XX.zip` into the "libraries" folder
  1. Start Arduino IDE

### M2tklib support for [SdFat](http://code.google.com/p/sdfatlib/)
Copy "mas\_sdfat.cpp" from
```
addon/mas_sdfat.cpp 
```
to
```
utility/mas_sdfat.cpp
```

### M2tklib support for SD
Copy "mas\_arduino\_sd.cpp" from
```
addon/mas_arduino_sd.cpp 
```
to
```
utility/mas_arduino_sd.cpp
```


# Links

  * [Wiki Start Page](m2tklib.md)
  * [Project Home](http://code.google.com/p/m2tklib/)