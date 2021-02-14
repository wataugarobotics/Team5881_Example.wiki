This OpMode is the default driver-controlled OpMode in our code. It is relatively simple, and relies heavily upon [HardwareAndMethods](https://github.com/wataugarobotics/Team5881_Example/wiki/HardwareAndMethods). Most of this OpMode is just defining controller button layouts and sending telemetry data to the Driver Station. 

## Variable Declarations
In the beginning of the file, a few variables are created. 
```java
private HardwareAndMethods robot = new HardwareAndMethods();
```
This creates a new instance of [HardwareAndMethods](https://github.com/wataugarobotics/Team5881_Example/wiki/HardwareAndMethods) called `robot`. You may call it whatever you want, but all instances of HardwareAndMethods are called `robot` in this repository.

There is another variable or set of variables declared in the beginning, button booleans. Each [toggle](https://github.com/wataugarobotics/Team5881_Example/wiki/OnePersonTeleOp#Toggles) button that you plan to use needs a `____Pressed` boolean declared in the beginning.

## init()

## Toggles

## Joysticks
