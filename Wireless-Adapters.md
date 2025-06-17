## Supported wireless adapters

*rt8192cu chips are required for wifi on Raspberry A/A+*

### Realtek rtl8192cu Tested
* Edimax EW-7811Un 150Mbps Wireless 11n Nano [$8 Amazon](https://www.amazon.com/Edimax-EW-7811Un-Wireless-Adapter-Wizard/dp/B003MTTJOY/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=SL4SHLNCW4FNVOYJ&creativeASIN=B003MTTJOY) NOTE: Newer versions use the rtl8188 chipset and are not compatible
* Airlink AWLL5099 150Mbps Ultra Mini [$10 Amazon](https://www.amazon.com/Airlink-compatible-Wireless-Mini-USB-AWLL5099/dp/B006ZZUK5Y/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=W3FBJEDBKRGP4QOS&creativeASIN=B006ZZUK5Y)
* Rosewill RNX-MiniN2

### Realtek rtl8192cu Assumed
* Bosvision BV-150N 150Mbps Wireless Nano [$9 Amazon](https://www.amazon.com/Bosvision-150Mbps-Wireless-IEEE802-11b-Raspberry/dp/B00IZ31ONG/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=GCU7RLAW746JEYC2&creativeASIN=B00IZ31ONG)
* Bolse 300Mbps Wifi Wireless-N Mini [$14 Amazon](https://www.amazon.com/Bolse%C2%AE-300Mbps-Wireless-N-Micro-Adapter/dp/B00DTZYHX4/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=YJITNG3HK2W75M3U&creativeASIN=B00DTZYHX4)
* TP-LINK TL-WN823N 300Mbps Wireless Mini [$15 Amazon](https://www.amazon.com/TP-LINK-TL-WN823N-Mini-Sized-One-Button-10-4-10-8/dp/B0088TKTY2/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=LR3MF5DDFEJV654E&creativeASIN=B0088TKTY2)
* D-Link DWA-121 150Mbps Wireless Nano [$15 Amazon](https://www.amazon.com/D-Link-Wireless-Network-Adapter-DWA-121/dp/B004P8K2JW/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=TGQ2D73A5W7DEG53&creativeASIN=B004P8K2JW)

### Realtek rtl8192eu
Install the rtl8192eu-firmware package for devices with a rtl8192eu chipset. You can do this by going to System -> Software and entering rtl8192eu in the 'Download and install package' text field.

## LinkMeter v11 and above

### Ralink RT5370 (rt2800usb) Tested

* RIF6 Mini 150Mbps
* WU715N 150Mbps Mini (found on [eBay](http://www.ebay.com/sch/i.html?_trksid=p2050601.m570.l1313.TR0.TRC0.H0.XWU715N&_nkw=WU715N&_sacat=0&_from=R40))
* Panda Ultra Wireless N 150Mbps PAU03 [$11 Amazon](https://www.amazon.com/Panda-Ultra-Wireless-Adapter-150Mbps/dp/B00762YNMG/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=3I46JE4C6DOYRM6F&creativeASIN=B00762YNMG)
* EDUP EP-N8531 Nano 150Mbs [$7 Amazon](https://www.amazon.com/150Mbps-Wireless-Network-Adapter-802-11/dp/B00MO8JL0G/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=XPM2BKET4WQDQOOU&creativeASIN=B00MO8JL0G)
* LOTEKOO CT-29992 150Mbps USB WiFi Adapter [$8 Amazon](https://www.amazon.com/dp/B06Y2HKT75/ref=cm_sw_em_r_mt_dp_U_.ZcsEbXMW6Z6E)

### Ralink RT5370 Sometimes

* Generic "niceEshop" 150Mbps with antenna [$7 Amazon](https://www.amazon.com/niceEshop-Wireless-802-11-Adapter-Antenna/dp/B008IZQCGK/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=TGY2BE5SIP4OMLOQ&creativeASIN=B008IZQCGK) Note that many of these look alike and most will ship from China, some have RT5370 chipset, and if they do not they will not work.

### Ralink RT5370 Assumed

* NONE

## LinkMeter v14 and above

### Broadcom (brcmfmac) Tested

* Raspberry Pi 3 / Zero W integrated wifi module (bcm4334)

## Do not work
* TP-LINK TL-WN725N Wireless N Nano USB Adapter (8188eu does not support cfg80211)
* Panda Mid-Range 150Mbps [$14 Amazon](https://www.amazon.com/Panda-Mid-Range-150Mbps-802-11B-adapter/dp/B004AC0L4Y/ref=as_sl_pc_ss_til?tag=httpcapnbrnet-20&linkCode=w01&linkId=5NHEOM3HCN42SCIW&creativeASIN=B004AC0L4Y) (Fails to connect?)
