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




