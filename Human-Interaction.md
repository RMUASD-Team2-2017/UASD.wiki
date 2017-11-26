# Controller
The visual and auditory feedback is controlled using an Arduino Nano V3.

## Pin configuration
Refer to [Arduino Nano pin layout](http://www.pighixxx.com/test/wp-content/uploads/2014/11/nano.png) for visual reference. 

![Arduino Nano pin layout](http://www.pighixxx.com/test/wp-content/uploads/2014/11/nano.png)

Inputs:
 - D8 / PB0: control bit 0
 - D9 / PB1: control bit 1
 - D10 / PB2: control bit 2
 - D11 / PB3: control bit 2

Outputs:
 - D5 / PD5: Programmable LED control
 - D6 / PD6: Siren control
 - D7 / PD7: Center LED control

## Schematic
The following schematic has been made using EasyEDA.

![Schematic; Imgur](https://i.imgur.com/RQK50ts.png)

### Board
The following image shows the headers, along with the placement of the Arduino Nano and the MOSFETs, for reference.

![Board layout; Imgur](https://i.imgur.com/r2SPccl.png)

## Control scheme
The following control interface has been implemented. It is a simple 3-bit binary value transmitted over 3 parallel lanes resulting in a number (range: 0 to 7).

| bit 3 | bit 2 | bit 1 | bit 0 | decimal | Rescue Flash | Rescue Rotation | Flight Indicators | Siren    | Drone Safe Indication | Landing Light |
|-------|-------|-------|-------|---------|--------------|-----------------|-------------------|----------|-----------------------|---------------|
| 0     | 0     | 0     | 0     | 0       | disabled     | disabled        | disabled          | disabled | disabled              | disabled      |
| 0     | 0     | 0     | 1     | 1       | enabled      | enabled         | disabled          | disabled | disabled              | disabled      |
| 0     | 0     | 1     | 0     | 2       | disabled     | disabled        | enabled           | disabled | disabled              | disabled      |
| 0     | 0     | 1     | 1     | 3       | enabled      | enabled         | enabled           | disabled | disabled              | disabled      |
| 0     | 1     | 0     | 0     | 4       | disabled     | disabled        | disabled          | enabled  | disabled              | disabled      |
| 0     | 1     | 0     | 1     | 5       | enabled      | enabled         | disabled          | enabled  | disabled              | disabled      |
| 0     | 1     | 1     | 0     | 6       | enabled      | enabled         | enabled           | enabled  | disabled              | disabled      |
| 0     | 1     | 1     | 1     | 7       | disabled     | disabled        | disabled          | disabled | enabled               | disabled      |
| 1     | 0     | 0     | 0     | 8       | disabled     | disabled        | disabled          | disabled | disabled              | enabled       |
| 1     | 0     | 0     | 1     | 9       | disabled     | disabled        | disabled          | enabled  | disabled              | enabled       |

# Visual and Auditory feedback
Several feedback mechanisms have been implemented and these are described below.

## Blue Rescue Flash
The rescue flash is used for the blue LED in the middle of the drone. The flashing is made to flash 2 times 2 rapid flashes per second to mimic an ambulance. 
_The flashing sequence is estimated from [YouTube: Ambulance Danmark](https://www.youtube.com/results?search_query=ambulance+danmark)_

## Blue Rescue Rotation Light
The rescue rotation light is used to mimic a rotating blue beacon seen on older emergency vehicles. The rotating effect is achieved by illuminating the LEDs mounted on the arms of the drone in a specific pattern. The code offers 4 rotating effects.

## Flight Indicators
The flight indicators follow the normal [navigation light for aviation](https://en.wikipedia.org/wiki/Navigation_light) with the exception of not having a white LED in the front. The drone arms are therefore illuminated as follows.
 - Arm 2 and 3: Red with white flashes 
 - Arm 5 and 1: Green with white flashes 
 - Arm 4 and 6: Constant white

The white flashes are a sequence of 3 rapid white once every 2 seconds. 3 rapid flashes have been chosen in order to be distinguishable from Airbus which uses 2 rapid flashes and other aviation which uses a single; note that the flash pattern has been obtained from [aviation.stackexchange.com](https://aviation.stackexchange.com/questions/9722/do-lights-on-aircraft-flash-in-a-specific-pattern).

The arm numbering is as follows (top view):

![Hexa X motor configuration](https://oscarliang.com/ctt/uploads/2013/10/hexacopter1.jpg)

## Siren
The siren is an audible siren intended to warn or make people aware of the drone deployment.

## Drone Safe Indication
The drone safe indication is obtained by turning off all other visual and auditory feedback and making all the RGB LEDs green with a slow fading behaviour. The drone safe indication SHOULD ONLY be enabled when the drone is disarmed!

## Drone Landing Indication
The drone landing indication is obtained as the drone safe indication with the exception of the LEDs fading rapidly using a red color.