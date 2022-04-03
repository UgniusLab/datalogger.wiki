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

Later we check if the first four digits are equal if the fifth number is zero (+) or eight (-). Numbers from six to eleven are measured values so those numbers can be any value. The twelfth digit needs to be in the spectrum of [1,2,3,4,5]. And number thirteen needs to be zero or one.  If one of these numbers is not "right" the function returns "False" and if all the checking points go through the function it returns "True" (this is for the while not data_is_valid()  break).

![paveikslas](https://user-images.githubusercontent.com/101589529/161423935-21995aff-1f0f-40cc-b8ac-a38d5b0ca724.png)

### function save_data()

this function converts data to digital value. Numbers from six to eleven are measurement value. Formula how to convert data:

"(d11+d10*10+d9*100+d8*1000+d7*10000+d6*100000)*10^-d12"

The function takes convert_data and measurement and makes it global. equates measurement to zero. Then a small for loop counts from 10 to 5. With a small math equation program can convert data to a digital number.

“measurement += convert_data[digit]*10**(10 - digit)” == “(d11+ d10*10+ d9*100+ d8 *1000+d7*10000+d6*100000)”.

And  equation:

“measurement *= 10**-(convert_data[11])” == “^-d12”

gives the right position of the point tab. in the end, the function checks if the number “d5” is zero or eight. If it is eight, the function multiplies the measurement by –1.

## While True loop

In this loop, all the rising edges of a button and all the important commands are done.

At the begging of the loop, I ask to take start time < start =timeticks_ms()". (this is for the time delay abolition)

![paveikslas](https://user-images.githubusercontent.com/101589529/161425517-582598e9-4cec-44fc-aa33-47e8054a1a71.png)

these six lines of the code give us a periodic data reading from Mitutoyo.

Next, I define button press and make that it checks if the value of the button is changed. So basically I define the previous state of the button, then I define the state is right now. And after that, I define the rising edge of the button. A rising edge is defined easily. if the A_BP_state right now is true and not the prev value of the button then we detect the rising edge.

## Coding of the transitions

In the section of "coding of states" I define the entrance in different states. For example, if I am in a menu state and I want to go to "Delete" state. If you want to go inside a different state you need to follow three conditions. "current_state == "Menu" and rising_B_BP==True and active_item == 3" and if to leave the state the button B rising edge needs to by "True".

All the states are pretty much the same but the "Run record" state is slightly different. every time there is an entrance "Run record" the state program creates a log file in .csv format and names it by the current year-month-day; hour-minutes. And mounts sd card and creates a file in a sdcard. I defined time then there is the entrance into the state it is prevention to delete lag.

## Coding of states

This state counts the active_item movement in the menu. and gives the boundaries for the movement.

### "Live measurement" state

Then there is an entrance into this state. Oled screen shows measurement, real life time(RTC), and how to exit the program.

![paveikslas](https://user-images.githubusercontent.com/101589529/161430240-f66e983a-7261-41cd-8028-c2f813bda52c.png)


### "Delete" state

Then there is an entrance into this state. The oled screen shows how many file there are in esp32 device memory. It shows how can you delete it and how to exit the state.

![paveikslas](https://user-images.githubusercontent.com/101589529/161430281-234bdb83-54da-430c-be57-e7c4747ba64a.png)

### "Sampling Time"

Then there is an entrance into this state. The OLED screen shows how to exit the state, what is sampling time right now and how to increase the measuring time.

![paveikslas](https://user-images.githubusercontent.com/101589529/161430261-a3a53939-a9e1-4c53-81f7-dadc13ada153.png)

### "Run record"

Then there is an entrance into this state. The OLED screen shows that measurement is saved in memory. It shows how to exit and there are 3 indicating dots, they move if the information is saved.

![paveikslas](https://user-images.githubusercontent.com/101589529/161430316-8d17aca7-c3a1-4c37-ad9e-833e38175c67.png)



At the end of the code, there are few line of code.

  while time.ticks_diff(time.ticks_ms(), start) < 100:

        time.sleep_ms(10) 
these 2 lines gives refresh the loop every 100ms and this means you need to press the button for 100ms that program could detect a rising edge.







