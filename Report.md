# Pinball Flippers and Sound Effects
Dependencies: SD.h
              TMRpcm.h

For use with Arduino Mega.

Code for operating a two solenoid pinball flipper mechanism with Arduino.
Plays sound from the SD card on startup.

pins(Arduino Mega): 

    Chip select for SD card: digital pin 53
    MOSI for SD card: digital pin 51
    SCK for SD card: digital pin 52
    MISO for SD card: digital pin 50

    Right flipper output: digital pin 2
    Right flipper input: digital pin 10

    Left flipper output: digital pin 2 
    Left flipper input: digital pin 9

    Speaker pin: digital pin 11

Solenoids used are JF-0630B 24V solenoids.

Solenoids are powered by 24V DC supply through a SRD-05VDC-SL-C relay.

"Flipper output" controls relay with 5V signal.
