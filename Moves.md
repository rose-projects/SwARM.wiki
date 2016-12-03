# This pages describes how the robots will be driven

## General considerations

* The robots receive on a periodic basis their current position, the position where they must go and the speed vector that they must have. They receive that information on periodic basis.
* Ideally, if the path to the next position isn't straight they will have a curved trajectory, but we will first we will decompose that movement in two parts. So first the robot will rotate then it will go straight to the next position.
* The robots will adapt the power of the motors in real-time thanks to the coding wheels' feedback.

![Schematic](https://drive.google.com/drive/folders/0B2bpkFNOLdPkRWxlRkE0NXVGYWc)