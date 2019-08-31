## Creating your first SuperSubsystem
Create a subsystem like you normally would, but instead of extending from the _Subsystem_ class provided by WPILib, you must extend from _SuperSubsystem_ in order to activate JSON functionality and building.
```
public class TiltIntake extends SuperSubsystem {
    public TiltIntake() {
        super("tiltIntake"); // Name of the subsystem here should be the same as in the JSON file, so its components can be found.
    }
    @Override
    protected void initDefaultCommand() { // Method required by Subsystem class.
    }
}
```
Now it's time to decide which types of SuperComponents the SuperSubsystem will require, and the SuperSubsystem must implement each of them.
```
public class TiltIntake extends SuperSubsystem implements SuperTalon { // Implement as many SuperComponents as your robot needs.
    public TiltIntake() {
        super("tiltIntake");

        initTalons(robotMap, getName()); // Method inherited from the SuperComponent interface, it must be called to initialize every
                                         // SuperComponent according to the JSON file. It receives the JsonNode instance of the SuperSubsystem,
                                         // as well as its name.
    }
    @Override
    protected void initDefaultCommand() { // Method required by Subsystem class.
    }
}
```