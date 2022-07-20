1. [Test simulation in Ignition standalone (without MBARI integration)](https://github.com/osrf/lrauv/wiki/Examples#test-simulation-in-ignition-standalone-without-mbari-integration)
2. [Test integration with MBARI LRAUV code base](https://github.com/osrf/lrauv/wiki/Examples#test-integration-with-mbari-lrauv-code-base)
3. [Run missions designed for Ignition integration tests](https://github.com/osrf/lrauv/wiki/Examples#run-missions-designed-for-ignition-integration-tests)

## Test simulation in Ignition standalone (without MBARI integration)

This repo comes with an empty example world. To run this example world simply
source the colcon workspace and run:

```
. install/setup.bash
ign gazebo buoyant_tethys.sdf
```

You should see Gazebo Sim with the LRAUV like this:

<p align="center">
  <img width="70%" src="https://user-images.githubusercontent.com/3855564/179885419-6767f3d5-0f2e-4950-948a-331d942e5230.png" alt="Gazebo Sim LRAUV sdf">
</p>

Now, example commands can be sent to move some joints:
```
LRAUV_example_controller
```

In order to start the keyboard teoperation:
```
LRAUV_keyboard_teleop
```

## Test integration with MBARI LRAUV code base

MBARI's code base lives in a separate, private repository.
For people with access,
[here](https://bitbucket.org/mbari/lrauv-application/src/7b3b5fce1b0ad1af1734952adaf94f2a69193aec/docker_ignition/?at=feature%2F2021-02-12-ignition-sim)
are instructions on setting it up from source and compiling.

Alternatively, you can use the public Docker image (see below).

The integration assumes that this repository is cloned as a sibling of
the `lrauv-application` repository, i.e.:
```
<workspace>
|-- lrauv
└-- lrauv-application
```

For quick reference, compilation boils down to running this on the right branch:
```
make ignition
```

### MBARI public Docker image

A public Docker image is available for people without access to the MBARI
codebase.
[MBARI's image on DockerHub](https://hub.docker.com/r/mbari/lrauv-ignition-sim)
contains Ignition, MBARI's LRAUV code base, and this repository.
All the code has been compiled.
```
docker pull mbari/lrauv-ignition-sim
```
Note: To update that image, see
[instructions](https://bitbucket.org/mbari/lrauv-application/src/f89b2bf16e3e5e72cafe6b21252a1a6b3314fbaa/docker_ignition/README.md?at=feature%2F2021-02-12-ignition-sim)
in MBARI's private `lrauv-application` repository.

Once inside a container, source the colcon workspaces:
```
. ~/ign_ws/install/setup.bash
. ~/lrauv_ws/install/setup.bash
```
This needs to be done for each terminal.

### Run the Ignition simulation

For ease of development, the following world is set up to run at a real time
factor (RTF) of 0 (as fast as possible) and a step size of 0.02 seconds.
That is significantly faster than the default Ignition setting of RTF 1 and
step size 0.001 seconds, which will give real time performance and roughly the
nominal vehicle speed of 1 m/s.

The RTF and step size can be changed at run time via the GUI by going to the
Inspector panel and then Physics Group.
Alternatively, they can be changed prior to compilation in the world SDF under
`<physics><max_step_size>` and `<physics><real_time_factor>`.

Launch the Ignition simulation:
```
ign gazebo buoyant_tethys.sdf
```
For verbose debug output, add `--verbose 4`.

Unpause Ignition by clicking on the triangle play button in the lower-left
corner of the GUI, or by pressing the space bar.

### Run the MBARI LRAUV application

The MBARI LRAUV Main Vehicle Application (MVA) contains everything needed to
control and operate the vehicle in the real world and in simulation.

Time synchronization has been done between the MBARI application and the
Ignition simulation, such that in most cases, the controller and the simulation
should be running in synchronization.
There may be corner cases that still need to be resolved.

This section assumes you have either compiled the target from source or are
using the MBARI public Docker image, which has everything pre-compiled.
The paths assume you are using the MBARI public Docker image.

Run the LRAUV Main Vehicle Application:
```
cd ~/lrauv_ws/src/lrauv-application
bin/LRAUV
```
This will bring you to a command prompt.

At the LRAUV command prompt (you only need to do this once):
```
>configset micromodem.loadatstartup 0 bool persist
>restart app
```
This sets the micromodem to not load at startup.
`persist` means you only need to do this once.
It will pause for a bit, you might not be able to type right away.

On the vehicle, an app is always being run.
If no missions are specified, then it is running the default.
On the real vehicle, the default mission is `GoToSurface`.
(NOTE: we have removed the default app in the MBARI public image until
[this issue](https://github.com/osrf/lrauv/issues/38) is resolved.
Currently, nothing is being run by default. Skip this check.)
Verify that it is running the default `GoToSurface` app:
```
>show stack
2021-03-03T18:24:46.699Z,1614795886.699 [Default](IMPORTANT): Priority 0: Default:B.GoToSurface
```

### Control commands

Control commands can be issued to overwrite mission controls.
For example, the rudder can be held at a constant angle like so:
```
>maintain control horizontalcontrol.rudderangleaction -15 degree
```
This overwrites the controller and maintains the rudder at -15 degrees
(-0.261799 radians), which is the joint limit.

Unit conversions are automatically done in the MBARI code.
Alternatively, you can specify in radians.
```
>maintain control horizontalcontrol.rudderangleaction -0.2 radian
```

A thruster command can then be issued to move the vehicle in a circle:
```
>maintain control SpeedControl.propOmegaAction 300 rpm
```
Currently, this is the tested and preferred method of control.

A sample list of command variables:
```
Config/Control-->HorizontalControl.loadAtStartup=1 bool
Config/Control-->HorizontalControl.kdHeading=0.049999 s
Config/Control-->HorizontalControl.kiHeading=0.001000 1/s
Config/Control-->HorizontalControl.kiwpHeading=0.000500 rad/s/m
Config/Control-->HorizontalControl.kpHeading=0.400000 n/a
Config/Control-->HorizontalControl.kwpHeading=0.049999 rad/m
Config/Control-->HorizontalControl.maxHdgAccel=7.499876 arcdeg/s2
Config/Control-->HorizontalControl.maxHdgInt=0.087266 rad
Config/Control-->HorizontalControl.maxHdgRate=11.999932 arcdeg/s
Config/Control-->HorizontalControl.maxKxte=45.000001 arcdeg
Config/Control-->HorizontalControl.rudDeadband=0.500000 arcdeg
Config/Control-->HorizontalControl.rudLimit=15.000000 arcdeg
VerticalControl-->VerticalControl.buoyancyAction=944.986938 cc
VerticalControl-->VerticalControl.depthIntegralInternal=nan rad
VerticalControl-->VerticalControl.depth2buoyIntInternal=nan cc
VerticalControl-->VerticalControl.massIntegralInternal=nan m
VerticalControl-->VerticalControl.elevatorIntegralInternal=nan rad
HorizontalControl-->HorizontalControl.rudderAngleAction=0.000000 rad
SpeedControl-->SpeedControl.propOmegaAction=0.000000 rad/s
```

## Run missions designed for Ignition integration tests

The following are "unit test" missions that test one or two actuators at a time.
Run one at a time, in separate runs of Ignition and the Main Vehicle Application
(`bin/LRAUV`):
```
run RegressionTests/IgnitionTests/testDepthVBS.xml
run RegressionTests/IgnitionTests/testPitchMass.xml
run RegressionTests/IgnitionTests/testPitchAndDepthMassVBS.xml
run RegressionTests/IgnitionTests/testYoYoCircle.xml
```
Some example behaviors are documented [here](https://github.com/osrf/lrauv/issues/21).

Some parameters can be adjusted - see the mission XML file.
For example, to change the commanded depth in the `testDepthVBS.xml` mission:
```
load RegressionTests/IgnitionTests/testDepthVBS.xml
set buoy_test_vbs.DepthCmd 20 meter
run
```

To stop a mission, run
```
stop
```

You can automate typing into the command prompt by issuing `-x`.
For example, this will run the yoyo mission and terminate after the mission ends:
```
bin/LRAUV -x "run RegressionTests/IgnitionTests/testYoYoCircle.xml quitAtEnd"
```

### To run the original MBARI LRAUV command-line simulation (optional)

The original simulation (`SimDaemon`) is the baseline comparison for the
Ignition simulation.

For developers, it helps to troubleshoot the Ignition simulation by comparing
its values to the original MBARI simulation, which is a pure command-line
interface.

Do not run both Ignition and SimDaemon at the same time.
Choose only one.

```
cd ~/lrauv_ws/src/lrauv-application
```

In the MBARI code base, open `Config/sim/Simulator.cfg`, change these lines to
look like this:
```
   ExternalSim.loadAtStartup = 1 bool;
   ExternalSimIgnition.loadAtStartup = 0 bool;
```
This enables the original ExternalSim and disables the interface with Ignition.

Run the original command-line simulation:
```
bin/SimDaemon
```
The SimDaemon runs in the background by default.

Then run the Main Vehicle Application as usual:
```
bin/LRAUV
```

Speed up 100 times for a bit to finish loading, before returning to normal
speed.
This allows the commands to finish loading, before you overwrite them with
control commands.
Otherwise the preloaded commands can kick in after you issue control commands
and make the vehicle go to unexpected places
```
>quick on
>quick off
```
Alternatively, if you have access to the config files, set SBIT.loadAtStartup
to 0 bool in Config/BIT.cfg. This might already be set for you in the Docker
image on MBARI DockerHub.

Load the circle mission, which will perform two circles:
```
load Engineering/circle_test.xml
```

Set some parameters as desired:
```
set circle_test.Depth01 10 meter;set circle_test.Depth02 15 meter;set circle_test.RudderAngle01 15 degree;set circle_test.RudderAngle02 10 degree;set circle_test.WaitDuration 10 minute
run;quick off
```

You can check variables like depth:
```
report touch depth
quick on
```

To clear the report and go back to normal speed:
```
report clear
quick off
```

To stop the mission and terminate:
```
stop
quit
```

### Using Debug Container to debug the simulator

A simple dockerfile and tmux config exists that makes launching and debugging the different components of the project a lot easier. To use it simply run

$ docker/debug_integration.sh

This will build a new container with the source code and launch a tmux session. The tmux session has 2 windows: 0:simulation and 1:logging. In the simulation window you will see the top pane runs the ignition simulation while the bottom pane runs the actual `bin/LRAUV` controller. The logging pane on the other hand will automatically convert the sim slate and write it to the results directory on your computer one layer above the directory to where you checked out.

![tmux_debug](https://user-images.githubusercontent.com/542272/137456870-a0eed740-7206-43c1-8ccf-215148ad4675.gif)

### LRAUV cheat sheet

This contains some most-often used commands for quick reference:

Show general help or for a specific command:
```
>?
>help report
```

Show mission currently being run
```
>show stack
```

Speed up 100 times faster than real time:
```
>quick on
# To go back to normal speed
>quick off
```

To report the value continuously on variable touch:
```
>report touch <componentName>.<variableName>
# To stop reporting
>report clear
```

To get the current value of a variable:
```
>get <componentName>.<variableName>
```

A sample list of variables in the `ExternalSim` component:
```
ExternalSim.latitudeSim=36.803400 arcdeg
ExternalSim.longitudeSim=-121.822200 arcdeg
ExternalSim.eastingSim=605067.311028 m
ExternalSim.northingSim=4073710.248871 m
ExternalSim.utmZoneSim=10 enum
ExternalSim.propThrustSim=-0.000000 N
ExternalSim.propTorqueSim=-0.000000 N-m
ExternalSim.netBuoySim=0.000000 N
ExternalSim.forceXSim=0.000000 N
ExternalSim.forceYSim=0.000000 N
ExternalSim.forceZSim=0.000000 N
ExternalSim.posXSim=0.000000 m
ExternalSim.posYSim=0.000000 m
ExternalSim.posZSim=0.000000 m
ExternalSim.rollSim=0.000000 rad
ExternalSim.pitchSim=0.000000 rad
ExternalSim.headingSim=0.000000 rad
ExternalSim.posXDotSim=0.000000 m
ExternalSim.posYDotSim=0.000000 m
ExternalSim.posZDotSim=0.000000 m
ExternalSim.rateUSim=0.000000 m/s
ExternalSim.rateVSim=0.000000 m/s
ExternalSim.rateWSim=0.000000 m/s
ExternalSim.ratePSim=0.000000 m/s
ExternalSim.rateQSim=0.000000 m/s
ExternalSim.rateRSim=0.000000 m/s
ExternalSim.homingSensorRangeSim=27.335945 m
ExternalSim.homingSensorAzimSim=-1.531450 rad
ExternalSim.homingSensorElevSim=1.073800 rad
```

To stop a mission:
```
>stop
```

To terminate:
```
>quit
```