# Overview

**This is my first attempt at making a quadcopter. Here all all my notes, the associated code is in this repo as well. Use this project at your own discretion.**

## First steps
Quadrocopter pieces can be an expensive investment. Before purchasing them I decided to work with the Rasberry PI in smaller but potentially related projects and build up to more expensive projects. Here I start introducing myself to the Rasberry PI and standard workflows for developing on the system.

### Parts Needed

I immediately realized I needed several new parts for the Rasberry PI.

SD Card (Greater than 8 GB, Class 4)(Purchased 32 GB)
This is used as a hard drive and you will need to install the Rasberry PI OS on it.
Most popular OS found here (http://www.raspbian.org/FrontPage)(Variant of debian).
(Note the newer Rasberry PI models need microUSBs.)
http://www.amazon.com/SanDisk-Flash-Memory-SDSDB-032G-B35-Change/dp/B002G12OBO?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00

Power supply (5V, min 700mA)(micrUSB)
http://www.amazon.com/Kootek-Universal-Charger-Adapter-Raspberry/dp/B00NL7WK2U?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00

Heat sinks (not required except for crazy use; mainly go them because it was cute)
http://www.amazon.com/Addicore-Raspberry-Heatsink-Aluminum-Sinks/dp/B00HPQGTI4?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00

Things to play with; I realized I had no LEDs and such to mess with. Here is a kit that looks like it has a diversity of functionality and comes with a book.
http://www.amazon.com/SunFounder-Project-Raspberry-Extension-7-Segment/dp/B00P2E9W30?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00

Also got a small antistatic mat to work on, just incase.
http://www.amazon.com/Velleman-AS4-11-8-X21-6-Anti-Static/dp/B004XZQ2U0?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o02_s00

All together this was $80 USD.

I did not get an HDMI cord, an ethernet cord, and a SD card reader. I already had these things.


# Quadrocopter

## Parts
* Frame (X shaped and 0.45m in diameter)
* 4 motors
  (Turnigy Brushless motors)
* 4 ESC(electronic speed controller)
  (Hobbyking 30A ESC)
* Battery
  (Turnigy 3S 3300mAh)
* Battery monitor
  (Hobbyking battery monitor 3S)
* Power distribution board (connects your esc to the battery)
  (Hobbyking quadcopter power distribution board)
* Connectors 3.5mm (weld esc and the motors)
* Connectors 4.5mm (distribution board connectors)
* Propellers. (for a frame of 40cm, need 10 length, pitch 4.5)
  (10x4.5 SF props)
* Multiwii (command motors and share power)
  (CRIUS AIO PRO Multiwii)
* Mounting pad (reduce motor vibration)
* Rasberry pi 2B (others work)
* Pi camera
* Wifi key (to connect)
* USB key (to save video)

## References

http://www.instructables.com/id/The-Drone-Pi/

Install raspbian with noobs by following this tutorial: www.raspberrypi.org/help/noobs-setup/