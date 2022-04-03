![paveikslas](https://user-images.githubusercontent.com/101589529/161295058-913a7e05-25a3-4e11-a626-87d5b4f1afb8.png)
##  In this section, I will explain how does the code is programmed.

In the beginning, we are importing modules from esp32.

"from machine import Pin, I2C, Timer, SPI, SoftSPi

import machine

import os

import sdcard

import time

import ssd1306

from dht import DHT11

from pcf8523 import PCF8523"

The next step is to connect I2C, SoftSPI, oled, rtc, define all switches, and connect Mitutoyo with pins.

### SDCard connection.

<<spi=SoftSPI(sck=Pin(5),mosi=Pin(18),miso=Pin(19))
sd=sdcard.SDCard(spi,cs=Pin(33))
vfs=os.VfsFat(sd)>> 

### Oled and  rtc connection

<<i2c = I2C(1, sda=Pin(23), scl=Pin(22))
oled = ssd1306.SSD1306_I2C(128, 32, i2c)
rtc = PCF8523(i2c)>>

### Mitutoyo connection with pins

<<clock_pin = Pin(12, Pin.IN, Pin.PULL_UP)
data_pin = Pin(21, Pin.IN, Pin.PULL_UP)
request_pin = Pin(27, Pin.OPEN_DRAIN, value = 1)>>

###definition of variables

Define menu_items as an array and with  "append" command add different items in the menu. < menu_items.append("Live measurement") >. And define current_state as menu. (current_state is a variable that defines in what menu state we are in. After this,w we define the rest of the variables suck as active_item, shift and etc.

## Functions 

In this code, there are  4 functions all of these functions are used to communicate and process data from the Mitutoyo device. 

So now I explain how does the function work and what do they do communicate together.

![paveikslas](https://user-images.githubusercontent.com/101589529/161423830-82d16678-0df8-4d68-a23d-a43f65caf14a.png)


### functio request()

the function makes data, request_pin, and count as global variables defines data as an array and count as int, then we ask to make pin_value(0).

### function clocl_callback(pin)

Create “clock_callback” - interrupt and connect it to clock_pin and we define a “clock_callback” function. I'm using rising edge as a function caller (falling edge does work properly. It takes data from Mitutoyo twice). Now every time there is a rising edge we call function clock_callback. In function clokc_callback we make data, request_pin, count, as global variables. We use if, and ask if data equals to array to make request_pin.value(1). Later we create a new variable “bit” and give it a value of the data_pin.value() (0 or 1). And append data with bit value (this gives us a binary output). Every time function is proceeded we add one to the count value.

### function data_is_valid()

you can call this function a “Filter” this function takes data and convert_data and checks if the data is good.

What is good data?

First of all, need to check if data length is fifty-two. After that convert binary code to decimal code. We create a "for" loop which takes 13 numbers from data and creates the variable convert_digit and defines it to 0. We add another “for” for precarious “for” and we take make a range of 4. So now every time it takes 13 numbers from 52 and from those 13 it takes 4 numbers. 
For example:
It takes binary data:

 "[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0]"

then <  for digit_number in range(13): >  count from 0 to 12 and <for bit_position in range(4):>  count from 0 to 3. With this formula < convert_digit = convert_digit + (data[digit_number*4+bit_position] << bit_position) > out outcome is 

 “15,15,15,15,0,0,0,0,0,0,1,3,0”.

We append convert_data with convert_digit and our outcome is 

[15, 15, 15, 15, 0, 0, 0, 0, 0, 0, 1, 3, 0].

Later we check if the first four digits are equal if the fifth number is zero (+) or eight (-). Numbers from six to eleven are measured values so those numbers can be any value. The twelfth digit needs to be in the spectrum of [1,2,3,4,5]. And number thirteen needs to be zero or one. 

![paveikslas](https://user-images.githubusercontent.com/101589529/161423935-21995aff-1f0f-40cc-b8ac-a38d5b0ca724.png)










