## Hardware Assembly

[![Youtube Assembly Video](https://img.youtube.com/vi/J6wyP6Ai5_E/0.jpg)](https://youtu.be/J6wyP6Ai5_E "Youtube Assembly Video")

The HeaterMeter v4.3 LCD Backpack PCB has two sides and components are placed on both. The silkscreen outlines indicate the component footprints where they should placed. As with the base board, the easiest way to assemble the board is to start with the flattest components and work your way to the larger pieces.

### Bottom Side Assembly

The bottom of the LCD board is the side opposite the side with the "HeaterMeter LCD Backpack" text on it, where the majority of the components will be placed.
![LCD Board Bottom](http://heatermeter.com/devel/pcb/hm-4.3/lcd-bottom.png)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
2|  220     |R-US_0204/7     | R12, R15     |
1|  1k      |R-US_0204/7     | R10          |
1|  1k2     |R-US_0204/7     | R8           |
1|  1k8     |R-US_0204/7     | R11          |
1|  3k9     |R-US_0204/7     | R2           |
1|  8k2     |R-US_0204/7     | R9           |

**Step 1** All resistors. The orientation on these does not matter-- either lead can go in either hole, as long as the body of the resistor is on the right side of the board. The placements are sized such that you should be able to fold the leads of the resistor against the body at a right angle and have them just fit into the holes. It is fastest to insert a couple resistors at a time and flip the whole board over, resting the board on the resistors to hold them in place while you solder them and clip the extra leads off. Note: you will not find the R12 mark on the PCB but it is located right above the R10.

[![Step1](https://lh3.googleusercontent.com/-v3O_FkY7WNM/V5915LsIZtI/AAAAAAAAJ3Q/J1vplVbTmCEge7yxLaxjqZQpwGPeZoWTgCCo/s640/DSC02224.JPG)](https://picasaweb.google.com/lh/photo/wyCsxcy3gX4RjZg0HSLsOdMTjNZETYmyPJy0liipFm0?feat=embedwebsite)
***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  0.1u    |C-US025-025X050 | C10          |
1|  74HC595N|74HC595N        | IC3          |
1|  BS170   |BS170           | Q4           |

**Step 2** Start with the Ceramic capacitor. This small yellow blob also has no polarity, so its orientation does not matter. 

Install the 16 pin shift register into its footprint. This part has a notch on one side of them which indicates the direction it needs to be placed which matches the notch on the PCB silkscreen. It is easier to install if the legs of the IC are bent inward by pushing them sideways against the table before inserting. The final BS170 MOSFET can then be installed.

[![Step2](https://lh3.googleusercontent.com/-AHknOoWaql8/V5915YThr0I/AAAAAAAAJ3Q/kf6fT50wqYc-O_VcCjgjN8MGovcii2m-gCCo/s640/DSC02227.JPG)](https://picasaweb.google.com/lh/photo/rUon7r3uX6y8MS-QJZw_FNMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  LCD1M, LCD2M     | 1X5 M    | JP1, JP8|
2|  LCD1F, LCD2F| PINHD-1X5 F   |  JP1, JP8     |

**Step 3** Break off 2x 5-pin segments from the **male pin** header strip. To make an accurate *snap*, grip the pin header with needlenose pliers with exactly 5 pins exposed and bend the plastic pin carrier to break off the required number of pins. These pins should be installed such that the small end of the header is inserted into the bottom side of the board, so the longer pins will extend away from the board. To get these to be soldered straight, **solder only one pin lightly**. Then hold the board in your hand, with your finger on the header and touch the soldering iron to the one pin you've soldered. While the solder is hot, wiggle the pins to get them installed at a perfect right angle to the PCB. Once the pins are properly placed, solder the remaining pins first, and then go back and retouch the first pin to assure a good solder joint.

After installing the male pins on the LCD board, install the two 1x5 **female sockets** on the base board using the same method if not done during the Base Board assembly.

[![Step3](https://lh3.googleusercontent.com/-fXygpajnr_4/V5916FLynVI/AAAAAAAAJ3Q/cXuds-uIFaImmCJ9ZPX7CjS-pwe6GS51gCCo/s640/DSC02231.JPG)](https://picasaweb.google.com/lh/photo/RyMYiA99PM151YZU4yWrMdMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  10k     |POTENTIOMETER   | R6           |

**Step 4** The LCD Contrast potentiometer is unique in that it installs on both sides of the board, by straddling the PCB with its pins. Two pins go on the bottom (side all the components have been placed thus-far) and one on the top.

[![Step4-1](https://lh3.googleusercontent.com/-fDD-VQDFOnw/V5916fZdXEI/AAAAAAAAJ3Q/rq3yA9apbcEK_jKpvTj8mZ2o_oAFS2z0ACCo/s640/DSC02233.JPG)](https://picasaweb.google.com/lh/photo/fg31jcRA3DrGotP6x2cvBNMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

[![Step4-2](https://lh3.googleusercontent.com/-3C4IR5xFWzo/V5916Vuwz9I/AAAAAAAAJ3Q/nys9umVNXIArNrZOKdtjvQsmMmq99zyAACCo/s640/DSC02235.JPG)](https://picasaweb.google.com/lh/photo/75tgyiyEeuaSdJ0L9QHgJtMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  LCD     |NEWHAVENLCD     |  LCD          |
1|  LCD     |PINHD-1X16 M    | J1 |

**Step 5** Prepare the LCD for installation by soldering a 16-pin segment of male pinheader to the LCD. The pins should be inserted with the long ends down into the bottom left set of holes in the NewHaven PCB. After soldering the first pin, be certain the pins are perfectly vertical before soldering the remaining pins.

[![Step5-1](https://lh3.googleusercontent.com/--F7VUs4XJ_A/V591600zM8I/AAAAAAAAJ3Q/bJyGOW-_PCYbec8_XIskZ0ubXdY--g58wCCo/s640/DSC02237.JPG)](https://picasaweb.google.com/lh/photo/FSOakagQZTTrr12DrtaMXdMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

[![Step5-2](https://lh3.googleusercontent.com/-hvTIz9vdKWA/V5916tsgdvI/AAAAAAAAJ3Q/SHxLH1EhcBQNYXoFRZSzItzC8jRpm4ocgCCo/s640/DSC02238.JPG)](https://picasaweb.google.com/lh/photo/cfYptTMMmX8Q75tV_pmS-9MTjNZETYmyPJy0liipFm0?feat=embedwebsite)

After soldering the pins to the LCD itself, solder them to the LCD/Button Board by inserting them from the bottom of the LCD/Button Board up through to the top and solder from this side. In this instance, be certain that the pinheader is flush against the LCD/Button Board before soldering all of the pins. There should be a sandwich looking down from the top (side with the buttons printed on it) which is: the LCD/Button Board, short end of the pin header, the plastic pinheader carrier, the long end of the pin header, and finally the LCD itself with your soldering on either side of this sandwich.

[![Step5-3](https://lh3.googleusercontent.com/-IiF2vxRzz2s/V59162Fz3ZI/AAAAAAAAJ3Q/_UW4TDMfXT8EGYYMLIFvjLAHDDiIBMzMgCCo/s640/DSC02241.JPG)](https://picasaweb.google.com/lh/photo/xKLOdk0PRYLDHvFvg6E3j9MTjNZETYmyPJy0liipFm0?feat=embedwebsite)

[![Step5-4](https://lh3.googleusercontent.com/-JPJSxrnMhtg/V5917NZKPPI/AAAAAAAAJ3Q/MEKK1e-XmFQvSEX0AW5X7Z1ZaH3h_8llACCo/s640/DSC02243.JPG)](https://picasaweb.google.com/lh/photo/wQzpi9GJ0enCgQainxp7tNMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  BUTTONS |TACTILE-12MM    | S1, S2, S3, S4|

**Step 6** Zomg buttons! Install the buttons on the *opposite* side of the board from the rest of the components. The buttons can be two different ways (rotated 180 degrees) so there is no wrong way to do it. Be careful when popping them in to not crimp/crush a leg under a body of the button or it will not lay flat on the board and the case won't close properly.

[![Step6](https://lh3.googleusercontent.com/-DxvKorOh6cM/V5917W_B4pI/AAAAAAAAJ3Q/pT7DUKjmaywqN0KAPQoMSIq1chhbTOpYACCo/s640/DSC02245.JPG)](https://picasaweb.google.com/lh/photo/xiXuCT7WGWzf4aQfVM5l1dMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

***

|Qty|Value     |Device                |Parts|
|---|----------|----------------------|-----|
1|  RED,YEL,GRN |LED3MM      | LED1, LED2, LED3

**Step 7** The LEDs need to not be installed flush against the PCB or else they will be too short to be seen outside the case. The easiest way to install them at the right height is to put them into the PCB on the top side, with the longer led in the hole closest to the + mark on the PCB. Hold them in place and flip the board over and insert it onto your HeaterMeter case and align the LEDs with their holes. Once in place, solder them and clip the excess lead. Because the buttons stick out through the holes of the case, be sure to elevate it so the buttons don't cock the board at a weird angle. This can be done before the previous step to make it easier if you have the case on hand at that time.

[![Step7-1](https://lh3.googleusercontent.com/-zWgJ5kFNfB0/V5917pBitrI/AAAAAAAAJ3Q/QgQukZg2ur4RciV5bLW2GLANS3bREs7GQCCo/s640/DSC02247.JPG)](https://picasaweb.google.com/lh/photo/A0RCEClNd54ND-ATKtO7HtMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

[![Step7-2](https://lh3.googleusercontent.com/-gwL6fw-nqk0/V5917juIbHI/AAAAAAAAJ3Q/ood-yaVmCH40O2PYg0ZsaY_G-vukz-bqACCo/s640/DSC02248.JPG)](https://picasaweb.google.com/lh/photo/IFPXfJq5xpyacUO_jyXmetMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

### Complete

The HeaterMeter LCD/Button Board can now be mated to the Base Board followed by a throwing of confetti. As there is no polarization key on the headers, be careful to not install the LCD/Button Board upside down and that all 5 male pins are engaged in their female sockets on both sides.

[![HeaterMeter Complete Top](https://lh3.googleusercontent.com/-cJwNyBJFvHQ/V59179v0zHI/AAAAAAAAJ3Q/epI0daPViK0jhUoROl4VySnnoZ_oHPFrACCo/s640/DSC02253.JPG)](https://picasaweb.google.com/lh/photo/0YsNuyD9AWgwGrfWdOpmstMTjNZETYmyPJy0liipFm0?feat=embedwebsite)

[![HeaterMeter Complete Bottom](https://lh3.googleusercontent.com/-YCfqdVKZoWo/V5918NTTRfI/AAAAAAAAJ3Q/MxWzXxZBIFYXGDAu1qnn66VItYqTMrfbQCCo/s640/DSC02255.JPG)](https://picasaweb.google.com/lh/photo/XPFo4M6WcIBmUhlslmTzMNMTjNZETYmyPJy0liipFm0?feat=embedwebsite)
