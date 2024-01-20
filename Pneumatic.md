# Pneumatic

Pneumatic are basically airpowered motors (insert a picture of Aang).
They have multiple components that make them work. The main ones that we need to know (at least for programmers) are: Compressors, Air Tanks, Solenoids, Double Solenoids, Pistons/Cylinders, and PCM (Pneumatic Control Hub).

Let's get started from step 1.
Compressors is a device on the board that takes in air and pressurizes the air tanks. There is a pressure reader between the air tank and the compressor that automatically turns off the compressor at a certain pressure. That pressure is 120 PSI. Code-wise, we do not need a compressor object for it to turn on, only if we wanna change the default settings or get the current pressure.

**`   NOTE: While the compressor does not need an object, there needs to be a pneumatic related object in the code to turn it on.   `**

From the air tank, tubes will take the object to another pressure reader and a solenoid or double solenoid which then connects to a piston.
A single or double solenoid is used to make the piston into one of two states, the base (aka retracted) or the non-base (aka extended)
The difference is that a double solenoid only needs to run once to keep the current state while a single requires power to keep the piston in the non-base state, otherwise the spring in it will make the piston return to the base state.

**`   NOTE: A piston can only fully extend or fully retract, there is no in-between   `**

According to internet rumors, pneumatic are much easier to code than motors.
The classes we need for are all in WPILib and these are **` Compressor `** (look at the first note), **` Solenoid `**, and **` DoubleSolenoid `**.

If you look at the classes, they all require a **` PneumaticsModuleType `**, this is our PCM. FRC only supports REV and CTRE control hubs. These hubs are plugged into the roboRio.

**`   NOTE: Even though the classes have their "int module" parameter defaulted to 0, just put it in for clarity.   `**

## Sample Code
**Initializing Objects**

```
compressor = new Compressor(0, PneumaticsModuleType.CTREPCM); // Parameters are PCM module and PCM Type
doubleSolenoid = new DoubleSolenoid(0,  PneumaticsModuleType.CTREPCM, 0, 1); // Parameters are PCM module, PCM Type, Forward Channel, Reverse Channel
```

**Moving Pistons**
```
doubleSolenoid.set(DoubleSolenoid.Value.kForward); // Extends
doubleSolenoid.set(DoubleSolenoid.Value.kReverse); // Retracts
doubleSolenoid.set(DoubleSolenoid.Value.kOff); // Turns Off
```

**Getting Data**
```
SmartDashboard.putNumber("Pressure PSI", compressor.getPressure());
SmartDashboard.putBoolean("Pressure Status", compressor.getPressureSwitchValue());
SmartDashboard.putNumber("Pressure Current Drawn", compressor.getCurrent());
SmartDashboard.putString("Double Solenoid Status", doubleSolenoid.get());
```

## Potential Problems
Sometimes the PCM will have problems and create Sticky Faults. 
The PCM will let you know what the error is via the on-board lights. Search online for what the lights mean since these depends on the PCMs.
These need to be cleared and can be done via code or the client hardware (Rev Client or Phoenix Turner).