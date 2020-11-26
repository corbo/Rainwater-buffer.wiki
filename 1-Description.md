Welcome to the Rainwater-buffer wiki!

This is a project submitted to the [IOT2Tangle hackaton](https://hackathon.iot2tangle.io/) .


## Problem:
Flooding in urbanized areas in case of heavy rainfall. Nowadays we experience that the rainfall intensifies and because in urbanized areas the soil is sealed with buildings and roads etc. rainwater has little chance to be absorbed into the soil. This results in flooded streets, basements and crawlspaces. The sewer infrastructure does not always seem te be capable of handling the intense amount of rainwater.
    
## (Possible) solution:
Controll, private, rainbarrels by emptying them before another heavy rain shower is expected. This way a buffer for rainwater will be created. The collective buffers/barrels will help prevent the new fallen rainwater to overload the sewer infrastructure.

## Operation:
Waterlevel in the rainbarrel will be monitored in order to determine it's capacity, fillingstate and degree of rainfall. This is done by a ultrasonic distance sensor mounted in the lid of the barrel. The dimensions of the barrel are given and by subtracting the distance to the waterlevel/watertable the volume can be calculated. Also, when measuring periodically, the rainfall-intensity can be estimated. A roof will absorb at first so there will be a hysteresis in inflow.

The organisation in charge of the city's or county's sewer infrastructure can remotely open selected valves to drain the filled rainwater barrels in a controlled fashion. 
    
The waterlevels and capacities are transmitted to the tangle making that information available for the sewer organisation.
When expecting heavy rainfall in it's area the sewer organisation can select barrels and send a drain command to them, possibly with an accompanying micro payment for the services rendered by the person who installed such a barrel.

## IOTA specific
By sending the individual rainbarrel properties and current state to the tangle the "to whom it may concern" will be able to determine which rainbarrels to empty in order to create a buffer for a certain geographic area. The command to open the valve of such rainbarrel is passed through the tangle so that the barrel is emptied on command by an authorized body (municipality, watercompany etc.). Eventually the owner of the participating rainbarrel might financially be compensated for the service provided and investment made through a micropayment.

## Electronic components
An ESP32 microcontroller is equiped with a SN-SR04T waterproof ultrasonic distance sensor. A rainbarrel is situated near a house and therefore a Wifi connection as a first step towards the tangle is a good choise. And the ESP32 happens to have Wifi capabilities build in.
The distance sensor is mounted in the lid of the rainwaterbarrel facing down measuring the distance to the water. The distance will be converted to a volume. 
A 12V valve is placed between a feeder hose starting in the barrel and a drain hose ending in the sewer. A IRLB721PbF MOSFET controlled by the ESP32 is switching the 12V power for opening the valve. This type of MOSFET has been chosen because it's gate can be controlled directly by the 3.3V logic levels of the ESP32.

## Test bed installation
A short [video](https://drive.google.com/file/d/10u1gabWqkkJ9oYnJydPtOL3sJFwMfCV5/view?usp=sharing) has been made showing the components of this project.



