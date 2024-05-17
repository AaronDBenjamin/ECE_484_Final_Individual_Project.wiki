# Pinball Flippers and Sound Effects

Video Demo - [https://youtube.com/shorts/J1BSXk4ItAY](https://youtube.com/shorts/J1BSXk4ItAY)

Dependencies: 

    SD.h //interfacing with SD card

    TMRpcm.h //library for playing sounds through the speaker

Material:

    2 X 3D Printed Pinball Flippers.
    2 X JF-0630B 24V solenoids
    2 X SRD-05VDC-SL-C relay
    1 X Arduino Mega
    2 X Sanwa OBSF 24mm Arcade Button
    1 X 3-Watt 8-Ohm-JST-PH2.0 Speaker
    1 X Micro SD card formatted to FAT32
    1 X HiLetgo Micro SD Card Adapter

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

The solenoids used are JF-0630B 24V solenoids.
![IMG_20240516_132148536](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/39216232-bf46-4d6e-ba2c-103d2d017e07)

Solenoids are powered by 24V DC supply through a SRD-05VDC-SL-C relay.
![IMG_20240516_132254126](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/36434f1e-98cc-4c3e-b7fc-ce2b01b8b58c)


"Flipper output" toggles relay with 5V signal.

"Flipper input" is attached to Sanwa OBSF 24mm Arcade Button with 5v power.
![IMG_20240516_132203379](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/c3c87271-6a63-4ef9-8318-6ee285b6c622)
![IMG_20240516_132208084](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/ca685365-bf0d-4bb4-b40f-ad6e543c4a91)

Place a flyback diode In parallel with each solenoid.
![IMG_20240516_132254126C](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/60b5e3d5-d0f2-4caa-b02f-b819ba8003d9)

Speaker is attached to the top of the scoreboard and plays sound effects on game start.

Sounds were to play when points are scored or interactions occurred on playfield but this feature was cut due to time constraints on playfield development.

![IMG_20240516_134137093](https://github.com/AaronDBenjamin/ECE_484_Final_Individual_Project/assets/157989230/0f90f78e-3742-4aaf-9e43-1f5240c03f07)



