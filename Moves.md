# This pages describes how the robots will be driven

## General considerations

* The robots receive on a periodic basis their current position as seen by the server and a set of instructions for their next moves, constituted of a list of distance/speed and orientation of the move. The positions of the robot as seen by  the server and the robot itself are then fused in a way that is to be determined soon.
 
* With the the distance/speed and orientation instruction, the robots will move along curved trajectories if need be. This will be integrated in a controlled loop, or "asservissement polaire".

## Precisions on the movement

WIP here