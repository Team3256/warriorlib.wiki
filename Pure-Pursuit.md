To utilize the Pure Pursuit functionality, your drivetrain class should extend DriveTrainBase and implement the methods it specifies properly. Units should be inches and seconds. For Talons, keep in mind that the default unit for the Talon API is sensor units per 100 milliseconds, so implement your velocity methods accordingly. As for your rotation angle, we typically use 90 degrees as the starting angle. With a PigeonIMU, we simply add 90 degrees to the angle given by the API.

Before anything else relating to Pure Pursuit is initialized, your drivetrain must be given to warriorlib. Also, the PoseEstimator must be used in order to track the robot's position. Here is a basic example demoing the path generator and tracker as well.

```
DriveTrainBase driveTrain;
PoseEstimator poseEstimator;
Looper autoLooper;
PurePursuitTracker purePursuitTracker;

@Override
public void robotInit() {
    driveTrain = YourDriveTrainClass.getInstance();
    DriveTrainBase.setDriveTrain(driveTrain);

    autoLooper = new Looper(1 / 50D); //recommended loop time
    poseEstimator = PoseEstimator.getInstance();
    autoLooper.addLoops(poseEstimator);

    PathGenerator pathGenerator = new PathGenerator(Constants.spacing);
    pathGenerator.addPoint(new Vector(0, 0));
    pathGenerator.addPoint(new Vector(0, 30));
    pathGenerator.addPoint(new Vector(70, 60));
    pathGenerator.addPoint(new Vector(70, 80));
    pathGenerator.addPoint(new Vector(70, 103));
    pathGenerator.setSmoothingParameters(Constants.a, Constants.b, Constants.tolerance);
    pathGenerator.setVelocities(Constants.maxVel, Constants.maxAccel, Constants.maxVelk);
    Path path = pathGenerator.generatePath();

    purePursuitTracker = PurePursuitTracker.getInstance();
    purePursuitTracker.setRobotTrack(Constants.robotTrack);
    purePursuitTracker.setPath(path, Constants.lookaheadDistance);
}

@Override
public void autonomousInit() {
    driveTrain.resetEncoders();
    driveTrain.resetGyro();
    poseEstimator.reset();
    purePursuitTracker.reset();
    autoLooper.start();

    AutoModeExecuter autoModeExecuter = new AutoModeExecuter();
    autoModeExecuter.setAutoMode(new PurePursuitTestMode());
    autoModeExecuter.start();
}
```

In this case PurePursuitTestMode is a simple auto mode that runs the PurePursuitAction.
```
public class PurePursuitTestMode extends AutoModeBase {
    @Override
    protected void routine() throws AutoModeEndedException {
        runAction(new PurePursuitAction());
    }
}
```