# Welcome to the Solar-Panel-Project wiki

The intended purpose of this project was to design, create and test a Solar Powered USB charger.
The inspiration for the design of this project came from this project:
https://www.instructables.com/id/DIY-Solar-Battery-Charger-1/

The main components I chose to use are:
* A battery charger IC
* A 5V booster
* an SPDT switch to turn charging on and off
* a 1N4007 diode to protect against reverse current
* a 18650 Battery Holder
* a 18650 Battery
* a USB port
* Samsung 5V/2A wireless charger

However, the battery charger and booster are custom made rather than using prebuilt boards. The ICs chosen for this project was somewhat limited as this was a project for a class and it was preferred to keep the parts to Digikey. To avoid going over the Digikey purchase limit, some parts were ordered off of Amazon instead. 

## HARDWARE

### Wireless Charger
Any charger will do, I just had this one hand and decided to use it. 

![Samsung Wireless Charger](https://user-images.githubusercontent.com/49416883/84362935-da03c600-ab82-11ea-9125-677ffdd15ec1.jpg)


[Amazon Link](https://www.amazon.com/Samsung-Certified-Charge-Wireless-Charger/dp/B085T75T3G/ref=sr_1_1_sspa?dchild=1&keywords=Samsung+wireless+charger&qid=1591863912&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFBTTRIRVhGWDg4WTEmZW5jcnlwdGVkSWQ9QTAyNDYyNjYyNEJRR1JPQllIM1RRJmVuY3J5cHRlZEFkSWQ9QTAwMjY0OTMyRjhIWVFNQ0NCTU1aJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==)

### Solar Panel
A 2.5W Solar panel that was supplied to us by our professor. Pretty cheap and common as it is easily found on Amazon. Pretty much made for DIY use.

![Solar Panel](https://user-images.githubusercontent.com/49416883/84362824-b17bcc00-ab82-11ea-9537-8ebd76a6fcc3.jpg)

[Amazon Link](https://www.amazon.com/dp/B00CBT8A14/ref=twister_B082CLN8FM?_encoding=UTF8&psc=1)

### Battery Charger

The battery charger design was based off of the TP4056 Li-Ion Battery Charger IC. However the IC used was the LTC4052 as that was what was available on Digikey. I chose the LTC4052 because it's functional design is very similar to the TP4056 and also features overcurrent protection. Overall it seemed like a very effective battery charger. 

![Circuit for TP4056](https://user-images.githubusercontent.com/49416883/84357507-9e64fe00-ab7a-11ea-8a38-a376921bb7c0.png)

[#### Source for circuit design](https://www.electronicshub.org/tp4056-lithium-ion-battery-charger/#Circuit_Diagram_of_TP4056_Lithium_Ion_Battery_Charger)

[### Datasheet for LTC4052](https://www.analog.com/media/en/technical-documentation/data-sheets/405242f.pdf)

### Voltage Booster

The voltage booster design was based off of the LTC3440 5V boost converter. The LTC3440 is a highly efficient DC to DC converter and provides up to 96% efficiency and up to 600mA of output current. Overall a very good voltage booster. The LTC3440 was available on Digkey so we were able to actually use this one.

![Circuit for LTC3440](https://user-images.githubusercontent.com/49416883/84357430-7fff0280-ab7a-11ea-9129-4271ce384d5c.png)

[### Source for circuit design](http://www.circuitstoday.com/5v-boost-converter)

[### Datasheet for LTC3440](https://www.analog.com/media/en/technical-documentation/data-sheets/3440fd.pdf)

## Designing
I followed the circuit designs I showcased earlier for my battery charger and voltage booster. The simple path I designed can be seen in the block diagram below:

![BD for Solar Panel Proj](https://user-images.githubusercontent.com/49416883/84363872-2f8ca280-ab84-11ea-90f4-2f381a409dec.png)

I made a mistake however with my design of the schematic. I somehow forgot to add in a second USB port to add another charging option for the device aside from the solar panel. 

### Schematic of the Circuit

![Power Project Schematic SS](https://user-images.githubusercontent.com/49416883/84360072-619b0600-ab7e-11ea-8334-1866cad9dab6.png)

### PCB Layout of the Circuit

![Power Project PCB SS](https://user-images.githubusercontent.com/49416883/84360114-75466c80-ab7e-11ea-938f-cab2077bd358.png)


## Assembly
Once all my parts that were ordered by our professor arrived I was able to start building right away even though my parts from Amazon got delayed. The resistors, capacitors, inductors and ICs were picked and placed, and then baked within a soldering oven. Any through hole parts were just hand soldered after the PCB was done baking. I then soldered wires from the solar panel to the PCB and just plugged in the wireless charger. 

When the parts I ordered from Amazon got delayed and when they did arrive, they didn't include the battery I needed which was a 18650 Battery that I needed. To remedy this a classmate suggested I order an Anker PowerCore 5000 Portable Charger since it would arrive in a short amount of time. I took the Anker part, removed the battery and connected to the pins on my battery holder.

Now the assembly of the device was entirely done. 

![solarPanelProject](https://user-images.githubusercontent.com/49416883/84355762-02d28e00-ab78-11ea-828d-83197e9c9317.jpeg)

[### Link for the Anker PowerCore 5000 Portable Charger](https://www.amazon.com/Anker-PowerCore-Ultra-Compact-High-Speed-Technology/dp/B01CU1EC6Y/ref=sxts_sxwds-bia-wc-p13n1_0?cv_ct_cx=anker+powercore+5000+portable+charger&dchild=1&keywords=anker+powercore+5000+portable+charger&pd_rd_i=B01CU1EC6Y&pd_rd_r=0c699ebb-64e8-4a88-91dc-95196d1b6378&pd_rd_w=T9qZM&pd_rd_wg=9OQdA&pf_rd_p=1da5beeb-8f71-435c-b5c5-3279a6171294&pf_rd_r=XY7D8DV7HPHF0FR05DC3&psc=1&qid=1591865128&sr=1-1-70f7c15d-07d8-466a-b325-4be35d7258cc)

## TESTING
After I finished assembling my board
Solder Overflow between Vin and GND of my Battert Charger IC​
After attempts to remove soldering test out the the rest of the ICs​
Solar Panel Voltage = 0.5V -> Vin of Battery Charger IC reads 0.5V we're GUCCI​
Battery Voltage = 0.995V​
USB out= 0V​
Testing Point 1 = 0​
Testing Point 2 = 0 ​
All connected to my booster, okay let's check what's powering my booster​
Charging IC: ​
battery pins are are 0.895V so that's good​
-> Switch reads 0.865V -> leads on​
Booster IC = 0 on all pins​
Booster IC is friend or there's solder bridging that I can't see​
​

## RESULTS
The LTC3440 booster is entirely defunct and as a result any part of the circuit that leads from the LTC3440 is dead. The LTC4052 battery charger functions as intended and can easily be wired straight to the USB to work, but then it loses out on efficiency as it is not being boosted by the LTC3440.

Essentially I have half of a PCB board that works without the voltage booster which is inefficient due to the nature of solar power panels. It's either not sunny enough or the panel is partially obscured. I will probably try this again with some future improvements.

## FUTURE CONSIDERATIONS
For future iterations for the project I think these considerations would improve the project:
* The 1N4007 diode is actually not needed since the LTC4052 IC feature reverse current protection
* Add a USB port for the PCB to charge from an outside source such as a wall outlet. Extra functionality is never a bad thing.
* Adding two PCB screw terminal blocks would not be a bad idea as it removes some frustration threading wires through the PCB.
* Order spare parts to substitute fried ICs or defective parts. Since future iterations will be for personal use the only limit is a personal budget limit. 
* Making an enclosure to hold all the parts would keep organization neat and offer a more portable way to store the project to use outside of the lab. 

New BOM:
### https://www.digikey.com/BOM/Create/CreateSharedBom?bomId=8247616

I ordered 0805 LEDs off of Amazon because of fast shipping and low cost:
### https://www.amazon.com/gp/product/B01CUGA8JO/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1

Future iterations of KICAD schematic and PCB will be added below once done .

[## Back to the Top](https://github.com/PhongTPham/Solar-Panel-Project/wiki#welcome-to-the-solar-panel-project-wiki)