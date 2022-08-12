The LRAUV Simulation runs in Gazebo. Gazebo is a set development libraries and cloud services to make simulation easy, you can learn more about Gazebo's structure [here](https://gazebosim.org/docs).

The simulation is structured in the form of Gazebo plugins. Each one of them add different functionalities to the Gazebo simulation. Please, have a look at the [Gazebo documentation](https://gazebosim.org/docs) if you want to learn how Gazebo plugins work.

## Overall Architecture

The primary way to interact with the simulation is through the [Tethys Comm Plugin](Architectural-Overview#tethys-comm-plugin). The control software will read process the [[state messages|Message-definitions#lrauvstate]] in order to produce the [[LRAUVCommand|Message-definitions#lrauvcommand]] that send the commands to the LRUAV (click on the image to access the version with info links):

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/osrf/lrauv/media/LRUAV_Architecture_Overview.pdf">
    <img width="70%" src="https://user-images.githubusercontent.com/3855564/182348153-8b2c6b9d-76b6-4702-a4bd-2510909a562d.png" alt="LRUAV Control Feedback Architecture">
  </a>
</p>

Check the [Tethys Comm Plugin architecture](Architectural-Overview#tethys-comm-plugin) for more information on how it operates.

## Plugins Details

The plugins used here relate to different parts of the simulation system depending on their functionality. Here is a rough classification of them looking at what parts of the simulation they might affect:


| LRAUV  | World Environment | User Interface |
| :--------: | :--------: | :--------: |
| <img width="100%" src="https://user-images.githubusercontent.com/3855564/180935310-34f19d07-ca13-49fc-91e6-9af60c8e9963.png" alt="Tethys LRAUV"> | <img width="100%" src="https://user-images.githubusercontent.com/3855564/180936540-f2c5f5e9-a225-4aa6-b3aa-b47954147b01.png" alt="Gazebo Sim Water World">  | <img width="60%" src="https://user-images.githubusercontent.com/3855564/180938402-1c07ee3e-96bc-478c-b20c-1ed8f3a8d430.png" alt="Tethys Gazebo Sim">  |
| [Tethys Comm Plugin](#tethys-comm-plugin) | [Acoustic Comms Plugin](#acoustic-comms-pugin)  | [Control Panel Plugin](#control-panel-plugin)  |
| [Doppler Velocity Log](#doppler-velocity-log) | [Hydrodynamics Plugin](#hydrodynamics-plugin) | [Reference Axis](#reference-axis) |
| [Range Bearing](#range-bearing) | [World Comm Plugin](#world-comm-plugin) | [Spawn Panel Plugin](#spawn-panel-plugin) |
| [Doppler Velocity Log System](#doppler-velocity-log-system) | [Time Analysis Plugin](#time-analysis-plugin) | [World Config Plugin](#world-config-plugin)|
| [Science Sensor System](#science-sensors-system) | |

## LRAUV Tethys

These are plugins that simulate different parts or behaviors of the Tethys class LRAUV.

### Tethys Comm Plugin

This plugin takes care of the communication with the LRAUV Simulated Vehicle. This is the main point for the control software to send commands and the main source of information about the state of the simulation. As shown in the general architecture image above, the control software will use the state information to create the next command that will be sent to the Tethys Comm Plugin to indicate new actions.

Here is an overview on the architecture related to how the information is collected to Tethys Comm Plugin to create the [[state message|Message-definitions#lrauvstate]] and send publish it for the control software to read it (click on the image to access the version with info links):

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/osrf/lrauv/media/LRUAV_Command_Message_Architecture.pdf">
    <img width="90%" src="https://user-images.githubusercontent.com/3855564/182349691-5abbb9eb-02de-4e63-9d94-24f4164bc6c6.png" alt="LRUAV State Message Architecture">
  </a>
</p>

This is an overview of the processing of commands by the Tethys Comm Plugin and how the different parts of the [[LRAUVCommand|Message-definitions#lrauvcommand]] reach the correct entities in the system (click on the image to access the version with info links):

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/osrf/lrauv/media/LRUAV_Command_Message_Architecture.pdf">
    <img width="90%" src="https://user-images.githubusercontent.com/3855564/182349051-56e959a1-66c1-4e4f-b478-365d0184e354.png" alt="LRUAV Send Command Architecture">
  </a>
</p>

To learn more about how to use the Tethys Comm Plugin:
* [[Tethys Comm Plugin Configuration|Configuration#tethys-comm-plugin]]
* [[Tethys Comm Plugin API|API#thethys-comm-plugin]]

### Doppler Velocity Log System

System that creates and updates DopplerVelocityLog (DVL) sensors.

#### Doppler Velocity Log

Doppler Velocity Log (DVL) sensor, built as a custom rendering sensor to leverage GPU shaders for speed.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180211382-f4137efb-1381-419b-a3ff-0bd1c6fc42b4.gif" alt="Doppler Velocity Log Sensor">
</p>

To learn more about how to use the Doppler Velocity Log (DVL) Sensor:
* [[Doppler Velocity Log (DVL) Sensor Configuration|Configuration#the-doppler-velocity-log-dvl-sensor]].

### Range Bearing

This plugin simulates a two way ranging protocol over an acoustic network including the delays in the system.

To learn more about how to use the Range Bearing plugin:
* [[Range Bearing configuration section|Configuration#range-bearing]]
* [[Range Bearing API|API#range-bearing-plugin]]

### Science Sensors System

System that creates and updates the science sensors that are read from a `csv` file. It leverages on the `LOOKUP_SENSOR` macro to create different sensors. It currently contains:

* A salinity sensor that detects and publishes salinity values in PSU.
* A sensor that detects temperature, publishes in Celsius.
* A sensor that detects and publishes chlorophyll values in ug / L.
* A sensor that detects 3D current velocities in m / s using the following consensus: X: East, Y: North, Z: Up.

To learn more about how to use the Science Sensor System:

* [[Science Sensor System Configuration|Configuration#science-sensors-system]]
* [[Science Sensor System Topics (API)|API#science-sensors-system]]
* [[Science Sensor System Services (API)|API#science-sensors-system-1]]
* [[Generate and Load new Science Data|How-to-generate-new-science-data?]]

#### Lookup Sensor

Generic macro for sensors that look up a value in a table. It is currently used by the Science Sensors System to generate the sensors that are feed from a `csv` file.

## World Environment

These are plugins that help simulate parts of the environment where the robot moves.

### Acoustic Comms Plugin

This plugin helps simulate an acoustics based communication channel.

To learn more about how to use the Acoustic Comms Plugin:
* [[Acoustic Comms Plugin Configuration|Configuration#acoustic-communications]]
* [[Acoustic Comms API|API#acoustic-comms-plugin]]
* [[Example on how to send and receive packets using the acoustic subsystem|Examples-and-tutorials#how-to-send-and-receive-data-packets-on-the-acoustic-subsystem]]

### Hydrodynamics Plugin

This plugin provides hydrodynamic behavior for underwater vehicles.

To learn more about how to use the hydrodynamics plugin:
* [[Hydrodynamics Plugin Configuration | https://github.com/osrf/lrauv/wiki/Configuration#hydrodynamics]]

### World Comm Plugin

This plugin allows the controller to spawn vehicles into simulation. I listens to [[LRAUVInit messages|Message-definitions#lrauvinit]] from the controller to spawn the vehicles.

To learn more about how to use the World Comm Plugin:
* [[World Comm Plugin Configuration|Configuration#world-comm-plugin]]
* [[World Comm Plugin API|https://github.com/osrf/lrauv/wiki/API#world-comm-plugin]]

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

To learn more about how to set up the reference axis plugin:

* [[Reference Axis Plugin Configuration|Configuration#reference-axis]]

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

To learn more about the World Config Plugin:

* [[World Config Plugin API|API#world-config-plugin]]