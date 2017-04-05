## Tools

* Soldering Iron & Solder - I use 60/40 0.032” rosin core solder and an [AOYUE 936 Soldering Station](http://www.amazon.com/gp/product/B000VINMRO/ref=as_li_ss_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B000VINMRO&linkCode=as2&tag=httpcapnbrnet-20). Surprisingly good-for-the-price soldering stations can be found on eBay for ~$30 (search: 937D Soldering) and will work fine.
* Genuine [Xuron 170 flush cutters](https://www.amazon.com/gp/product/B000IBSFAI/ref=as_li_ss_tl?ie=UTF8&psc=1&linkCode=ll1&tag=httpcapnbrnet-20&linkId=ef9c999ff77826d504b1223660ae0901) or any [Diagonal wire cuttters](https://www.amazon.com/dp/B0002BBZ4M/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B0002BBZ4M&adid=1H33ADCNJ0HZ81ZGTBCX&) for cutting part leads
* A computer with an SD card reader
* OPTIONAL: Small [Needle nose pliers](https://www.amazon.com/dp/B004UNFPZS/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B004UNFPZS&adid=1NE6M88FKG6Z48WWHK7C&)

## Parts

[![PartsList](http://i.imgur.com/XXC49A2l.png)](http://imgur.com/XXC49A2)

* Everything from the two Mouser projects [Base](http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=73e9cd6ae8) and [LCD/Button](http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=cbae2eb456) *$58*
* A set of HeaterMeter v4.3 PCBs - see below *$19*
* [12V 1A](http://www.amazon.com/s/ref=as_li_ss_tl?_encoding=UTF8&camp=1789&creative=390957&field-keywords=12v%20regulated%202.1mm&linkCode=ur2&rh=n%3A172282%2Ck%3A12v%20regulated%202.1mm&tag=httpcapnbrnet-20&url=search-alias%3Delectronics&linkId=DIH3GSYISX224HCY) (or greater) power adapter with 2.1mm barrel jack (tip positive) 
* [[HeaterMeter Probes]] minimum 1, up to 4 *$10-15 ea*
* [RaspberryPi](http://www.raspberrypi.org/)
  * Zero (no Ethernet, needs USB adapter for wifi) *$5* if you can find one.
  * Model A+ (no Ethernet) *$25*, or more accurately [closer to $33](https://www.amazon.com/Raspberry-PI-Model-A-256M/dp/B01CEATZTU/ref=as_li_ss_tl?ie=UTF8&qid=1468272135&sr=8-3&keywords=raspberry+pi+model+A+&linkCode=ll1&tag=httpcapnbrnet-20&linkId=5ebd85b16637b4d81ce0d1655085843b) shipped
  * Model B+ (with Wired Ethernet) *$35*, usually [closer to $50](https://www.amazon.com/Raspberry-Pi-Model-512MB-Computer/dp/B00LPESRUK/ref=as_li_ss_tl?ie=UTF8&qid=1468272173&sr=8-3&keywords=raspberry+pi+model+B+&linkCode=ll1&tag=httpcapnbrnet-20&linkId=54cf30462d1129ff09dcf5a3b40b00e3) shipped
  * Model 2 B (with Ethernet, Supported only by the [snapshot firmware](http://heatermeter.com/devel/snapshots/bcm2708/) ) [$38 shipped](http://amzn.to/2oIbvgY) 
  * Model 3 B (Wifi/Ethernet Supported only by the [snapshot firmware](http://heatermeter.com/devel/snapshots/bcm2708/) ) [$39 shipped](http://amzn.to/2nK4JGN)
  * Model Zero W (with Wifi, Supported only by the [snapshot firmware](http://heatermeter.com/devel/snapshots/bcm2708/) ) *$10*
* Micro sized SD card (not miniSD or full sized) 128MB or larger ([Raspberry Pi SD Compatibility](http://www.raspberry-pi.co.uk/2012/06/07/compatible-sd-cards/))
* A [[supported WiFi Adapter|Wireless Adapters]] (Pi 3 and Zero W include built-in adapters)
* Phone or Ethernet cable you won't mind cutting an end off of
* Some sort of fan-attaching mechanism for your grill
* Some sort of enclosure

## HeaterMeter PCB

There are two circuit boards (PCBs) needed to assemble the full HeaterMeter which can be sourced from your choice of locations. These can be obtained either by finding someone who has extra (they're usually ordered in 3s and you probably only need one) or by ordering your own set. To order your own set, use any online PCB fab service which supports gerber files. [OSH Park](http://oshpark.com/) is the preferred online service for the U.S., due to their quick turnaround, impeccable output, friendly service, and reasonable prices. Just upload the "dorkbot" zip file to their service and pay them. You'll have boards in your hands in about two weeks.

* OSH Park [Base](https://www.oshpark.com/shared_projects/l5aBL3Ai)

![Base Render](http://heatermeter.com/devel/pcb/hm-4.3/render-base.jpg)
* OSH Park [LCD/Button](https://www.oshpark.com/shared_projects/c29pZaTC)

![LCD Render](http://heatermeter.com/devel/pcb/hm-4.3/render-lcd.jpg)
* Schematic Image [Base](http://heatermeter.com/devel/pcb/hm-4.3/HeaterMeterPi.png) and [Button/LCD](http://heatermeter.com/devel/pcb/hm-4.3/HeaterMeterLCD.png)
* EAGLE 6 [schematics and boards](http://heatermeter.com/devel/pcb/hm-4.3/)
* DorkBot/OSH Park [cam job](http://heatermeter.com/devel/pcb/hm-4.3/DorkbotBry.cam) or cam output [Base](http://heatermeter.com/devel/pcb/hm-4.3/HeaterMeterPi-433-dorkbot.zip) and [LCD/Button](http://heatermeter.com/devel/pcb/hm-4.3/HeaterMeterLCD-433-dorkbot.zip). Use cam output if you just want a board made with no modifications.
* Individual PCBs can be ordered from the Official HeaterMeter Store for both [Thermocouple/Thermistor](https://store.heatermeter.com/products/heatermeter-v4-3-thermocouple-pcb-set) or [Four Thermistor](https://store.heatermeter.com/products/heatermeter-v4-3-circuit-board-set-only)

## Assembly

Due to the modular nature of the parts, the build instructions are separated into multiple steps. All photos are available in the [HeaterMeter v4.3 Assembly](https://goo.gl/photos/jB96iHz6Nihtjcvb8) album.

1. Thermocouple SMD assembly and testing
1. [[HeaterMeter 4.3 Base Board Assembly]]
1. [[HeaterMeter 4.3 LCD/Buttton Board Assembly]]