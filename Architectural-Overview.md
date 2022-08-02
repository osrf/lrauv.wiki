The LRAUV Simulation runs in Gazebo. Gazebo is a set development libraries and cloud services to make simulation easy, you can learn more about Gazebo's structure [here](https://gazebosim.org/docs).

The simulation is structured in the form of Gazebo plugins. Each one of them add different functionalities to the Gazebo simulation. Please, have a look at the [Gazebo documentation](https://gazebosim.org/docs) if you want to learn how Gazebo plugins work.

## Overall Architecture

<p align="center">
  <img width="90%" src="https://user-images.githubusercontent.com/3855564/182143785-038e9cc6-dfd1-4938-9ce2-54a2179e565f.png" alt="LRUAV Control Feedback Architecture">
</p>

<p align="center">
  <img width="100%" src="https://user-images.githubusercontent.com/3855564/182153154-547ba2d9-339d-4196-bdf9-f7475396fa21.png" alt="LRUAV Send Command Architecture">
</p>

<p align="center">
  <img width="100%" src="https://user-images.githubusercontent.com/3855564/182291471-684ec469-48a8-4145-a9a9-dd5106dd37d4.png" alt="LRUAV State Message Architecture">
</p>



## Plugins Details

The plugins used here relate to different parts of the simulation system depending on their functionality. Here is a rough classification of them looking at what parts of the simulation they might affect:


| LRAUV  | World Environment | User Interface |
| :--------: | :--------: | :--------: |
| <img width="100%" src="https://user-images.githubusercontent.com/3855564/180935310-34f19d07-ca13-49fc-91e6-9af60c8e9963.png" alt="Tethys LRAUV"> | <img width="100%" src="https://user-images.githubusercontent.com/3855564/180936540-f2c5f5e9-a225-4aa6-b3aa-b47954147b01.png" alt="Gazebo Sim Water World">  | <img width="60%" src="https://user-images.githubusercontent.com/3855564/180938402-1c07ee3e-96bc-478c-b20c-1ed8f3a8d430.png" alt="Tethys Gazebo Sim">  |
| [Doppler Velocity Log System](#doppler-velocity-log-system) | [Acoustic Comms Plugin](#acoustic-comms-pugin)  | [Control Panel Plugin](#control-panel-plugin)  |
| [Doppler Velocity Log](#doppler-velocity-log) | [Hydrodynamics Plugin](#hydrodynamics-plugin) | [Reference Axis](#reference-axis) |
| [Range Bearing](#range-bearing) | [World Comm Plugin](#world-comm-plugin) | [Spawn Panel Plugin](#spawn-panel-plugin) |
| [Tethys Comm Plugin](#tethys-comm-plugin) | [Time Analysis Plugin](#time-analysis-plugin) | [World Config Plugin](#world-config-plugin)|
| [Science Sensor Systems](#science-sensors-systems) | |

## LRAUV Tethys

These are plugins that simulate different parts or behaviors of the Tethys class LRAUV.

### Doppler Velocity Log System
System that creates and updates DopplerVelocityLog (DVL) sensors.

#### Doppler Velocity Log

Doppler velocity log (DVL) sensor, built as a custom rendering sensor to leverage GPU shaders for speed.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180211382-f4137efb-1381-419b-a3ff-0bd1c6fc42b4.gif" alt="Doppler Velocity Log Sensor">
</p>

### Range Bearing

This plugin simulates a two way ranging protocol over an acoustic network including the delays in the system.

### Tethys Comm Plugin

This plugin takes care of the communication with the LRAUV Simulated Vehicle.

### Science Sensors Systems

System that creates and updates the science sensors that are read from a `csv` file. It leverages on the `LOOKUP_SENSOR` macro to create different sensors. It currently contains:

* A salinity sensor that detects and publishes salinity values in PSU.
* A sensor that detects temperature, publishes in Celsius.
* A sensor that detects and publishes chlorophyll values in ug / L.
* A sensor that detects 3D current velocities in m / s using the following consensus: X: East, Y: North, Z: Up.

#### Lookup Sensor

Generic sensor type for sensors that look up a value in a table.

## World Environment

These are plugins that help simulate parts of the environment where the robot moves.

### Acoustic Comms Pugin

This plugin helps simulate an acoustics based communication channel.

### Hydrodynamics Plugin

This plugin provides hydrodynamic behaviour for underwater vehicles.

### World Comm Plugin

This plugin allows the controller to spawn vehicles into simulation. I listens to `LRAUVInit` messages from the controller to spawn the vehicles.

### Time Analysis Plugin

Allows to print simulation step size and real time factor values for later plotting and debugging purposes.

## User Interface

These plugins add functionality that help users visualize the simulation or interact with it in an easier way.

### Reference Axis

This plugin adds a few reference frames to the 3D scene:
* ENU: floating op the user camera's top-left corner
* NED: floating op the user camera's top-right corner
* FSK: attached to all models specified in `<fsk>`

<p align="center">
  <img width="50%" src="https://user-images.githubusercontent.com/5751272/144196470-5f1833b5-3d07-482d-a410-b59591d27c41.gif" alt="Reference Axis Plugin">
</p>

Unfortunately, the floating text doesn't work on Ogre2 yet, so to see it, you need to use Ogre1:

`ign gazebo buoyant_tethys.sdf -v 4 -r --render-engine=ogre`

### Control Panel Plugin

This plugin adds UI controls over the Tethys class LRAUV. It allows the user to change the values of the rudder, elevator, mass shifter, thruster, buoyancy engine and to drop the weight.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180148494-3cfd30dc-a7bf-4e2f-8814-8161499557cf.gif" alt="Control Panel Plugin">
</p>

### Spawn Panel Plugin

Allows the user to spawn Tethys class LRAUV from the Gazebo UI panel.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180167394-49628415-637e-4452-a16b-5149d7f6ee77.gif" alt="Spawn Panel  Plugin">
</p>

### World Config Plugin

Allows the user to load a CSV file with data to configure the different environment values.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180146084-2890ba5d-f615-446d-b80c-d2cdb3dedb15.png" alt="World Config Plugin">
</p>