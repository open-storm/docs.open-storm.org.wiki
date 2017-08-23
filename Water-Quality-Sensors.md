# Water Quality Sensors

## Contents

* List of parts
* Circuit
* Power consumption
* Responses in extreme events
* Digitial Communication
* Data Sheets/Commands
* Board Enclosure
* Coax Extensions
* Sensors Enclosure
* Water Proofing
    * Coax Link
    * SNODE Link
* Water proofing test 
* Calbration
* Deployment


## Introduction
Open-storm node supports the following wq sensors manufactured from atlas scientific
1. Ph
2. Conductivity
3. Dissloved oxygen
4. Oxidation reduction potential
5. Temperature

## Feild Deployments in Ann Arbor, MI


Mallets Creek             |  County Farm Park
:-------------------------:|:-------------------------:
![mallets](https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/water_quality/mallet_creek.JPG) |  ![cfp](https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/water_quality/cfp.JPG)



## List of Parts
| Product                                                                                    | Quanity | Link                                                                                 | Price per Piece | Image                                                                                                                                       |
|--------------------------------------------------------------------------------------------|---------|--------------------------------------------------------------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| MALE DC POWER ADAPTER - 2.1MM PLUG TO SCREW TERMINAL BLOCK                                 | 1       | https://www.adafruit.com/product/369                                                 | $2.00           | ![spinmale](https://cdn-shop.adafruit.com/970x728/369-03.jpg)                                                                               |
| LARGE 6V 3.5W SOLAR PANEL                                                                  | 1       | https://www.adafruit.com/product/500                                                 | $39.00          | ![solarcharger](https://cdn-shop.adafruit.com/970x728/500-02.jpg)                                                                           |
| 304 Stainless Steel Strip                                                                  | 1       | https://www.mcmaster.com/#1421t184/=18vuf6f                                          | $12.51          | ![solarpanel](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/142/1421T184p1-j01-digitall@2x_636102122635381072.png?ver=ImageNotFound) |
| Submersible Enclosure with Hinged Cover                                                    | 1       | https://www.mcmaster.com/#7740K121                                                   | $91.02          | ![enclosure](https://images1.mcmaster.com/mvB/contents/gfx/large/7740k114p3l.png?ver=1399967111)                                            |
| SparkFun Sunny Buddy - MPPT Solar Charger                                                  | 1       | https://www.sparkfun.com/products/12885                                              | $24.95          | ![sunnyb](https://cdn.sparkfun.com//assets/parts/9/7/7/2/12885-01.jpg)                                                                      |
| Open-Storm Board                                                                           | 1       | Custom Build                                                                         | $100.00         |                                                                                                                                             |
| Battery                                                                                    | 1       | http://www.all-battery.com/AT-1S-li-ion-31059.aspx                                   | $58.90          | ![battery](http://www.all-battery.com/productimages/li-ion/LiPO-3-7V-15600mAh-31059.jpg)                                                    |
| Modem                                                                                      | 1       |                                                                                      | $74.60          |                                                                                                                                             |
| Antennae                                                                                   | 1       | http://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=42826#Features       | $4.13           | ![ante](http://www.semiconductorstore.com/images/items/EmbeddedAntenna/Thumb/Quintus.jpg)                                                   |
| PCB Jumpers                                                                                | 10      | https://www.digikey.com/short/31jjw4                                                 | $0.22           | ![pcbjump](https://media.digikey.com/Photos/Sullins%20Photos/NPC02SXON-RC_sml.jpg)                                                          |
| 2 Position Terminal Block Plug, Female Sockets 0.138" (3.50mm) 180ÃÂ° Free Hanging (In-Line) | 10      | https://www.digikey.com/product-detail/en/phoenix-contact/1840366/277-2417-ND/349178 | $2.47           | ![sc2](https://media.digikey.com/Photos/Phoenix%20Photos/1840366_sml.jpg)                                                                   |
| 5 Position Terminal Block Plug, Female Sockets 0.138" (3.50mm) 180ÃÂ° Free Hanging (In-Line) | 10      | https://www.digikey.com/product-detail/en/phoenix-contact/1840395/277-5721-ND/349180 | $6.47           | ![sc5](https://media.digikey.com/Photos/Phoenix%20Photos/1840395_sml.JPG)                                                                   |
| Plastic Submersible Cord Grip                                                              | 1       | https://www.mcmaster.com/#7310k11/=190jkzg                                           | $2.96           | ![glad](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/731/7310k15p1-d01bl_635276437510000000.png?ver=ImageNotFound)                  |
| Strut Channel                                                                              | 1       | https://www.mcmaster.com/#3310t64/=18w7kui                                           |                 | ![strcha](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/h03/h03-strut-channel-all-digitall_635690209650000000.png?ver=ImageNotFound) |
| 18-8 Stainless Steel Locknut with External-Tooth Lock Washer                               |         | https://www.mcmaster.com/#96278a005/=18vup3i                                         | $0.06           | ![bolt](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/962/96278A005p1-b01-digital@2x_635927788276106000.png?ver=ImageNotFound)       |
| Torx Rounded Button Head Screws                                                            |         | https://www.mcmaster.com/#90910a716/=18vunp9                                         | $0.33           | ![nut](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/909/90910A716p1-b01-digitall@2x_636278986414692533.png?ver=ImageNotFound)       |
| Super-Corrosion-Resistant 316 Stainless Steel Hex Head Screw                               |         | https://www.mcmaster.com/#93190a712/=18vuqb8                                         | $0.884          | ![nutq](https://images1.mcmaster.com/mvB/contents/gfx/large/93190a712p1-b01l.png?ver=1421835467)                                            |
| Super-Corrosion-Resistant 316 Stainless Steel Hex Nut                                      |         | https://www.mcmaster.com/#94804a340/=18vups3                                         | $0.396          | ![scre1](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/948/94804A340p1-b01-digital@2x_635930930431027879.png?ver=ImageNotFound)      |
| Liquid-Tight Flexible Metal Conduit Adapter                                                | 1       | https://www.mcmaster.com/#7119k73/=18vvtsx                                           | $3.22           | ![seal](https://images1.mcmaster.com/mvB/contents/gfx/large/7119k13p1-d01bl.png?ver=1381136407)                                             |
| Liquid-Tight Flexible Metal Conduit                                                        |         | https://www.mcmaster.com/#8068k33/=18eneo3                                           | $4.50           | ![conduit](https://images1.mcmaster.com/mvB/contents/gfx/large/8068k33p1-d01bl.png?ver=1379599227)                                          |
| Coaxial Cord                                                                               |         | https://www.mcmaster.com/#6641t38/=18d9cvs                                           | $24.48          | ![cozx](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/664/6641t31p1-i02gl_635512398940000000.png?ver=ImageNotFound)                  |
| 5 Positions Header Connector 0.100" (2.54mm) Through Hole, Right Angle Gold                | 5       | https://www.digikey.com/product-detail/en/molex-llc/0705530004/WM4903-ND/114963      | $1.45           | ![circuitboard](https://media.digikey.com/Photos/Molex/0705530004_sml.JPG)                                                                  |
| 5 Position Rectangular Housing Connector Receptacle Black 0.100" (2.54mm)                  | 5       | https://www.digikey.com/product-detail/en/molex-llc/0050579405/WM2903-ND/115035      | 0.34            | ![board1](https://media.digikey.com/photos/Molex/50-57-9405_sml.jpg)                                                                        |
| Socket Contact Gold 22-24 AWG Crimp                                                        | 25      | https://www.digikey.com/product-detail/en/molex-llc/0016020103/WM2512-ND/115063      | 0.20            | ![crimp](https://media.digikey.com/Photos/Molex/0016020103_sml.jpg)                                                                         |
| Thick-Wall Unthreaded PVC Pipe for Water                                                   | 1       | https://www.mcmaster.com/#48855k26/=190l34p                                          | 16.75           | ![pvc](https://images1.mcmaster.com/mvB/contents/gfx/large/48855k25p1-c01dl.png?ver=1345447158)                                             |
| Thick-wall PVC pipe fitting for water, bushing reducing adapter, 2 x3/4 NPT                | 1       | https://www.mcmaster.com/#4596k439/=190l3l0                                          | $6.93           | ![pcvbruch](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/459/4596K439p1-c01d-digitall@1x_636219888001082609.png?ver=ImageNotFound)  |
| Thick-wall PVC pipe fitting straight adapter, 2 socket-connect female x 2 NPT female       | 1       | https://www.mcmaster.com/#4596k849/=190l42j                                          | $11.40          | ![pvcsd](https://www.mcmaster.com/mvB/Contents/gfx/ImageCache/459/4596K849p1-c01d-digitall@1x_636219880893475487.png?ver=ImageNotFound)     |
| Electrically Isolated EZO Carrier Board                                                    | 5       | https://www.atlas-scientific.com/product_pages/components/single_carrier_iso.html    | $36.00          | ![isolation_board](https://www.atlas-scientific.com/_images/large_images/components/iso_single_carrier.png)                                 |
| Ph Circuit                                                                                 | 1       | https://www.atlas-scientific.com/product_pages/circuits/ezo_ph.html                  | $38.00          | ![ph](https://www.atlas-scientific.com/_images/large_images/circuits/ezo-ph.png)                                                            |
| ORP Circuit                                                                                | 1       | https://www.atlas-scientific.com/product_pages/circuits/ezo_orp.html                 | $38.00          | ![orp](https://www.atlas-scientific.com/_images/large_images/circuits/ezo-orp.png)                                                          |
| DO Circuit                                                                                 | 1       | https://www.atlas-scientific.com/product_pages/circuits/ezo_do.html                  | $44.00          | ![do](https://www.atlas-scientific.com/_images/large_images/circuits/ezo-do.png)                                                            |
| Conductivity Circuit                                                                       | 1       | https://www.atlas-scientific.com/product_pages/circuits/ezo_ec.html                  | $58.00          | ![ec](https://www.atlas-scientific.com/_images/large_images/circuits/ezo-ec.png)                                                            |
| Temperature Circuit                                                                        | 1       | https://www.atlas-scientific.com/product_pages/circuits/ezo_rtd.html                 | $26.99          | ![temp](https://www.atlas-scientific.com/_images/large_images/circuits/ezo-rtd.png)                                                         |
| ORP Probe                                                                                  | 1       | https://www.atlas-scientific.com/product_pages/probes/orp_probe.html                 | $108.00         | ![orp_probe](https://www.atlas-scientific.com/_images/large_images/probes/orp_box.png)                                                      |
| DO Probe                                                                                   | 1       | https://www.atlas-scientific.com/_images/large_images/probes/ph_box.png              | $198.00         | ![do_p](https://www.atlas-scientific.com/_images/large_images/probes/do_box.png)                                                            |
| EC Probe                                                                                   | 1       | https://www.atlas-scientific.com/product_pages/probes/ec_k0-1.html                   | $144.00         | ![ecp](https://www.atlas-scientific.com/_images/large_images/probes/ec_k0-1.png)                                                            |
| Ph Probe                                                                                   | 1       | https://www.atlas-scientific.com/product_pages/probes/ph_probe.html                  | $72.00          | ![php](https://www.atlas-scientific.com/_images/large_images/probes/ph_box.png)                                                             |
| Temperature Probe                                                                          | 1       | https://www.atlas-scientific.com/product_pages/probes/pt1000.html                    | $36.00          | ![tempp](https://www.atlas-scientific.com/_images/large_images/probes/pt1000-bnc.png)                                                       |
                                                                                      
Additionally calibration solutions for the water quality sensors can be purchased from atlas scientific.

## Circuit
Each water quality sensor has three parts,
1. Probe 
2. EZO Isolation board
3. Circuit board

Probe in immeresed in water, where it takes a measure a particular attribute. This reported from the probe as voltage (a analog reading). This analog reading is coverted into a digital reading by the circuit board. This circuit board would differ for each probe. If coax cable (which transmitts the analog reading from the probe) is not properly connected, the readings reported by the circuit might be significantly skewed. Hence atlas scientific advices the use of circuit isolation boards to prevent such mishaps.

5 water quality sensors are connected in parallel to the board, even though they are powered using 3 different pins on the board.

* SDA, SCL, GND are connected in a single circuit
* 5v-power is powred using 3 pins. Each pin on the board is restricted on the amount power that they can draw from the board.

Following Wiring convention is followed though out the sensor
* SDA - Geen
* SCL - White
* Power - Red
* Ground - Black

Detailed wiring instructions are linked here.(Link the wire pdf)
![Untitled Diagram.jpg](/:storage/d8cvi6m1kcrz4cxr.jpg)


### Preparing the parallel circuit

Snip the wire ends            |  Soder the lead        | Crimp the wire end
:-------------------------:|:-------------------------:|:-------------------------:
![IMG_3375.JPG](/:storage/56o4r7lii7bep14i.JPG =600x700) |  ![IMG_1187.JPG](/:storage/h0y6ehaulmyam7vi.JPG =600x700) | ![IMG_9412.JPG](/:storage/4gzvcvia80jjdcxr.JPG =500x700)

Make sure the flap is raised, this flap acts as a lock that holds the crimped wire in the pin.

Crimped wire into the 5pin holder           |  5pin female holder fixed to circuit board       | They are locked in place
:-------------------------:|:-------------------------:|:-------------------------:
![IMG_8050.JPG](/:storage/ujv6uyvvk5f561or.JPG) | ![IMG_2649.JPG](/:storage/61x4w5mo1g11nhfr.JPG) | ![IMG_4427.JPG](/:storage/7bbrzjnbzxg5vcxr.JPG)


### Finished Circuit
![IMG_5223.JPG](/:storage/3zlfzzs9saxde7b9.JPG)

## Power Consumption

Sensors when connected to the open-storm board consume a average of 330 mA for ~7-10 sec. These measurements vary based on firmware used.

## Exteme events

While these sensors are out in the feild, there could be instaces when the sensors report skewd values. The following readings are what you can expect when such events happen.

##### Response of the circuit when the coax cables are not connected

| Ph           | 0.00  |
|--------------|---|
| ORP          | 1020.00  |
| DO           |  61.94 |
| Conductivity |  0.0 |
| Temperature  | -1023.000  |
##### Response of the circuit when shorted

| Ph           | 7.003  |
|--------------|---|
| ORP          |  0.1, -0.1 |
| DO           |   0.06 |
| Conductivity |  Really high value |
| Temperature  | -1023.000  |

##### Response when water interfears with the circuit

In water sensor is short

| Ph           |  2.63 Keeps decreasing |
|--------------|---|
| ORP          | Rapid rise  |
| DO           | Rusults seem consitant  |
| Conductivity | keeps rising  |
| Temperature  | -1023  |

##### Response in when not submerged
These repsonse tend to vary drastically. But once DO sensors are calibrated, they tend to show a value  of ~8 when the sensor is dry

| Ph           |   |
|--------------|---|
| ORP          |   |
| DO           |   |
| Conductivity |   |
| Temperature  |   |


## Digital Communication

$$I^2C$$ protocol to communicate with the sensors. Detailed implementation can be found in perfect cell/atlas_wq_sensors.c.

These sensors by default are in UART mode, they can be converted to $$I^2C$$ though i2c, <address> command. For more details refer data sheet. 

## Data Sheets

Futher information about the operation and capabilities/limitations of the sensors can be found in the data sheets (linked below)

* [ph sensor](https://www.atlas-scientific.com/_files/_datasheets/_circuit/pH_EZO_datasheet.pdf)
* [orp_sensor](https://www.atlas-scientific.com/_files/_datasheets/_circuit/ORP_EZO_datasheet.pdf)
* [do_sensor](https://www.atlas-scientific.com/_files/_datasheets/_circuit/DO_EZO_datasheet.pdf)
* [ec_sensor](https://www.atlas-scientific.com/_files/_datasheets/_circuit/EC_EZO_datasheet.pdf)
* [temperature_sensor](https://www.atlas-scientific.com/_files/_datasheets/_circuit/EZO_RTD_datasheet.pdf)


## Node Enclosure

Open-storm board is encolsed in a water proof encolosure to protect the electronics from elements (rain, snow ...)

ADD IMAGE

## Coax Extensions
Depending on the feild conditions, distance between the sensors and node is adjusted. Currently 25ft and 10 ft coax extesnions were used. To build a differnt node, only the coax and conduit lenghts in the above order have to be altered.


## Water Proofing the coax link

Coax link (coax extension + wq sensors) needs to water proofed. Any water in the link skews the reading.

Two layers of water seal is used to prevent the water from damaging the coax connection.

1. Self Adhesive Tape
![IMG_0532.JPG](/:storage/ufv0s1rboyoxn7b9.JPG)

On top of the self adhesive tape multiple layers(3 layers) of the liquid tape is added to reinforce the seal.

2. Liquid Tape
![IMG_0536.JPG](/:storage/z0dv1h62m95rvn29.JPG)


## Water proofing the conduit

Coax extenders are enclosed in a flexible conduit to avoid any external damage.

ADD IMAGE

## Sensors enclosure
To protect the sensors from the gravel and other things in the stream they are stored in a pvc tube. This thick walled pvc tube has holes in the bottom, where sensors are held in place by rubber stopper. These holes allow the water to enter into the enclosure. 
![IMG_5453.JPG](/:storage/98c6q431y5ijm7vi.JPG)

Enclosure of the coax cables is conneted to the sensors enclosure using a thereaded connector.

![B3005F6C-746E-490A-939A-345A895652FE.JPG](/:storage/3vg5z3i2ao5n4s4i.JPG)

## Seal the coax extender link
1. Water Sealing Putty
2. Liquid Tape Layer

Water sealing putty is appied to seal the pcv link and allowed to set. A layer of liquid tape is added on top this for prevent any seepage.
Care must be taken near the coax ends.

## Water Proofing Test
Once the both the coax and pvc links are sealed, their integrity is tested by taking a reading when the coax links are dry and then the entire node is immeresed in water and readings are checked periodically. If the readings are consistent, sensors are ready to be deployed.

1. Coax Seal Testing
![Image uploaded from iOS.jpg](/:storage/h27a61r7p796yldi.jpg)

## Calibration

Sensors need to calibrated before they can be deployed in the feild. Each one of the sensors have a unique method. Refer to calbration section in the data sheets.

Once these sensors are tested and calibrated they are placed in the enclosure.
![IMG_2390.JPG](/:storage/g0zk5c3ywvasv2t9.JPG)


## Deployment

Deployment procedure might depend on the feild conditions. But in general they involve a pole mounted node and the wq sensors deployed such that they are immeresed in water for major part of the storm. But if they are placed to close to the bed, they might incur damage though contact from mud.

![Image uploaded from iOS (1).jpg](/:storage/ep2ibgiivu04quxr.jpg)

## General Issues experienced
1. Protocol lock reset from UART to $$I^2C$$
This issue has been addressed in the firmware update from atlas.
2. Coax seal integrety
In the event water enters the coax connection. Sensor measurement are skewd, link have to be dried and redeployed.
3. Conductivity sensor check
Conductivity sensor is just measuring the current in the water. A quick test to test its integrity would be to check for a short on the sensor end (copper colored part) and coax cable
4. Sear force seems to damage ph and conductivity sensor.
This issue is yet to be addressed.

