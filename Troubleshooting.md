1. Run the original MBARI LRAUV command-line simulation
2. Using Debug Container to debug the simulator
3. 


# Run the original MBARI LRAUV command-line simulation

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

# Using Debug Container to debug the simulator

A simple dockerfile and tmux config exists that makes launching and debugging the different components of the project a lot easier. To use it simply run

$ docker/debug_integration.sh

This will build a new container with the source code and launch a tmux session. The tmux session has 2 windows: 0:simulation and 1:logging. In the simulation window you will see the top pane runs the ignition simulation while the bottom pane runs the actual `bin/LRAUV` controller. The logging pane on the other hand will automatically convert the sim slate and write it to the results directory on your computer one layer above the directory to where you checked out.

![tmux_debug](https://user-images.githubusercontent.com/542272/137456870-a0eed740-7206-43c1-8ccf-215148ad4675.gif)

