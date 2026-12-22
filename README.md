# Multifunctions-server Build Demo (Using PIOARDUINO)

***READ THIS DOCUMENT AT LEAST THREE TIMES BEFORE DOING ANYTHING ELSE***

This test repository/application should build WITHOUT ANY modifications using

* https://randomnerdtutorials.com/vs-code-pioarduino-ide-esp32/
* PIOARDUINO (fork from PlatformIO - ZIP librasy chain is broken !!!)
* Arduino IDE
* Arduino CLI


Test application uses ZIP libraries which PIOARDUINO
* unzip "automagic" during build process

Test applicaion can use also GitHub (or Arduino) repositories for libraries and
* fetch "automagic" during build process into project from Github repositories


Project's application workhorse is from (ZIP) library examples modified file
* src/servers.cpp


Supported devices in this PIOARDUINO example project (select "default_envs" in platformio.ini file)
* ESP32 Dev Module
* XIAO\_ESP32S3


\*\*Used library\*\*                     \*\*Version\*\*

WiFi                             3.3.11

Networking                       3.3.11

LittleFS                         3.3.11

FS                               3.3.11

ESP32\_Multitasking\_Network\_Suite 1.0.7   (ZIP library)

LightweightSTL                   1.0.17  (ZIP library)

ThreadSafeFS                     1.1.0   (ZIP library)

cronDaemon                       1.0.0   (ZIP library, not used in this test suite)

ThreadSafePing                   1.0.9   (ZIP library, not used in this test suite)



* https://github.com/BojanJurca/Multitasking-Http-Ftp-Telnet-Ntp-Smtp-Servers-and-clients-for-ESP32-Arduino-Library
* https://github.com/BojanJurca/Lightweight-Standard-Template-Library-STL-for-Arduino
* https://github.com/BojanJurca/Thread-safe-file-sytem-wrapper-Arduino-library-for-ESP32
* https://github.com/BojanJurca/Cron-Daemon-for-Arduino
* https://github.com/BojanJurca/Thread-safe-ping-Arduino-library-for-ESP32



## STATUS: (2026-05-25)

* Arduino IDE/CLI is verified to build (windows build environment)
* PIOARDUINO build is broken by ZIP library definition incompatibilities (Windows build environment)
* dualcore build select randomly which core run each task
(which make difficult to to implement tight real time controller task run the only task on dedicated core)
* CppCheck is not updated for up to date libraries



## DO NOT !!!

* Do not change or modify project's top directory file ***Multitasking-server.ino*** to contain functions

  * setup()
  * loop()

## PIOARDUINO (fork of PlatformIO)

PIOARDUINO users expected to be familiar to modify project's configuration file ***platformio.ini***

## Extra tools

Repository contain some extra tool files

* ***Makefile***  contain examples to

  * build using Arduino CLI (**all**, default)
  * Arduino build "project cache" delete to force clean rebuild (**fullclean**)
  * copy Arduino tool chain generated project's symbol table "map" file to project's main directory (**map**)
  * generate mixed source code/assembly language absolute listing of build result application (**objdump**)
  * generate symbol table map using own command line options (**nm**)

* ***cppcheck.cppcheck***  CppCheck project file to use external CppCheck tool to inspect project sources. Note: If include directories are properly configured in project file, then CppCheck analyse also library code/header files

## Makefile

Makefile contain now only Windows "Command Prompt" directory path examples. Linux users can modidy paths him/her self. Ideas can find from my **hdrcopy** project.

## Force Clean Build with Arduino IDE/CLI

Arduino build use "internal compile cache", which is difficult to clean for new fresh build from scratch.
There are two methods

* IDE/CLI method

  * switch build target board type
  * execute new verify (do not care ebout possible errors)
  * switch back to original target board
  * execute new verify
* "brutal" cache delete under the hood

  * check sketch directory name (32 hex digit) from Arduino build
  * modify Makefile USER and SKETCH definitions
  * execute from command line **make fullclean**

## CppCheck

Arduino library header and source files for CppCheck analyse's include directories/files can collect using my companion project

* https://github.com/mattihirvonen/hdrcopy

## Library Versions

Library dependency list of build with **PIOARDUINO** in windows environment

* SPI @ 3.3.5
* Wire @ 3.3.5
* ESP32\_Multitasking\_Network\_Suite @ 1.0.7
* ThreadSafeFS @ 1.1.0
* LightweightSTL @ 1.0.17
* ThreadSafePing @ 1.0.9
* cronDaemon @ 1.0.0
* LittleFS @ 3.3.5
* WiFi @ 3.3.5

## Other Notes

**platformio.ini** tricks

* ***-Wno-missing-field-initializers*** required do disable build time warnings from "WiFi" library
* ***-Wno-misleading-indentation*** required do disable build time warnings from "telnetServer" library
