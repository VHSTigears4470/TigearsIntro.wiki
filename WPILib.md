WPILib

Note: if you want a more indepth guide of how mostly anything related to frc, go to the official website linked [here](https://docs.wpilib.org/en/stable/index.html). Also at the beginning of each section on this page, there will be a links for extra resources and more indepth/techincal stuff about the topic. It is very recommended to look at them

# General Overview
Links here:
* [Intro to The Basics of Coding a Robot](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-4/creating-test-drivetrain-program-cpp-java.html)
* [Command Based](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)

Many teams use something called Command Base to run their robot. 
To help understand this, we'll be using our 2023 robot, Pinecone (and nicknamed Door-hinge), as an example! (yay :D)

Pinecone can be split into two parts: the drivetrain (aka the wheels) and the arm. We will call these subsystems and when coding them, they are classes we create.

However subsystems are just parts of the systems. In order to control them, we will have to use commands. Commands are classes that access subsystems and tell them what to do. So if we want Pinecone to move 10 feet and place a cone, we will have a command that access the drivetrain subsystem and tell it to move 10 feet. Then we will access the arm class and tell it to rotate the arm 90 degrees, extend, and drop the object it's holding.

Moving on, aside from creating command and subsystems, we will be working in three main classes: Robot, RobotContainer, and Constants.
## Robot

Robot is where we will tell the robot to do during each stage of the game.
In case you did not know, the competition has three parts:
* disabled: where to robot has powered, but no code is running (active before and after the game)
* autonomous: the first 15 seconds (timing change in the future) where the robot is run purely on code, no human inputs
* teleop: when the robot is run with human inputs (this is basically the entire game except during autonomous)

In the code, each mode has two different parts which are functions, init and periodic. Init is when the mode has just been switched to. It will run the code in the init function only once. As for periodic, after the init has been called, it will keep calling the periodic function until the mode is switched to another.

We control which mode the robot is via drivestation.

## RobotContainer
Here, we initialize everything the robot will need. The stuff that are typically initialize are subsystems, controllers, button bindings, and autonomous options (because we sometimes need to have multiple autonomous plans depending on the situation). Commands are not listed here because they should be created every time we wanna call them, thus there should be no variables for them. 

## Constants
Finally we have constants. As the name suggests, we put constant variables in this class. They could be stuff like the max speed the robot can move or the robot's mass. 
The reason why we put it in a class specifically for constants rather than the class it will be used in the most is because of three main reasons:
* Quick and Easy to change values
* Easy to Read Code
* Can be accessed by any class, not just one (this kinda ties into the first point)

## Other headers TEMP
## Encoders
Encoders offer precise measurements of motor rotations. These devices attach to the motor's shaft and count the number of times the shaft completes a full rotation. 

Encoders have a set 'ticks per rotation,' indicating how many ticks are recorded from one full rotation of the motor. By tracking the number of ticks and the rate of change of ticks, we can calculate how far or how fast a component, like a wheel or arm, has moved.

However, we often don't want the number of ticks, but number of rotations or distance traveled. To calculate these, we make use of a conversion factor:

For example, a drive train:
```
    double factor = 2 * Math.PI * Constants.K_WHEEL_RADIUS_INCH / Constants.K_DRIVETRAIN_GEAR_RATIO;
```

Disregarding drive train gear ratio for a second, by multiplying by the circumference, we convert one rotation into the distance that would be traveled by the wheel in one rotation. 

Here, gear ratio represents how many times the motor must spin for one output rotation (x : 1). Therefore, by dividing by this ratio, we set the encoder to reflect the distance traveled by the output of the gear ratio.

Due to its nature, this conversion works in a similar way for a rack and pinion:
```
encoder.setPositionConversionFactor(2 * K_ExtSub.gearRadius * Math.PI / K_ExtSub.gearRatio); 
```

## Limit Switches
Limit Switches are physical devices that can be added to the robot. They are basically buttons that can are used to tell if its pressed or not. That simple! 
Despite their simplicity, these little devices are very helpful. 
Some examples for their uses are :
* using a limit switch to calibrate the robot on start
* to prevent a motor from moving too far and potentially breaking the motor/part/robot

To code them, use the frc class, [DigitalInput](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/DigitalInput.html)

If you want an example, look [here](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/DigitalInput.html)

## PID

## Using Multiple Commands

## Smart Dashboard