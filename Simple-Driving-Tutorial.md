Note: This article will guide you through programming an FRC robot's computer (the RoboRIO) to drive. It assumes that the robot is assembled and [wired correctly](https://wpilib.screenstepslive.com/s/4485/m/13503/l/599673-wiring-the-2016-frc-control-system), you've [updated the RoboRIO firmware](https://wpilib.screenstepslive.com/s/4485/m/13503/l/273817-updating-your-roborio-firmware), [flashed the RoboRIO](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio), [installed the latest Java](https://wpilib.screenstepslive.com/s/4485/m/13503/l/599747-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only), [flashed the radio](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144986-programming-your-radio-for-home-use), correctly set up your development environment ([DS and libs](https://wpilib.screenstepslive.com/s/4485/m/13809/l/599671-installing-the-frc-2016-update-suite-all-languages); choose [IDEA](https://github.com/ThunderboltsRobotics/EZ-WPILibJ/wiki/IDEA-setup) or [Eclipse](https://wpilib.screenstepslive.com/s/4485/m/13809/l/599681-installing-eclipse-c-java)), and know how to use your chosen IDE.

## Outlining your project
Create a new package under `org.firstinspires.frc` called `_XXXX`, where XXXX is your team number (e.g. `org.firstinspires.frc._4739` for FRC 4739 Thunderbolts Robotics). In this package, create a new class called `RobotMain` or something similar. Modify this class to extend BetterRobot (following the example of `RobotMain`): `public class RobotMain extends BetterRobot`. You may need to manually `import org.firstinspires.frc.framework.granulation.BetterRobot`. If they were not added automatically, your main class must implement the following methods:
```
public void disabledStart() {}
public void disabledLoop() {}
public void autoStart() {}
public void autoLoop() {}
public void teleopStart() {}
public void teleopLoop() {}
public void testStart() {}
public void testLoop() {}
```
These methods are where you put the code you'd like to have run during the various match phases: disabled, autonomous, teleoperated, and test (off the field).

Optionally, create a subpackage for your various routines: `org.firstinspires.frc._XXXX.routines` or similar.