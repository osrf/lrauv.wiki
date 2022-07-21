The LRAUV Simulation runs in Gazebo. Gazebo is a set development libraries and cloud services to make simulation easy, you can learn more about Gazebo's structure [here](https://gazebosim.org/docs).

The simulation is structured in the form of Gazebo plugins. Each one of them add different functionalities to the Gazebo simulation. Please, have a look at the [Gazebo documentation](https://gazebosim.org/docs) if you want to learn how Gazebo plugins work.

The plugins used here relate to different parts of the simulation system depending on their functionality. Here is a rough classification of them looking at what parts of the simulation they might affect:

<p align="center">
  <img width="80%" src="https://user-images.githubusercontent.com/3855564/180165788-44e0b05f-82d7-4726-bb2d-cab25ac73d53.png" alt="MBARI LRAUV Simulation Architecture">
</p>

## LRAUV Tethys

These are plugins that simulate different parts or behaviors of the Tethys class LRAUV.

### Doppler Velocity Log System
System that creates and updates DopplerVelocityLog (DVL) sensors.

#### Doppler Velocity Log

Doppler velocity log (DVL) sensor, built as a custom rendering sensor to leverage GPU shaders for speed.

You can click on the following image to see it in action:

<p align="center">
 <a href="https://www.youtube.com/watch?v=0x9NWOyLCDE">
  <img width="40%" src="https://img.youtube.com/vi/0x9NWOyLCDE/0.jpg" alt="Doppler Velocity Log Sensor">
</a>
</p>

### Range Bearing

This plugin simulates a two way ranging protocol over an acoustic network including the delays in the system.

### Tethys Comm Plugin

This plugin takes care of the communication with the LRAUV Simulated Vehicle.

### Science Sensors Systems

System that creates and updates the science sensors that are read from a table.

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
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180146067-bd11896b-1e9b-4704-a879-f234e736c856.png" alt="Spawn Panel  Plugin">
</p>

### World Config Plugin

Allows the user to load a CSV file with data to configure the different environment values.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/180146084-2890ba5d-f615-446d-b80c-d2cdb3dedb15.png" alt="World Config Plugin">
</p>