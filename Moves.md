# This pages describes how the robots will be driven

## General considerations

* The robots receive on a periodic basis their current position as seen by the server and a set of instructions for their next moves, constituted of a list of distance/speed and orientation of the move.
* With the the distant/speed and orientation instruction, the robots will move along follow curved trajectories if need be. This will be integrated in a controlled loop, or "asservissement polaire".

