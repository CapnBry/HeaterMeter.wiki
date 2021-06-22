HeaterMeter uses resistive thermistor-based probes due to their availability and the fact that most BBQers already have some sort of meat thermometer. Maverick Industries makes several models of digital thermometers using thermistor probes with 2.5mm mono headphone jack connectors.

Use the [Probe Range Comparison Tool](http://capnbry.net/linkmeter/adctherm/) to compare ranges of the probe types. The standard HeaterMeter build uses 10000 (10k) ohm resist.

## Your Existing Probes

*I have these old probes from my ____, can I just use them?*

If they are from one of the devices listed below, that section should answer your question. If they are from anything else, then **it is likely they will not** or need new coefficients calculated.

Thermistors come in a staggering array of options, so it is unlikely that the exact same model would be used across different manufacturers even if the plug is the same. Adding to the confusion is the fact that at room temperature (25C), many thermistors will read the same temperature. This is due to **one** of their parameters being the same, but thermistors have complex temperature response curves. You can not simply "add 10 degrees" to make one line up with another-- they will only line up at a single temperature.

If you have existing probes, it makes sense to at least try them. I can't think of any way a HeaterMeter could be damaged by using an unknown probe. Do not simply check them at room temperature though, compare them both at room temperature and submerged in boiling water. If they read within 0.5-1.0C at both temperatures, then odds are you're good to go. If one of the two temperatures is wrong, you will need to determine new coefficients for them by obtaining a datasheet from the manufacturer or by doing your own correlation analysis.

## Thermoworks Pro-Series

**Highly Recommended**

Thermoworks Pro-Series probes for their ChefAlarm system work well, and respond faster than ET-72/73 due to their smaller probe tips. Note these are thermistor-based probes, and not the high-precision Thermoworks thermocouple-based design. These probes are well built with better moisture resistance, spring strain relief, and larger temperature range too.
  * Cable length: 47 inches
  * Maximum working temperature: 644F
  * Maximum cable temperature: 700F
  * [Isolated](https://github.com/CapnBry/HeaterMeter/wiki/HeaterMeter-Probes#isolated-vs-non-isolated-probes) probes (not specified but verified in testing, subject to change)
  * **6 month warranty**

![](http://i.imgur.com/eMb3xMK.png)

Recommended HeaterMeter resistance: 10k ohm (standard)

  * **Models all available from [Thermoworks](http://www.thermoworks.com/Handheld-Probes/Probes/Pro-Series?tw=HEATERMETER)**
  * [TX-1001X-OP](http://www.thermoworks.com/TX-1001X-OP?tw=HEATERMETER) 6-inch right angle probe [UK Clone](http://thermometer.co.uk/probes-leads-fittings/1100-chefalarm-penetration-probe.html)
  * [TX-1002X-NP](http://www.thermoworks.com/TX-1002X-NP?tw=HEATERMETER) waterproof needle probe (500F max cable temperature) [UK Clone](http://thermometer.co.uk/probes-leads-fittings/1101-mini-needle-probe-for-chefalarm.html)
  * [TX-1003X-AP](http://www.thermoworks.com/TX-1003X-AP?tw=HEATERMETER) air probe with grate clip [UK Clone](http://thermometer.co.uk/probes-leads-fittings/1186-dot-oven-probe-and-clip.html)
  * [TX-1004X-SP](http://www.thermoworks.com/TX-1004X-SP?tw=HEATERMETER) 4-inch straight probe [UK Clone](http://thermometer.co.uk/probes-leads-fittings/1175-penetration-probe-for-dot-or-chefalarm.html)
  * [TX-1005X-12](http://www.thermoworks.com/TX-1005X-12?tw=HEATERMETER) 12-inch straight probe

## Maverick ET-72/73

Labeled as
 * ET-7
 * ET-72
 * ET-73
 * ET-72/73

**Highly Recommended**

Available in two varieties, both "smoker probe" and "food probe" are the same internally and differ only in that the smoker probe is shorter, straight, and blunt compared to the food probe's pointed tip and 90 degree bend.
 * Standard 3ft length, rated to 410F maximum temperature
 * High Heat 6ft length, rated to 716F maximum temperature although some are only rated to 570F working temperature

![](http://i.imgur.com/S3HMC8E.png)

Recommended HeaterMeter resistance: 10kohm (standard)

 * High Heat Smoker Probe [Amazon](https://www.amazon.com/dp/B008OWZMMW/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B008OWZMMW&adid=1EE7Q885EA7E7N0DT955)
 * Standard Smoker Probe [Maverick](http://www.maverickhousewares.com/parts/et-73-smoker-probe)
 * High Heat Food Probe [Maverick](http://www.maverickhousewares.com/parts/et-7273-high-heat-6ft-food-probe)
 * Standard Food Probe [Amazon](https://www.amazon.com/dp/B00B8NBL2O/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B00B8NBL2O&adid=0NBFHY6JQDTCA1J3XBQ6&) [Maverick](http://www.maverickhousewares.com/parts/et-7-et-72-et-902-probe)

## Maverick ET-732

**Acceptable**

Note how closely this model number resembles the ET-72/73 specification. When run all together as ET-732 they are internally different probes. The 2.5mm connectors on these probes are slightly longer than the ET-72/73 and when inserted into the HeaterMeter jacks, can be pushed in too far and lose their connection. This can be avoided by cutting a 1/16" length of tubing and putting it on the connector, or using a small rubber grommet or washer.

These are also available in both "smoker probe" and "food probe"
  * High Heat 6ft length, rated to 716F maximum temperature. 3ft low heat probes are no longer available.

These probes are also subject to more _mysterious errors_ than the ET-72/73 probes, making the temperatures fluctuate for no apparent reason. The only solution is to ground the probe's braided shielding.

![](http://i.imgur.com/uJYKaAQ.png)

The response curve of these probes bottoms out around room temperature when used with the standard 10kohm HeaterMeter resistance, which causes them to read as "off". To get more usable range, replace the standard 10k resistors (R5, R16, R17, R18) with 22k or even 47k 1% tolerance resistors.

If you already have ET-732 probes, you can use them, but because of the problems listed above, they are not recommended for new purchases.

 * Food Probe [Amazon](https://www.amazon.com/dp/B00684ZYNK/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B00684ZYNK&adid=061W9X7NN6KRC8XK1DXX&) [Maverick](http://maverickhousewares.bigcartel.com/product/et-732-food-probe)
 * Smoker Probe [Amazon](https://www.amazon.com/dp/B006XLWL7K/ref=as_li_ss_til?tag=httpcapnbrnet-20&camp=0&creative=0&linkCode=as4&creativeASIN=B006XLWL7K&adid=18BES922G0WB0PVSCJN0&) [Maverick](http://maverickhousewares.bigcartel.com/product/et-732-smoker-probe)

## Maverick ET-735

**Acceptable**

These probes come with the ET-735 Bluetooth Thermometer. Like the ET-723 probes, the 2.5mm connectors on these probes are slightly longer than the ET-72/73 and when inserted into the HeaterMeter jacks, can be pushed in too far and lose their connection. This can be avoided by cutting a 1/16" length of tubing and putting it on the connector, or using a small rubber grommet or washer.

  * High Heat 3ft length, rated to 716F maximum temperature.

The response curve of these probes bottoms out around room temperature when used with the standard 10kohm HeaterMeter resistance. To get more usable range, replace the standard 10k 1% resistors with 22k or even 47k 1% tolerance resistors.

If you already have ET-735 probes, you can use them, but because of the problems listed above, they are not recommended for new purchases.

* Food Probe [Amazon](https://www.amazon.com/gp/product/B00WGUFITK/ref=as_li_ss_tl?ie=UTF8&psc=1&linkCode=ll1&tag=httpcapnbrnet-20&linkId=ce5328c10f09c6d371481dfd49a2cdf8)

## IKEA Fantast

**Not recommended**

These probes can be used, but they are wired backwards so the PCB mount probe jacks can not be used. They are also subject to the same floating _mysterious errors_ as the ET-732 probes. Their measurement device actually uses the probe resistance to charge and discharge a capacitor and measure how long it takes, then switches polarity and measures again.

 * Rated to 428F maximum temperature

## Thermocouples

Thermocouples have a higher maximum temperature rating, but their low voltage change per degree requires special amplifier circuitry or special purpose thermocouple-reading chips. HeaterMeter hardware v4.2 and above has optional support for a thermocouple pit probe. Any K-type thermocouple is supported, and the HeaterMeter jack is a standard miniature type connector. Thermocouples with spade connectors can be used by clipping them to fit into the jack, although this isn't the most secure of connections.

* [Thermoworks](http://www.thermoworks.com/Handheld-Probes/Probes/Type-K-Thermocouple/General-Purpose?tw=HEATERMETER) -> Probes -> Type K Thermocouple -> General Purpose (or High Heat)
  * [Alligator Clip Thermocouple](http://www.thermoworks.com/8468-22?tw=HEATERMETER)
  * [Washer Thermocouple](http://www.thermoworks.com/PRB-K-440?tw=HEATERMETER) (attach to existing dial thermometer)
  * [Air Temp with Grate Clip Thermocouple](http://www.thermoworks.com/TW-113-442-GC?tw=HEATERMETER)
  * [Crocodile Clip Oven Probe](http://www.thermoworks.com/THS-113-041?tw=HEATERMETER) **NOT RECOMMENDED** the exposed tip is too sensitive to passing heated air currents
* [Auber Instruments](http://www.auberins.com/) -> Temperature Sensors -> Thermocouple Sensors
* [Amazon](http://www.amazon.com/s/?_encoding=UTF8&camp=1789&creative=390957&field-keywords=k%20thermocouple&linkCode=ur2&rh=i%3Aaps%2Ck%3Ak%20thermocouple&sprefix=k%20therm%2Caps%2C202&tag=httpcapnbrnet-20&url=search-alias%3Daps&linkId=A64FD5UPDR7NLWJ7)

### Thermocouple Advantages

* Higher maximum temperature - over 1000C possible (HeaterMeter only reads up to 500C). Best thermistor probe we know of only does 570F (300C).
* Generally more durable than the thermistor probes we use, which are cheap consumer-grade parts. 
* More resistant to moisture (although you should not dunk your exposed thermocouple in water).
* Available in a variety of shapes, wire sheaths, and attachment mechanisms. Clips, through-hole screw in, washer mount, bare, penetration probe, pick what works best for your grill.
* Probes can be cheap, as low as a couple of dollars.

### Thermistor Advantages

* Much less sensitive to electrical noise / not affected by 2.4GHz wifi.
* HeaterMeter hardware is cheaper to implement, no amplifier or special connector required.
* Can use a food probe as a pit probe if the pit probe becomes damaged.

## Isolated vs Non-Isolated Probes

Most probes, both thermistor and thermocouples, are designed for use with battery powered measurement devices and as such can save money in their construction by not having their wiring *isolated* from their wire sheaths (the metal tubes and stainless wire braid). This can cause problems with HeaterMeter because if the metal braid becomes grounded to Earth, some current will choose to flow through that connection rather than back to the HeaterMeter and throws off the temperature readings in the form of noise. Non-isolated probes can cause wildly inaccurate readings, off by even 50 degrees or more, that change randomly. For this reason probes that are **isolated probes are preferred**, however non-isolated probes can be used if great care is taken to keep them from becoming grounded.

To test a probe for isolation, use a multimeter on the continuity setting and test if any of the connectors in the jack have continuity to any part of the probe itself, either the metal braid or the metal probe tip. If the multimeter beeps, the probe is not isolated. This is true for thermistor probes (test both the tip and the ring conductor to all parts of the probe) and thermocouple probes (test both + and - pins/wires to all parts of the probe). "Bare thermocouple" probes are always non-isolated.