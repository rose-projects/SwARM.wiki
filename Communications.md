# Radio Communications

## System components

The system is composed of :

* a **computer** sending orders to perform a dance.
* up to **N robots** able to move and perform dances (N estimated at 40).
* a **master beacon** connected to the computer relaying orders to the robots and ranging.
* **2 slave beacons** ranging and sending back measurements to the master beacon. 

## General principles

* Time is divided in frames of constant and pre-defined length (currently 100ms).
* Each frame is divided into time slots (currently 2ms), containing either no-communication or one message from a beacon a one reply.
* The master beacon defines timings by periodically sending a start-of-frame (SOF) message.
* The robots and slave beacons synchronize by searching for SOF and listen for specific time slots after that.
* Slave beacons use master beacon radio channel to send back measurements and their own channel for ranging with robots

Here is the typical message sequence with sender (TX) and receiver (RX), robot N1, N2 and N3 are already connected and a new robot has just been added :

|Device|SOF|SB1 read|SB2 read|ranging|ranging|ranging|ranging|ranging|ranging|ranging|...|New 0|New 1|New 2|New 3| 
|---|----| ---- | ----- | ----- | ----- | ---- | ---- | ----- | ---- | ------ | --- | --- | --- | --- |---|
| Master beacon  | TX | TX | TX | TX | TX | TX |    |    |    |    | ... | TX | TX | TX | TX |
| Slave beacon 1 | RX | RX |    |    |    | TX | TX | TX |    |    | ... |    |    |    |    | 
| Slave beacon 2 | RX |    | RX |    |    |    |    | TX | TX | TX | ... |    |    |    |    |
| Robot N1       | RX |    |    | RX |    | RX |    | RX |    |    | ... |    |    |    |    |
| Robot N2       | RX |    |    |    | RX |    | RX |    | RX |    | ... |    |    |    |    |
| Robot N3       | RX |    |    |    |    | RX |    | RX |    | RX | ... |    |    |    |    |
| New robot      | RX |    |    |    |    |    |    |    |    |    | ... |    | RX |    |    |

## Synchronisation mechanism

When a new robot is added, or when a robot lose synchronisation, it runs a synchronisation routine :

1. turn on receiver for 50ms, sleep for 500ms (to avoid the module excessive heating) and loop until a SOF is received
2. wait for the frame's new robot message matching the 2 lowest bits of the STM32 UID
3. a shorter ID (8 bits) is given to the robot that will be used for communications
4. the robot listens to the next SOF and check its short ID has been added to the connected robots list. In case of failure, wait a random number of frames and go back to 2.

## Ranging mechanism

To measure the distance from a beacon to a robot, a single-sided two way ranging is implemented (see DW1000 user manual, appendix 3) :

* the beacon sends ranging message to a robot, and save the value of the ranging timer when the R marker is sent
* the robot receives the message, and saves the value of the ranging timer when the R marker is received
* the robot sends the response after a known time has elapsed
* the beacon receives the response, save the value of the ranging timer when the R marker is received and computes the time of flight

[[twr-ss.jpeg]]

## Messages

### General format

| Message ID | Destination address | Payload ... |
| ----- | ------ | ------ |

Each type of message has a different message ID.
Destination address can be :

* 0 for master beacon
* 253 for slave beacon 1
* 254 for slave beacon 2
* a short ID from 1 to 40 for a robot
* 255 for broadcast 


### Start-of-frame (SOF)

| 0x23 | 0xFF | Session ID | Connected beacons | Connected robot ID 1 | Connected robot ID 2 | ... | Connected robot ID N |
| ----- | ------ | ------ | --- | --- | --- | --- | --- |

Session ID : a number chosen randomly when master beacon starts
Connected beacons : bit 0 : if SB1 is connected, bit 1 : if SB2 is connected
Connected robot 1..N : list of the short ID of the connected robots. The robot will receive ranging messages in the same order.

### Slave beacon read

Allows the master beacon to retrieve measurements done in the last time frame.

| 0x32 | SB ID |
| ---- | ----- |

**Response :**

| 0x32 | 0 | Robot 1 dist (2 bytes) | ... | Robot N dist (2 bytes) |
| ---- | ----- | --- | --- | --- |

The distances are sent in the order given by the previously sent ID list (in SOF), in cm and unsigned.

### Ranging

Message sent to a robot to do a distance measurement. When sent from master beacon, it is also allows to exchange data.

**Master beacon send :**

| 0x42 | RB ID | H | S | V | last known X (2 bytes) | last known Y (2 bytes) | goal X (2 bytes) | goal Y (2 bytes) | goal speed | flags |
| ----- | ------ | ------ | --- | --- | --- | --- | --- |

RB ID : robot short ID
H, S, V : the color of the balloon in the HSV color space
last known X, last known Y : coordinates of the robot measured in the last frame (in cm, 16 bits unsigned)
goal X, goal Y : goal position of the robot in 100ms (in cm, 16 bits unsigned)
goal speed : goal speed in 100ms, in arbitrary unit
flags : misc flags

*Note :* this is highly dependent of the motion control mechanism and may change.

**Response :**

| 0x42 | 0 | RX timestamp (2 LSbytes) | Status flags |
| ----- | ------ | ------ | --- |

RX timestamp : required for ranging as message are sent ignoring the 9LSbits (see Decawave user manual)
Status flags : misc flags, including low battery flag

**Slave beacon send :**

| 0x42 | RB ID |
| ----- | ------ |

RB ID : robot short ID

**Response :**

| 0x42 | 0 | RX timestamp (2 LSbytes) |
| ----- | ------ | ------ | --- |

RX timestamp : required for ranging as message are sent ignoring the 9LSbits (see Decawave user manual)

### New robot

Master beacon sends 4 messages at the end of each time frame, for new robots to register and join the system.
To join, a robot replies to the message with its STM32 UID, and check in the next SOF if it has actually been added to the connected robot list.

| 0x2A | 0xFF | available ID |
| ---- | ----- | --- |

available ID : the short ID that the robot will use if it replies successfully to this message.

**Response :**

| 0x2A | 0 | Decawave part ID (3 bytes) |
| ----- | ------ | ------ | --- |

Decawave part ID : Decawave module part ID register. This isn't used in the radio protocol but allows to retrieve ranging calibration data of the robot.

