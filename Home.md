# Hello AutoDogFeeder Community!

This document will hold documentation for the current version: AutoDogFeeder 1.0

## About
AutoDogFeeder was created for two purposes:

1. Learn API / Front End Development / IOS App creation through a hands-on project
2. Feeding the dog

**IF YOU ARE NOT USING IT FOR EITHER OF THESE PURPOSES, I CAN'T HELP YOU**

Now that we got that out of the way...

## Setup

To make your own AutoDogFeeder, you will need the following:
* A dog (That which is not a cat... A cat feeder requires COMPLETELY different code)
*

### Raspberry Pi Pico W
AutoDogFeeder has been built to function with MicroPython in conjunction with the Raspberry Pi Pico.

If you are using another microcontroller, just switch over.  Pico W's are only $6. (If you have enough for a cup of coffee... you know the rest)

Begin by configuring your Pico W by following the directions [here](https://projects.raspberrypi.org/en/projects/get-started-pico-w/1) on the official Raspberry Pi page.

Once your Pico is up and running grab the current version of AutoDogFeeder and rename the file "main.py" on the Pico's library system. This will tell the pico to run the given file on startup.

### Library Variables
You will also need to create a variables file that takes the following inputs:

### API Configuration
AutoDogFeeder was written to communicate with a web api. The restAPI was built using SQLite, Uvicorn, and fastAPI.

The documentation for configuring and initiating your own endpoints can be found at the following urls:
* 
* 



## Housekeeping and warnings

1. The time.sleeps are the minimum amount to run correctly on my Pico configuration.  Adjusting these numbers may cause some weird errors to arise.  I would suggest playing with them after you have established a baseline of working sleep periods.
2. This code is not a Fort Knox situation.  Whatever you have running on the Pico have the potential to be viewed by other devices. Do not use passwords including your mother's maiden name, or the last four digits of your SSN!
3. If you have any suggestions, awesome!  Feel free to reach out : 
