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
![IMG_0576.JPG](/:storage/b3dnk3ifs0nvzpvi.JPG) |  ![IMG_0564.JPG](/:storage/16ksekg9ltlhxgvi.JPG)



## List of Parts

                                                                                      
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

